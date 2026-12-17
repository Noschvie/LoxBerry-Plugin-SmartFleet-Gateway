# SmartFleet-Gateway – Analyse Iststand

**Stand:** 2026-12-17 · **Autor:** Noschvie
**Lizenz:** © Noschvie, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
**Quelle:** [github.com/ElbAutomation/SmartFleet-Gateway](https://github.com/ElbAutomation/SmartFleet-Gateway) · Branch `main`, Commit `f53ca37` (2026-12-16)
**Ziel:** Verstehen, wie das Gateway die Remote-Verbindung zum Center (SmartFleet-Server) und die Abfrage des Loxone Miniservers umsetzt, und was davon für einen Ansatz auf Basis von Tasmota wiederverwendbar ist.

> **Kurzfassung**
> Das Gateway baut **keinen Tunnel**. Die „Fernwartung“ ist ein ausgehendes HTTPS-Polling mit RPC; jede Nachricht ist zusätzlich auf Anwendungsebene mit Ed25519 signiert. Den Miniserver fragt das Gateway selbst ab, ausschließlich lesend und über fest eingebaute Pfade. Befehle des Centers werden **nicht** an den Miniserver durchgereicht. Die Bausteine sind etabliert, das Gesamtprotokoll ist eine Eigenkonstruktion des Maintainers.

---

## 1. Überblick

| Punkt | Inhalt |
|---|---|
| Zweck | Hutschienengerät (2 TE), verbindet Loxone Miniserver vor Ort mit dem SmartFleet-Server des Loxone-Partners |
| Hardware | Seeed XIAO ESP32S3 Plus (16 MB Flash, 8 MB PSRAM), WIZnet WIZ850io (W5500, LAN), 24 V DC |
| Firmware | ESP-IDF 5.5.5, Komponenten libsodium, mdns, expat, cJSON |
| Lizenz | Firmware MIT, Hardware CERN-OHL-P v2 |
| Reifegrad | Firmware läuft auf einem ESP32-S3-Testboard, auf der Trägerplatine laut README noch ungeprüft |
| Netz | LAN als Standard, WLAN (2,4 GHz) optional, Einrichtung über eigenes Setup-WLAN `SmartFleet-XXXX` |

### Struktur der Firmware

| Komponente | Inhalt |
|---|---|
| `fm_core` | plattformunabhängiger Kern, auf dem Host testbar: Signaturen (`fm_sig`), Ed25519 (`fm_ed`), Zertifikate (`fm_cert`), Bereitstellungscode (`fm_code`), RPC-Logik (`fm_rpc`), Netzkonfiguration (`fm_netz`), Jobs, Spool, Charts, Backup-Katalog, 7z |
| `fm_agent` | gerätespezifisch: Sync-Task, Sammler, Kopplung, HTTP-Client, RPC-Task, Update, Backup, Projektdatei, Tresor |
| `fm_net` | LAN/WLAN, DNS, NVS-Zugriff |
| `fm_web` | lokale Weboberfläche und REST-API (`/api/...`), Anmeldung |

> **Gut gelöst**
> Der Kern (`fm_core`) ist ohne Netz und ohne Uhr geschrieben und hat Host-Tests gegen Fixtures. Dieselben Fixtures prüfen die Gegenstücke in Perl (LoxBerry-Plugin) und PHP (Server).

---

## 2. Remote-Verbindung zum Center

### 2.1 Grundprinzip

- Nur **ausgehende** Verbindungen vom Gateway zum Server: kein offener Port, funktioniert hinter jedem NAT.
- Transport: HTTPS mit `esp_http_client`, Zertifikatsprüfung über das Cert-Bundle von ESP-IDF.
- Darüber eine eigene **Signaturschicht** (Ed25519) für jede Anfrage und jede Antwort.
- Kein WebSocket, kein VPN, kein Reverse-SSH.

### 2.2 Kopplung (Enrollment) – `fm_kopplung.c`

1. Bereitstellungscode `FM1-<b64url{u,t,f[,l]}>` eingeben
   - `u`: Basis-URL des Servers
   - `t`: Einmal-Token
   - `f`: Fingerabdruck der Partner-CA, `b64u(sha256(CA-Pubkey))`
   - `l`: 1 = Server auf einem LoxBerry (TLS ohne Prüfung)
2. Gateway erzeugt 32 Zufallsbytes (`seed`) und daraus ein Ed25519-Schlüsselpaar.
3. `GET /api/hello.php` liefert die Serverkette `blatt~ca` (`typ: "srv"`). Prüfung:
   - Fingerabdruck der CA passt zum Code, sonst Abbruch **bevor** der Token gesendet wird
   - Blatt von dieser CA signiert, zeitlich gültig
4. `POST /api/enroll.php` mit selbstsignierter Anforderung über `enroll\n<token>\n<pub>\n<ts>`, dazu Chip, Firmware-Version und Name.
5. Antwort `status: "issued"` mit `site` und Standortkette (`typ: "site"`). Prüfung:
   - Fingerabdruck der CA passt zum Code
   - Blatt gültig, `sub` = vergebene `site`
   - im Blatt steht der eigene öffentliche Schlüssel (sonst `fremder_schluessel`)
6. Erst dann Ablage in der NVS. `site` wird zuerst gelöscht und zuletzt geschrieben, damit ein Stromausfall nie einen halb gekoppelten Zustand hinterlässt.

Laut Handbuch ist der Bereitstellungscode 24 Stunden gültig und nur einmal verwendbar.

### 2.3 Zertifikatsformat – `fm_cert.c`

- Eigenes Mini-Zertifikat in JWS-Kompaktform: `b64u(payload).b64u(sig)`, Signatur Ed25519.
- Felder: `v`, `typ` (`srv` / `site`), `sub`, `pub`, `iss`, `nbf`, `exp`. Typen werden streng geprüft.
- Kette `blatt~ca`. Vertrauensanker ist **allein** der CA-Fingerabdruck aus dem Code. Die Signatur der CA selbst wird nicht geprüft (ältere Server hatten eine von der alten Wurzel signierte CA, neuere eine selbst signierte).
- Laut Handbuch geht das Serverzertifikat auf eine gemeinsame SmartFleet-Wurzel zurück; der private Schlüssel des Servers entsteht dort und verlässt ihn nie.

### 2.4 Signatur jeder Anfrage – `fm_sig.c`

| Header | Inhalt |
|---|---|
| `X-FM-Site` | site-Kennung |
| `X-FM-Time` | Unix-Zeit |
| `X-FM-Nonce` | 16 Zufallsbytes, base64url |
| `X-FM-Sig` | Ed25519 über den Signaturstring |

Signaturstring:

```
METHODE \n PFAD \n ZEIT \n NONCE \n sha256hex(body)
```

- Der Pfad trägt das Präfix der Basis-URL (`pfad`, z. B. `/fleet`).
- Der Server signiert den **rohen Antwort-Body**, Header `X-FM-Sig`. Das Gateway prüft mit dem gepinnten `srvpub`. Ungültige Antworten werden vollständig verworfen; Spool, Meldungen und Quittungen bleiben liegen.
- Laut Handbuch weist der Server wiederholte Meldungen ab (Schutz gegen Replay auf Serverseite).

### 2.5 Sync – `fm_sync.c`

- Task `fm_sync`, Takt 60 s, nur wenn gekoppelt, Netz da und Uhr gestellt.
- `POST /api/sync.php` mit `{v, seq, ts, ack, samples, events[, selftest][, vault]}`.
- Antwort: `desired` (Sollzustand, z. B. Chart-Listen) und `jobs`.
- Jobs sind eine feste Allowlist:

| Job | Wirkung |
|---|---|
| `ping` | Lebenszeichen |
| `firmware_update` | Update aus den GitHub-Releases |
| `backup_now` | Backup eines Miniservers (`msno`) |
| `projekt_neu` | Projektdatei eines Miniservers neu einlesen |
| `vault_resend` | Passwort-Tresor neu senden |
| `rpc_open` | Fernwartungssitzung öffnen |

Unbekannte Jobtypen werden mit Fehler quittiert. Quittungen gehen mit dem nächsten Sync zurück.

### 2.6 Fernwartung – `fm_rpc.c`, `fm_rpc_geraet.c`

**Voraussetzungen vor Ort**

- Riegel offen: NVS `fw_erlaubt = 1`, nur lokal schaltbar
- Fernwartungs-Passwort gesetzt. Daraus `K = PBKDF2-HMAC-SHA256(pw, salt = site, 600 000 Runden)`

**Öffnen**

- Job `rpc_open` mit `payload = {nonce, ts, antwort, dauer}`
- `antwort = HMAC-SHA256(K, nonce \n site \n "rpc_open" \n ts)` als Hex
- Prüfungen in dieser Reihenfolge: Auftrag vollständig → Riegel offen → Passwort gesetzt → `ts` höchstens 300 s alt → HMAC stimmt
- Sitzung läuft 6 h oder „dauerhaft“

> **Wichtig**
> Der Server allein kann keine Sitzung öffnen. Er braucht die Antwort, die nur mit dem Passwort des Kunden berechnet werden kann. Laut Handbuch kennt der Server dieses Passwort nicht.

**Sitzung**

- Eigener Task `fm_rpc` (12 KB Stack) nur während der Sitzung, gehaltene Keep-alive-TLS-Verbindung
- `POST /api/rpc.php` mit `{sitzung, ablauf, [fehler], [ende], ergebnisse}`
- Antwort `{intervall, aufrufe[≤4], ende}`. Intervall 1–60 s, 1 s bei offenem Browser-Tab
- Ende bei: Zeitlimit, Riegel zu, Passwortänderung, Neustart, Ende vom Server. HTTP 409 = Server kennt die Sitzung nicht mehr

**RPC-Methoden**

| Methode | Wirkung |
|---|---|
| `web` | Aufruf der eigenen REST-API über Loopback `http://127.0.0.1/api/<pfad>` mit Zufallstoken `X-FM-Fern`, nur Pfade aus der Allowlist, Body max. 8 KB |
| `web.dateien` | Liste der Web-Dateien mit Größe und SHA-256 |
| `web.datei` | `index.html`, `app.js`, `fwpw.js` in Base64-Stücken zu 24 KB |

Der Techniker sieht damit die **echte Geräteseite** im Browser; deren API-Aufrufe laufen als RPC. Ergebnisse max. 48 KB.

Erlaubte Pfade:

| Methode | Pfade |
|---|---|
| GET | `status`, `miniserver`, `netz`, `protokoll`, `netzpruefung`, `fernwartung`, `wlan/scan`, `fernwartung/passwort` |
| POST | `miniserver`, `miniserver/test`, `netz`, `netzpruefung`, `neustart`, `geraet`, `fernwartung/passwort`, `fernwartung/riegel`, `tresor`, `update` |

Das Admin-Passwort der Geräteseite ist nie erreichbar.

**Geheimnisse aus der Ferne**

- WLAN-Passwort nur als `pass_k`: `base64url(iv | AES-256-CTR | HMAC-SHA256)`, Schlüssel `HMAC(K, "smartfleet-netz-enc")` bzw. `"-mac"`
- Verschlüsselt im Browser des Technikers, der Server sieht den Klartext nicht

**Netz-Probezeit**

- Nach einer Netzänderung 300 s Probezeit. Ohne Antwort von Server oder Miniserver fällt das Gerät auf die alte Konfiguration zurück.

### 2.7 Ablauf (Sequenz)

```
Gateway                         Center (SmartFleet-Server)          Techniker
   |                                      |                              |
   |-- POST sync.php (signiert) --------->|                              |
   |<-- desired + jobs (signiert) --------|                              |
   |                                      |<-- Fernwartung anfordern ----|
   |                                      |    (Passwort -> antwort)     |
   |-- POST sync.php ------------------->|                              |
   |<-- job rpc_open {nonce,ts,antwort} --|                              |
   |   Riegel? K? Zeit? HMAC? -> offen    |                              |
   |-- POST rpc.php {sitzung} ----------->|                              |
   |<-- aufrufe [web GET status] ---------|<-- Klick in Geräteseite -----|
   |   Loopback 127.0.0.1/api/status      |                              |
   |-- POST rpc.php {ergebnisse} -------->|-- Ergebnis ----------------->|
   |   ... Takt 1-60 s ...                |                              |
   |-- POST rpc.php {ende: zeitlimit} --->|                              |
```

---

## 3. Speicherung im Gerät (NVS)

NVS = Non-Volatile Storage, Schlüssel-Wert-Speicher von ESP-IDF in der Partition `nvs` (ab `0x9000`, 24 KB).

| Schlüssel | Inhalt |
|---|---|
| `site` | Kennung des Standorts, vom Server vergeben. Merkmal „gekoppelt“ |
| `server` | Basis-URL des Servers aus dem Bereitstellungscode |
| `pfad` | Pfad-Präfix der Basis-URL, geht in jede Signatur ein |
| `seed` | 32 Byte, Geheimnis des Ed25519-Schlüsselpaars. Verlässt das Gerät nie |
| `srvpub` | gepinnter öffentlicher Schlüssel des Servers (aus der Serverkette) |
| `chain` | Standort-Zertifikat `blatt~ca` |
| `partner`, `sname` | Name des Partners und des Standorts |
| `l` | LoxBerry-Modus |
| `ms1` … `ms8` | Miniserver mit IP, Ports, Benutzer, Passwort |
| `t_fw` | K (32 Byte) und Fernwartungs-Passwort im Klartext |
| `fw_erlaubt` | Riegel der Fernwartung |

> **Achtung**
> Flash- bzw. NVS-Verschlüsselung ist in `sdkconfig.defaults` nicht aktiviert. Mit `esptool.py read_flash` sind Seed, Miniserver-Zugangsdaten und Fernwartungs-Passwort auslesbar.

---

## 4. Schnittstelle zum Loxone Miniserver

### 4.1 Zugriff

- HTTP(S)-Webservices des Miniservers mit Basic Auth, kein WebSocket
- Bis zu 8 Miniserver, nur private IPv4-Adressen (RFC 1918)
- Benutzer muss Admin-Rechte haben, geprüft über `jdev/cfg/ip`
- Keep-alive-Sitzung je Sammellauf, damit nicht jede Abfrage einen TLS-Handshake kostet
- HTTPS ohne Prüfung des Zertifikats (selbst ausgestellt); bei HTTP geht Basic Auth im Klartext durchs LAN
- Zugangsdaten gehen laut Code nie an den Server, nie ins Log und nie über die eigene API zurück

### 4.2 Abfragen (alle nur lesend)

| Bereich | Endpunkte | Hinweis |
|---|---|---|
| Systemwerte | `/jdev/sys/cpu`, `/heap`, `/numtasks`, `/check`, `/temperature` | fester Katalog (`fm_catalog.c`) |
| Konfiguration | `/jdev/cfg/version`, `/ip`, `/timezoneoffset` | |
| Inventar | `/data/LoxAPP3.json` | nur bei geänderter `/jdev/sps/LoxAPPversion3`, bis 3 MB |
| Status | `/data/status` (Rückfall `/status`) | |
| Geräte-Monitor | `/jdev/sps/io/<uuid>/all` | UUID aus dem Inventar |
| Message Center | `/jdev/sps/io/<uuid>/getEntries/2` | |
| Charts | `/jdev/sps/io/<id>/all` | IDs vom Server, Takt 300 s |
| Backup | `/dev/fslist`, `/dev/fsget` | 7z, 1-MB-Stücke an `/api/backup/*` |
| Projektdatei | `/dev/fslist/prog`, `/dev/fsget/prog/...` | an `/api/projekt/*` |

### 4.3 Einfluss des Servers

- Nur Jobs aus der Allowlist (`backup_now`, `projekt_neu` mit `msno`)
- Chart-Listen über `desired`: Baustein-IDs werden streng geprüft (`[0-9A-Za-z-]{1,64}`), daraus entsteht immer nur `/jdev/sps/io/<id>/all`
- Ergebnisse gehen als Datensätze in den Spool und mit dem nächsten Sync an den Server

> **Ergebnis**
> Es gibt keine Weiterleitung von Befehlen an den Miniserver: kein Schalten von Ausgängen, kein Zugang für Loxone Config. Das Gateway ist ein Agent für Monitoring, Backup und Inventar.

---

## 5. Einordnung des Verfahrens

| SmartFleet | Bekanntes Vorbild |
|---|---|
| Kopplung mit Einmal-Token und CA-Fingerabdruck | `kubeadm join --token … --discovery-token-ca-cert-hash` (Kubernetes) |
| Mini-Zertifikat `b64u(payload).b64u(sig)` | JWS Compact (RFC 7515) mit EdDSA (RFC 8037), eigene Felder statt X.509 |
| Signatur über Methode, Pfad, Zeit, Nonce, Body-Hash | AWS SigV4, HTTP Message Signatures (RFC 9421) |
| Gerät fragt Jobs ab | Eclipse hawkBit (DDI-API), Mender, AWS IoT Jobs |
| `pass_k` | Encrypt-then-MAC mit AES-CTR und HMAC |
| PBKDF2-SHA256, 600 000 Runden | aktuelle OWASP-Empfehlung |
| Freigabe per HMAC über Nonce und Zeit | einfaches Challenge-Response, selbst definiert |

**Dokumentation**

- Im Repository keine Protokollbeschreibung. Code-Kommentare verweisen auf interne Dokumente (`docs/projekt/krypto.md`, Spec-Dateien wie `2026-10-11-esp32-p4b-fernwartung`) und auf Gegenstücke in Perl/PHP (`FM::Sig`, `FM\Cert`), die nicht in diesem Repo liegen.
- Handbuch: [Sicherheitsmodell](https://smartfleetmanager.de/docs/sicherheit/sicherheitsmodell/) auf Anwenderebene, ohne Protokolldetails und ohne Verweis auf Standards.

**Einschätzung:** sauber und durchdacht gebaut (Host-Tests, Review-Vermerke, Abgleich Perl/PHP/C), aber nicht extern auditiert und kein Standard.

---

## 6. Bewertung

| Punkt | Status |
|---|---|
| Nur ausgehende Verbindungen, NAT-tauglich | ✅ |
| Eigene Identität pro Gerät, privater Schlüssel bleibt im Gerät | ✅ |
| Kopplung mit Pinning der CA, Token erst nach Prüfung gesendet | ✅ |
| Signatur jeder Anfrage und Antwort zusätzlich zu TLS | ✅ |
| Jobs und RPC-Methoden als Allowlist, Parameter streng geprüft | ✅ |
| Fernwartung nur mit lokalem Riegel und Passwort des Kunden | ✅ |
| WLAN-Passwort aus der Ferne Ende-zu-Ende verschlüsselt | ✅ |
| Rückfall bei fehlerhafter Netzkonfiguration | ✅ |
| Zugangsdaten zum Miniserver bleiben im Gerät | ✅ |
| Fernwartungs-Passwort im Klartext in der NVS (`t_fw`) | ❌ |
| Keine Flash-/NVS-Verschlüsselung in der Standardkonfiguration | ❌ |
| `CONFIG_ESP_TLS_INSECURE` und `SKIP_SERVER_CERT_VERIFY` global aktiv (wegen Miniserver) | ❌ |
| Firmware-Update nur über TLS, keine Signaturprüfung des Images im Code gefunden | ❌ |
| LoxBerry-Modus: TLS ohne Prüfung, Daten für Mithörer lesbar (Echtheit über Signaturen gesichert) | ❌ |
| Miniserver per HTTP: Basic Auth im Klartext im LAN | ❌ |
| Protokoll fest an HTTPS-Polling gebunden (HTTP-Status, URLs, Intervall in der Anwendung) | ❌ |
| Eigenes Zertifikatsformat statt Standard (JWT/X.509) | ❌ |

---

## 7. Wiederverwendung unter Tasmota

### 7.1 Lizenz

MIT, darf in Tasmota (GPL-3.0) übernommen werden.

### 7.2 Konzept – übertragbar

- Nur ausgehende Verbindungen
- Identität pro Gerät, Kopplung mit Einmal-Code und Fingerabdruck des Centers
- Sync mit Sollzustand und Jobs, Jobs als Allowlist
- Fernzugriff nur mit lokalem Riegel und Freigabe durch den Kunden (HMAC)
- Zugangsdaten zu Fremdsystemen bleiben im Gerät
- Server liefert nur Parameter, nie Pfade oder Befehlstexte

### 7.3 Code – kaum direkt übertragbar

- Abhängig von ESP-IDF, libsodium, `esp_http_client` und IDF-`httpd`
- Tasmota nutzt BearSSL (`WiFiClientSecure_light`) und hat libsodium nicht an Bord
- Die Methode `web` (Loopback-Proxy auf die eigene REST-API) passt nicht zu Tasmota. Ersatz: Allowlist von Tasmota-Befehlen über `ExecuteCommand` bzw. `tasmota.cmd()`

### 7.4 Miniserver-Abfrage unter Tasmota

- Mit Berry gut machbar: `webclient` mit Basic Auth, JSON-Parsing, `tasmota.add_cron`
- Schwierig: große Antworten (`LoxAPP3.json` mehrere MB) brauchen PSRAM oder Streaming

### 7.5 WireGuard unter Tasmota

Laut [Tasmota-Dokumentation](https://tasmota.github.io/docs/Wireguard):

- Nicht in den fertigen Binaries, Build mit `#define USE_WIREGUARD`, Konfiguration über `wireguard.conf`, Befehle `WGConnect` / `WGStop`
- Nur über WLAN getestet, nicht über Ethernet
- Nur ein Peer (LwIP ohne statische Routen)
- `PersistentKeepalive` 25 s empfohlen
- Dynamische DNS-Endpunkte erst ab v16.0.0.1 automatisch neu aufgelöst

Der Tunnel endet am ESP selbst, Tasmota arbeitet nicht als Router ins Kunden-LAN. Das Center erreicht über den Tunnel nur Tasmota, nicht den Miniserver.

| Punkt | WireGuard |
|---|---|
| Transportverschlüsselung und Geräte-Identität | ✅ ersetzt Signaturen und eigenes Zertifikatsformat |
| Freigabe durch den Kunden | ❌ muss nachgebaut werden (`AutoConnect 0`, `WGConnect` nur lokal) |
| Isolation der Geräte untereinander | ❌ Firewall-Regeln am WG-Server nötig |
| Kopplung / Schlüsselverteilung | ❌ bleibt zu lösen |
| Betrieb über LAN | ❌ nicht getestet |

---

## 8. Erkenntnis: Schichten trennen

Bei SmartFleet sind Transport und Anwendung vermischt. Für einen eigenen Ansatz drei getrennte Schichten:

| Schicht | Aufgabe | Austauschbar durch |
|---|---|---|
| **Transport** | Verbindung aufbauen und halten, Wiederverbindung, Zustellung, Verschlüsselung der Verbindung | HTTPS-Polling, MQTT/TLS, WireGuard mit HTTP oder MQTT |
| **Anwendungsprotokoll** | Nachrichtenformat, Identität, Signaturen, Replay-Schutz, Jobs und Quittungen, Fernwartungssitzung mit Riegel und Freigabe | bleibt gleich |
| **Fachmodule** | Datenquellen und Aktionen: Miniserver, Backup, KNX, Tasmota-Befehle | pro Anlage, als Plugin |

> **Leitlinie**
> Die Sicherheit liegt in der Anwendungsschicht (Ende-zu-Ende signiert, Freigabe per HMAC). Der Transport stellt nur zu; Broker, WG-Server oder Proxy müssen nicht vertrauenswürdig sein. Transportsicherheit (TLS, WireGuard) kommt als zweite Schicht dazu und liefert die Vertraulichkeit.

Schnittstelle Transport ↔ Anwendung:

- `senden(nachricht)`
- `bei_empfang(callback)`
- `zustand()` – verbunden, getrennt, Latenz

Umschlag, unabhängig vom Transport:

```json
{ "v": 1, "site": "…", "seq": 42, "ts": 1734418800, "nonce": "…",
  "typ": "sync|event|job|ack|rpc", "body": { }, "sig": "…" }
```

---

## 9. Offene Punkte

- [ ] Design für den alternativen Ansatz: Tasmota auf ESP32-S3, MQTT mit TLS, optional WireGuard für die Wartung
- [ ] Prüfen, ob das Berry-Modul `crypto` Ed25519 enthält (sonst ECDSA P-256 oder Monocypher)
- [ ] WireGuard unter Tasmota über Ethernet (W5500) testen
- [ ] Speicherbedarf der Miniserver-Abfrage unter Berry bewerten (`LoxAPP3.json`)
- [ ] Flash-/NVS-Verschlüsselung für das Tasmota-Gateway bewerten
- [ ] Rolle des MQTT-Brokers (ACLs pro Gerät, Client-Zertifikate) im Design festlegen

---

## Anhang A – Wichtige Quelldateien

| Datei | Inhalt |
|---|---|
| `firmware/src/components/fm_agent/fm_kopplung.c` | Kopplung |
| `firmware/src/components/fm_core/fm_cert.c` / `.h` | Zertifikatsformat und Prüfung der Kette |
| `firmware/src/components/fm_core/fm_sig.c` / `.h` | Signatur von Anfragen und Antworten |
| `firmware/src/components/fm_agent/fm_sync.c` | Sync-Task, Jobs, signierte POST-Sitzungen |
| `firmware/src/components/fm_core/fm_rpc.c` / `.h` | Prüfung `rpc_open`, Allowlists, RPC-Format |
| `firmware/src/components/fm_agent/fm_rpc_geraet.c` | RPC-Task, Loopback, Riegel |
| `firmware/src/components/fm_web/fm_auth.c` | Loopback-Token `X-FM-Fern` |
| `firmware/src/components/fm_core/fm_netz.c` / `.h` | Netzkonfiguration, Probezeit, `pass_k` |
| `firmware/src/components/fm_agent/fm_http.c` / `.h` | HTTP-Client für Server und Miniserver |
| `firmware/src/components/fm_agent/fm_ms.c` / `.h` | Miniserver-Konfiguration und Test |
| `firmware/src/components/fm_agent/fm_collect.c` | Sammler (Miniserver-Abfragen) |
| `firmware/src/components/fm_core/fm_catalog.c` | Katalog der Systemwerte |
| `firmware/src/components/fm_core/fm_chartliste.c` | Prüfung der Chart-Listen |
| `firmware/src/components/fm_agent/fm_tresor_geraet.c` | K und Fernwartungs-Passwort (`t_fw`) |
| `firmware/src/partitions.csv`, `sdkconfig.defaults` | Partitionen und Build-Konfiguration |

## Anhang B – Kernfunktion `fm_rpc_oeffnen_pruefen` (gekürzt)

Auszug aus [ElbAutomation/SmartFleet-Gateway](https://github.com/ElbAutomation/SmartFleet-Gateway), `firmware/src/components/fm_core/fm_rpc.c`, Commit `f53ca37`, MIT License.

```c
if (!cJSON_IsNumber(id) || !cJSON_IsString(nonce) || !tss[0] || !cJSON_IsString(antwort) || !geraet[0])
    return abgelehnt(code, cap, "auftrag_unvollstaendig");
if (!riegel) return abgelehnt(code, cap, "riegel_geschlossen");
if (!k)      return abgelehnt(code, cap, "kein_tunnelpasswort");
if (jetzt - atoll(tss) > FM_RPC_FENSTER) return abgelehnt(code, cap, "zeitfenster_abgelaufen");
fm_rpc_hmac_hex(k, nonce->valuestring, geraet, "rpc_open", tss, hex);   /* HMAC(K, nonce\ngeraet\nrpc_open\nts) */
/* Vergleich in konstanter Zeit mit sodium_memcmp, sonst "hmac_falsch" */
s->ablauf = dauerhaft ? 0 : jetzt + FM_RPC_LAUFZEIT;   /* 21600 s = 6 h */
```
