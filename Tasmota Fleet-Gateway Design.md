# Tasmota Fleet-Gateway – Design (Entwurf)

**Stand:** 2026-12-17 · **Version:** 0.1 (Entwurf zur Diskussion) · **Autor:** Noschvie
**Lizenz:** © Noschvie, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
**Grundlage:** [SmartFleet-Gateway Analyse Iststand](SmartFleet-Gateway%20Analyse%20Iststand.md), PMSS-Architektur ([phylax-mqtt-security-service](https://github.com/Noschvie/phylax-mqtt-security-service), `docs/mqtt-security-overview.md` v1.1)

> **Ziel**
> Ein Gateway auf Basis von Tasmota (ESP32-S3) verbindet einen oder mehrere Loxone Miniserver beim Kunden mit einem eigenen Center. Funktionsumfang wie beim SmartFleet-Gateway: Monitoring, Inventar, Meldungen, Charts, Backup. **Keine Befehle an den Miniserver.** Transport über MQTT mit TLS zum eigenen Broker, verwaltet über PMSS. WireGuard optional, nur für die Wartung des Gateways.

---

## 1. Entscheidungen

| Nr. | Entscheidung | Quelle |
|---|---|---|
| E-1 | Eigenes Center mit eigenem MQTT-Broker. Broker = Mosquitto 2.1 mit Dynamic Security, verwaltet ausschließlich über PMSS | Vorgabe |
| E-2 | Gateway mit WLAN **und** Ethernet (W5500 über SPI) | Vorgabe |
| E-3 | Umfang wie SmartFleet, nur lesend gegenüber dem Miniserver | Vorgabe |
| E-4 | Logik im Gerät in Berry, auf einem selbst gebauten Tasmota32-S3-Image | Vorgabe |
| E-5 | Drei getrennte Schichten: Transport, Anwendungsprotokoll, Fachmodule | Iststand, Kap. 8 |
| E-6 | Sicherheit liegt in der Anwendungsschicht (Ende-zu-Ende signiert). Transport-TLS ist die zweite Schicht | Iststand, Kap. 8 |
| E-7 | Das Center darf dem Gateway **keine** rohen Tasmota-Befehle schicken (`cmnd/...` gesperrt). Alles läuft über signierte Jobs aus einer Allowlist | neu |
| E-8 | WireGuard ist kein Transport für das Anwendungsprotokoll, sondern ein eigener Wartungszugang, nur bei Bedarf und nur mit Freigabe vor Ort | neu |

---

## 2. Architekturüberblick

```
 Kunde (LAN)                                   Center
┌──────────────────────────────┐              ┌───────────────────────────────────────────┐
│ Loxone Miniserver 1..8       │              │  Keycloak (OIDC, 2FA für security-admin)  │
│        ▲ HTTP(S) lesend      │              │        ▲                                  │
│        │ Basic Auth          │              │        │ Token                            │
│ ┌──────┴───────────────────┐ │              │  Center-UI ── Center-Backend ── DB        │
│ │ Tasmota Fleet-Gateway    │ │  MQTT/TLS    │                 │  ▲    │                 │
│ │ ESP32-S3, WLAN/ETH       │─┼──── 8883 ────┼─► Mosquitto ◄───┘  │    │ REST            │
│ │                          │ │  (ausgehend) │   + DynSec ◄── PMSS┘    ▼                 │
│ │ Fachmodule               │ │              │                     Bulk-Endpunkt (HTTPS)  │
│ │ Anwendungsprotokoll      │─┼──── HTTPS ───┼─► (Backup, Inventar)                      │
│ │ Transport-Adapter        │ │  (ausgehend) │                                           │
│ └──────────────────────────┘ │              │  WG-Hub (optional) ── Wartungs-Jumphost   │
│        └──── WireGuard ──────┼──(nur bei ───┼─►                                         │
│              (optional)      │   Wartung)   │                                           │
└──────────────────────────────┘              └───────────────────────────────────────────┘
```

| Komponente | Aufgabe |
|---|---|
| **Gateway** | Tasmota mit Berry-Treiber: Fachmodule, Anwendungsprotokoll, Transport-Adapter |
| **Mosquitto + DynSec** | Broker. Authentifizierung und Topic-Rechte pro Gateway |
| **PMSS** | einziger DynSec-Admin. Legt Gateway-Clients, Rollen und Passwörter an |
| **Center-Backend** | MQTT-Client des Centers: prüft Signaturen, speichert Werte, erzeugt signierte Jobs und Sollzustand, ruft PMSS bei der Kopplung |
| **Center-UI** | Bedienoberfläche, Anmeldung über Keycloak |
| **Bulk-Endpunkt** | HTTPS-Upload für große Daten (Backup, Inventar), gleiche Signaturen wie MQTT |
| **WG-Hub** | optional, Gegenstelle für Wartungstunnel, Peers voneinander isoliert |

---

## 3. Schichtenmodell

| Schicht | Aufgabe | Weiß nichts von |
|---|---|---|
| **Fachmodule** | Daten erheben (Miniserver, Tasmota-Status), Jobs ausführen (Backup, Inventar) | Transport, Signaturen |
| **Anwendungsprotokoll** | Identität, Umschlag, Signatur, Replay-Schutz, Sollzustand, Jobs, Quittungen, Freigabe der Wartung | MQTT, HTTP, WireGuard |
| **Transport** | Zustellen von Byte-Folgen, Verbindung halten, Zustand melden | Inhalt der Nachrichten |

### 3.1 Schnittstellen

**Fachmodul → Anwendungsprotokoll**

| Funktion | Zweck |
|---|---|
| `melden(typ, body)` | Messwerte, Meldung, Inventar-Zusammenfassung |
| `job_registrieren(name, handler, pruefung)` | Job in die Allowlist aufnehmen; `pruefung` validiert die Parameter |
| `soll(name)` | Teil des Sollzustands lesen (z. B. Chart-Liste) |
| `bulk(art, stream)` | großen Inhalt über den Bulk-Kanal senden |

**Anwendungsprotokoll → Transport**

| Funktion | Zweck |
|---|---|
| `senden(kanal, bytes, qos)` | `kanal` = `up` oder `ack` |
| `bei_empfang(cb)` | `cb(kanal, bytes)`, `kanal` = `down` oder `soll` |
| `zustand()` | `verbunden`, `getrennt`, Zeit der letzten Zustellung |

Ein zweiter Transport (z. B. HTTPS-Polling wie bei SmartFleet) ist damit ein weiterer Adapter, ohne Änderung an den oberen Schichten.

---

## 4. Transport

### 4.1 MQTT mit TLS (Standard)

| Punkt | Festlegung |
|---|---|
| Listener | 8883, TLS, Anmeldung mit Passwort (PMSS-Listener „Clients mit TLS“) |
| TLS | Tasmota BearSSL, `USE_MQTT_TLS`, mindestens TLS 1.2. Prüfung des Servers über CA bzw. Fingerprint; Wechsel des Serverzertifikats über `MqttFingerprint2` (PMSS 7.1) |
| Benutzer | `MqttUser` = Tasmota-`Topic` des Gateways, z. B. `gw-a4cf12345678` (PMSS-Konvention D-15) |
| Passwort | 24 Zeichen, von PMSS erzeugt, Übergabe verschlüsselt bei der Kopplung (Kap. 5.3) |
| Später | Listener 8885 mit Client-Zertifikat (`USE_MQTT_CLIENT_CERT`, Schlüssel per `TLSKey`), sobald PMSS bzw. das Center App-Zertifikate ausstellt (PMSS Frage 30) |

### 4.2 Topics

| Topic | Richtung | QoS | Retained | Inhalt |
|---|---|---|---|---|
| `fleet/<user>/up` | Gateway → Center | 1 | nein | signierte Nachrichten: `status`, `werte`, `meldung`, `inventar` |
| `fleet/<user>/ack` | Gateway → Center | 1 | nein | signierte Quittungen zu Jobs |
| `fleet/<user>/down` | Center → Gateway | 1 | nein | signierte Jobs |
| `fleet/<user>/soll` | Center → Gateway | 1 | **ja** | signierter Sollzustand, kommt nach jedem Verbindungsaufbau sofort an |
| `tele/<user>/LWT` | Gateway → Broker | 1 | ja | Online/Offline (Tasmota-Standard) |

Das Präfix `fleet/` trennt das Anwendungsprotokoll von den normalen Tasmota-Topics. Für den Transport sind alle Payloads nur Byte-Folgen.

### 4.3 Rechte im Broker (DynSec über PMSS)

Rolle `tf_role_gateway` (generisch, mit `%u`, Mosquitto ≥ 2.1):

| ACL-Typ | Topic | Erlaubt |
|---|---|---|
| `publishClientSend` | `fleet/%u/up` | ✅ |
| `publishClientSend` | `fleet/%u/ack` | ✅ |
| `publishClientSend` | `tele/%u/LWT` | ✅ |
| `subscribePattern` | `fleet/%u/down` | ✅ |
| `subscribePattern` | `fleet/%u/soll` | ✅ |
| `publishClientReceive` | `fleet/%u/down`, `fleet/%u/soll` | ✅ |
| alles andere, insbesondere `cmnd/#` | | ❌ (Deny-by-default, PMSS D-16) |

Rolle `tf_role_fleet_center` für das Center-Backend:

| ACL-Typ | Topic | Erlaubt |
|---|---|---|
| `subscribePattern` / `publishClientReceive` | `fleet/+/up`, `fleet/+/ack`, `tele/+/LWT` | ✅ |
| `publishClientSend` | `fleet/+/down`, `fleet/+/soll` | ✅ |
| `publishClientSend` | `cmnd/#` | ❌ |

> **Wichtig (E-7)**
> Weil `cmnd/<user>/#` für das Gateway nicht freigegeben ist, erreicht es kein roher Tasmota-Befehl über MQTT, auch nicht `Backlog`, `MqttPassword` oder `Upgrade`. Fernsteuerung gibt es nur über signierte Jobs. Das schließt auch einen kompromittierten Broker oder ein kompromittiertes Center-Konto mit bloßen MQTT-Rechten aus.

### 4.4 Bulk-Kanal (HTTPS)

- Große Inhalte (Backup, `LoxAPP3.json`, Projektdatei) passen nicht sinnvoll in MQTT-Nachrichten des Tasmota-Clients (begrenzte Paketgröße).
- Upload per Berry-`webclient` (HTTPS POST) in Stücken an den Bulk-Endpunkt des Centers.
- Jedes Stück trägt denselben signierten Umschlag wie MQTT-Nachrichten; der Endpunkt prüft ihn. Der Bulk-Kanal ist damit nur ein weiterer Transport-Adapter.
- Ablauf: Job `backup_jetzt` → Gateway lädt hoch → Quittung mit Prüfsumme über `ack`.

### 4.5 WireGuard (Wartungszugang, optional)

| Punkt | Festlegung |
|---|---|
| Build | `#define USE_WIREGUARD`, Konfiguration in `wireguard.conf` |
| Start | `AutoConnect 0`. Der Tunnel öffnet nur über den Job `wartung_oeffnen` (Freigabe Kap. 5.6) oder vor Ort |
| Dauer | Zeitlimit (z. B. 2 h), danach `WGStop`. Zusätzlich sofort zu bei geschlossenem Riegel |
| Gegenstelle | WG-Hub im Center, ein Peer pro Gateway, `PersistentKeepalive 25` |
| Erreichbar | nur die Tasmota-Weboberfläche des Gateways (mit `WebPassword`), vom Wartungs-Jumphost aus |
| Isolation | Firewall am Hub: Peers untereinander gesperrt, nur Jumphost → Gateway-Port 80 |
| Nicht erreichbar | Miniserver und Kunden-LAN (Tasmota routet nicht) |

> **Risiko**
> WireGuard unter Tasmota ist laut Dokumentation nur über WLAN getestet. Betrieb über W5500 muss getestet und ggf. mit der Community gelöst werden. Bis dahin ist der Wartungszugang über Ethernet ❌ nicht verfügbar; das Anwendungsprotokoll ist davon nicht betroffen.

---

## 5. Anwendungsprotokoll

### 5.1 Schlüssel im Gerät

| Schlüssel | Algorithmus | Zweck |
|---|---|---|
| `geraet_sig` | Ed25519 (`crypto.ED25519`) | Signatur aller Nachrichten des Gateways |
| `geraet_box` | X25519 (`crypto.EC_C25519`) | Empfang verschlüsselter Geheimnisse (MQTT-Passwort bei der Kopplung) |
| `center_pub` | Ed25519, gepinnt | Prüfung aller Nachrichten des Centers |
| `K` | PBKDF2-HMAC-SHA256 aus dem Wartungs-Passwort | Freigabe der Wartung (Kap. 5.6). **Nur K wird gespeichert, nie das Passwort** |

Beide privaten Schlüssel entstehen im Gerät und verlassen es nie.

### 5.2 Umschlag

JWS Compact Serialization (RFC 7515) mit EdDSA (RFC 8037), damit das Center Standardbibliotheken nutzen kann:

```
b64u(header) . b64u(payload) . b64u(signatur)
```

Header:

```json
{ "alg": "EdDSA", "kid": "<user>", "typ": "fleet+jws" }
```

Payload:

```json
{ "v": 1, "site": "<user>", "seq": 1042, "ts": 1734418800, "nonce": "<16 Byte b64u>",
  "typ": "status|werte|meldung|inventar|ack|job|soll|bulk", "body": { } }
```

Regeln:

- Signiert wird die übertragene Byte-Folge `b64u(header).b64u(payload)`, nie ein neu serialisiertes Objekt.
- Center → Gateway mit dem Center-Schlüssel, `kid` = Kennung des Centers.
- `site` muss zum MQTT-Benutzer bzw. Topic passen; sonst verwerfen.

### 5.3 Kopplung

Problem: Ein Gateway beim Kunden ist für das Center nicht erreichbar, der Weg von PMSS/TasmoFleet über `Backlog MqttPassword` (PMSS 6.2) entfällt. Lösung: Kopplung über den Bulk-Endpunkt mit Freigabe durch `security-admin`.

1. **Bereitstellungscode** im Center erzeugen: `FG1-<b64u{u, t, f}>`
   - `u`: URL des Bulk-Endpunkts, `t`: Einmal-Token (24 h), `f`: Fingerabdruck von `center_pub`
   - dazu Broker-Adresse und CA-Fingerprint für MQTT
2. **Code am Gateway eingeben** (lokale Weboberfläche bzw. Berry-Seite). Gateway erzeugt `geraet_sig` und `geraet_box`.
3. `GET <u>/hello`: Center liefert `center_pub`, signiert. Gateway prüft den Fingerabdruck gegen `f`, sonst Abbruch **vor** dem Senden des Tokens.
4. `POST <u>/enroll`: Token, beide öffentlichen Schlüssel, MAC, Firmware, signiert mit `geraet_sig`.
5. **Freigabe im Center** durch eine Person mit `security-admin` (2FA). Das Center ruft PMSS per Token-Exchange (Scope `write`):
   - Client `gw-<mac>` mit Passwort anlegen, Gruppe/Rolle `tf_role_gateway`
6. Gateway fragt `GET <u>/enroll/<id>` ab, bis die Freigabe da ist. Antwort, signiert mit `center_pub`:
   - `user`, Broker, CA-Fingerprint
   - Passwort verschlüsselt an `geraet_box` (X25519 + HKDF + AES-GCM bzw. ChaCha20-Poly1305)
7. Gateway setzt `MqttHost`, `MqttPort 8883`, `MqttUser`, `MqttPassword`, `Topic`, verbindet sich und meldet `status`.

> **Begründung**
> In Produktion hat kein Dienstkonto bei PMSS den Scope `write` (PMSS 7.2). Eine Kopplung braucht deshalb immer eine Person mit 2FA. Das passt zum Grundsatz von PMSS und verhindert, dass ein gestohlener Token allein ein Gerät in die Flotte bringt.

### 5.4 Replay-Schutz

- `seq` pro Richtung streng steigend; das Gateway speichert die letzte Center-`seq`, das Center die letzte Gateway-`seq`.
- `ts` darf höchstens 300 s abweichen (Uhr über NTP; ohne gestellte Uhr keine Verarbeitung).
- Der retained Sollzustand trägt seine eigene `seq`; ein älterer wird ignoriert.

### 5.5 Nachrichten und Jobs

**Gateway → Center**

| `typ` | Inhalt | Takt |
|---|---|---|
| `status` | Firmware, Uptime, Heap, PSRAM, RSSI bzw. Link, Zustand der Module, Riegel | 60 s und bei Änderung |
| `werte` | Messwerte der Fachmodule (Batch) | 60 s |
| `meldung` | Ereignisse (Message Center, Erreichbarkeit, Fehler) | sofort |
| `inventar` | Zusammenfassung aus `LoxAPP3.json` (Name, Seriennummer, Typ, Projekt, Version) | bei Änderung |
| `ack` | Quittung zu Job: `id`, `ok`, `code`, `daten` | nach Job |

**Center → Gateway: Jobs (Allowlist)**

| Job | Parameter (streng geprüft) | Wirkung |
|---|---|---|
| `ping` | – | Quittung |
| `inventar_neu` | `msno` 1..8 | Inventar sofort neu lesen |
| `backup_jetzt` | `msno` 1..8 | Backup über den Bulk-Kanal |
| `projekt_neu` | `msno` 1..8 | Projektdatei neu einlesen |
| `firmware_update` | `version` aus Liste des Centers | Tasmota-OTA aus der festen `OtaUrl` |
| `wartung_oeffnen` | `nonce`, `ts`, `antwort`, `dauer` | WireGuard-Tunnel öffnen (Kap. 5.6) |
| `wartung_schliessen` | – | Tunnel schließen |

Unbekannte Jobs oder ungültige Parameter werden mit Fehlercode quittiert und nicht ausgeführt.

**Sollzustand (`soll`, retained)**

| Feld | Inhalt |
|---|---|
| `charts` | Liste `{msno, id, name}`, `id` nur `[0-9A-Za-z-]{1,64}` |
| `intervalle` | Takte innerhalb fester Grenzen |
| `firmware` | erlaubte Version |

### 5.6 Freigabe der Wartung

Wie bei SmartFleet, mit den Lehren aus dem Iststand:

- **Riegel** vor Ort: Schalter in der lokalen Weboberfläche oder Taster am Gerät, gespeichert im Gerät. Ohne offenen Riegel keine Wartung.
- **Wartungs-Passwort** vom Kunden, vor Ort gesetzt. Gespeichert wird nur `K`.
- Job `wartung_oeffnen` mit `antwort = HMAC-SHA256(K, nonce \n site \n "wartung_oeffnen" \n ts)`. Das Center kennt das Passwort nicht; der Techniker gibt es im Browser ein, die Antwort wird dort berechnet.
- Prüfreihenfolge: Parameter vollständig → Riegel offen → K vorhanden → `ts` ≤ 300 s → HMAC (Vergleich in konstanter Zeit) → `WGConnect`.
- Ende bei Zeitlimit, Riegel zu, neuem Passwort, Neustart oder `wartung_schliessen`; Ende wird gemeldet.

> **Einschränkung**
> Berry `PBKDF2_HMAC_SHA256` erlaubt höchstens 10 000 Iterationen (SmartFleet: 600 000). Optionen: Mindestlänge und Stärke des Passworts erzwingen, oder die Ableitung mehrfach verketten (nicht standardkonform, im Center identisch umzusetzen). Entscheidung offen.

---

## 6. Fachmodule

### 6.1 Loxone Miniserver (nur lesend)

| Punkt | Festlegung |
|---|---|
| Anzahl | bis 8 Miniserver, nur private IPv4-Adressen |
| Zugang | HTTP(S) mit Basic Auth über Berry-`webclient`. Zugangsdaten nur im Gerät; nie in Nachrichten, Logs oder Quittungen |
| Rechte | Benutzer mit Admin-Rechten, geprüft über `/jdev/cfg/ip` |
| Konfiguration | nur lokal am Gateway, nicht über Jobs |

Abfragen (gleich wie SmartFleet, Iststand Kap. 4.2):

| Bereich | Endpunkt | Takt |
|---|---|---|
| Systemwerte | `/jdev/sys/cpu`, `/heap`, `/numtasks`, `/check`, `/temperature` | 60 s |
| Konfiguration | `/jdev/cfg/version`, `/ip`, `/timezoneoffset` | stündlich |
| Projektversion | `/jdev/sps/LoxAPPversion3` | 5 min |
| Inventar | `/data/LoxAPP3.json` | nur bei neuer Projektversion |
| Status | `/data/status` | 5 min |
| Geräte-Monitor | `/jdev/sps/io/<uuid>/all` | 5 min |
| Message Center | `/jdev/sps/io/<uuid>/getEntries/2` | 5 min |
| Charts | `/jdev/sps/io/<id>/all` aus `soll.charts` | 5 min |
| Backup | `/dev/fslist`, `/dev/fsget` | nur per Job |

Pfade sind fest im Modul. Vom Center kommen nur geprüfte Parameter (`msno`, IDs), nie Pfade.

> **Offen**
> `LoxAPP3.json` kann mehrere MB groß sein. Zu prüfen: Download per `webclient` direkt in eine Datei, Auswertung in Teilen, Bedarf an PSRAM. Ebenso das Streamen von `/dev/fsget` in den Bulk-Kanal ohne Zwischenspeicher.

### 6.2 Gateway-Status

Eigene Werte für `status`: Tasmota-Version, Uptime, freier Heap und PSRAM, WLAN-RSSI bzw. Ethernet-Link, MQTT-Verbindungen, Zustand jedes Miniservers, Riegel, Wartung offen ja/nein.

### 6.3 Weitere Module (später)

Durch die Trennung der Schichten möglich, ohne Änderung an Protokoll oder Transport: z. B. KNX über das Tasmota-KNX-Modul, Modbus, Zähler.

---

## 7. Gerät und Build

| Punkt | Festlegung |
|---|---|
| Hardware | Seeed XIAO ESP32-S3 Plus (16 MB Flash, 8 MB PSRAM) + WIZ850io (W5500), wie SmartFleet-Trägerplatine |
| Ethernet | Tasmota `USE_ETHERNET`, `EthType 8` (W5500, SPI) – auf XIAO-S3-Pins zu testen |
| Firmware | eigener Tasmota32-S3-Build, eigener OTA-Server (z. B. `ota.example.org`) |
| Berry | Treiber als `.tapp` bzw. Dateien im Dateisystem: `fleet_transport.be`, `fleet_proto.be`, `fleet_loxone.be`, `fleet_status.be` |

Build-Optionen:

```c
#define USE_ETHERNET
#define USE_MQTT_TLS
#define USE_WIREGUARD                         // optional, Wartung
#define USE_BERRY_CRYPTO_ED25519
#define USE_BERRY_CRYPTO_EC_C25519
#define USE_BERRY_CRYPTO_HKDF_SHA256
#define USE_BERRY_CRYPTO_PBKDF2_HMAC_SHA256
#define USE_BERRY_CRYPTO_CHACHA_POLY          // oder AES_GCM
```

---

## 8. Sicherheitsbewertung gegenüber SmartFleet

| Punkt | SmartFleet | Fleet-Gateway |
|---|---|---|
| Nur ausgehende Verbindungen | ✅ | ✅ |
| Identität pro Gerät, Schlüssel im Gerät erzeugt | ✅ | ✅ |
| Ende-zu-Ende-Signatur zusätzlich zu TLS | ✅ | ✅ |
| Standardformat für Signaturen (JWS/EdDSA) | ❌ | ✅ |
| Transport austauschbar | ❌ | ✅ |
| Broker-Rechte pro Gerät, Deny-by-default | – | ✅ (DynSec über PMSS) |
| Kopplung nur mit Freigabe durch Person mit 2FA | ❌ | ✅ |
| Keine rohen Befehle aus der Ferne | ✅ | ✅ (`cmnd/#` gesperrt) |
| Wartung nur mit Riegel und Kunden-Passwort | ✅ | ✅ |
| Wartungs-Passwort nicht im Klartext gespeichert | ❌ | ✅ |
| Stärke der Passwort-Ableitung | ✅ 600 000 | ❌ 10 000 (Berry-Grenze) |
| Fernzugriff auf die echte Weboberfläche | ✅ über RPC | ✅ über WireGuard, ❌ über Ethernet ungetestet |
| Flash-Verschlüsselung | ❌ | ❌ (bei Tasmota nicht vorgesehen, Risiko bleibt) |
| Signaturprüfung des Firmware-Images | ❌ | ❌ (Tasmota-OTA ohne Signatur, nur feste `OtaUrl` über HTTPS) |
| Miniserver-Zugang ohne Zertifikatsprüfung | ❌ | ❌ (selbst signiert, gleiche Lage) |

---

## 9. Phasen

| Phase | Inhalt | Ergebnis |
|---|---|---|
| 0 | Hardware: Tasmota auf XIAO-S3 mit W5500, WLAN und ETH | ✅/❌ Ethernet läuft |
| 1 | Transport: MQTT/TLS zu Mosquitto 8883, Client und Rolle `tf_role_gateway` von Hand über PMSS | Gateway verbindet sich, `cmnd/#` nachweislich gesperrt |
| 2 | Anwendungsprotokoll: Umschlag, Signaturen, `status`, `soll`, `ping`, Center-Backend minimal | signierte Nachrichten in beide Richtungen |
| 3 | Fachmodul Loxone: Systemwerte, Inventar, Meldungen, Charts | Werte im Center |
| 4 | Kopplung mit Bereitstellungscode und Freigabe über PMSS | Gateway ohne Handarbeit in der Flotte |
| 5 | Bulk-Kanal und Backup | Backup im Center |
| 6 | Wartung: Riegel, Wartungs-Passwort, WireGuard (zuerst WLAN, dann ETH) | Tunnel nur mit Freigabe |

---

## 10. Offene Punkte

- [ ] Broker: Mosquitto 2.1 + DynSec (PMSS) bestätigen
- [ ] W5500 unter Tasmota am XIAO ESP32-S3 testen (`EthType 8`, Pinbelegung)
- [ ] WireGuard über Ethernet testen, ggf. mit der Community
- [ ] Paketgröße des Tasmota-MQTT-Clients prüfen und Grenzen für `werte`/`inventar` festlegen
- [ ] Berry-`webclient`: Download in Datei, Streaming, TLS-Verhalten gegenüber dem Miniserver
- [ ] Speicherort der Schlüssel in Tasmota (Dateisystem bzw. `persist`) und Schutz bewerten
- [ ] PBKDF2-Grenze 10 000: Entscheidung über Passwortregeln oder verkettete Ableitung
- [ ] Zufallsquelle für Schlüssel und Nonces in Berry festlegen (Hardware-RNG)
- [ ] Center-Backend: Technologie, Datenhaltung (z. B. TimescaleDB), Anbindung an PMSS per Token-Exchange
- [ ] Bulk-Endpunkt: Format der Stücke, Verschlüsselung des Backups Ende-zu-Ende
- [ ] Firmware-Updates: Schutz der `OtaUrl`, ggf. eigene Prüfung der Prüfsumme über Berry vor `Upgrade`
- [ ] Lizenz des Projekts festlegen

---

## Anhang A – Skizze Transport-Adapter (Berry)

```berry
# fleet_transport.be – Skizze, API von mqtt laut Tasmota-Doku
class FleetMqtt
  var user, cb
  def init(user, cb)
    self.user = user
    self.cb = cb
    mqtt.subscribe("fleet/" + user + "/down", / t, i, s, b -> self.empfang("down", b))
    mqtt.subscribe("fleet/" + user + "/soll", / t, i, s, b -> self.empfang("soll", b))
  end
  def empfang(kanal, b)
    self.cb(kanal, b)
    return true                      # nicht als Tasmota-Befehl weiterreichen
  end
  def senden(kanal, bytes_)
    mqtt.publish("fleet/" + self.user + "/" + kanal, bytes_, false)
  end
  def zustand()
    return mqtt.connected() ? "verbunden" : "getrennt"
  end
end
```

## Anhang B – Rolle `tf_role_gateway` (Prüfung von Hand mit `mosquitto_ctrl`)

Zum Testen in Phase 1, später ausschließlich über PMSS:

```sh
mosquitto_ctrl -o ctrl.conf dynsec createRole tf_role_gateway
mosquitto_ctrl -o ctrl.conf dynsec addRoleACL tf_role_gateway publishClientSend    'fleet/%u/up'   allow
mosquitto_ctrl -o ctrl.conf dynsec addRoleACL tf_role_gateway publishClientSend    'fleet/%u/ack'  allow
mosquitto_ctrl -o ctrl.conf dynsec addRoleACL tf_role_gateway publishClientSend    'tele/%u/LWT'   allow
mosquitto_ctrl -o ctrl.conf dynsec addRoleACL tf_role_gateway subscribePattern     'fleet/%u/down' allow
mosquitto_ctrl -o ctrl.conf dynsec addRoleACL tf_role_gateway subscribePattern     'fleet/%u/soll' allow
mosquitto_ctrl -o ctrl.conf dynsec addRoleACL tf_role_gateway publishClientReceive 'fleet/%u/down' allow
mosquitto_ctrl -o ctrl.conf dynsec addRoleACL tf_role_gateway publishClientReceive 'fleet/%u/soll' allow
```

`mosquitto_ctrl` endet auch bei „Not authorized“ mit Code 0 (PMSS-Testergebnis 10): Ausgabe prüfen.
