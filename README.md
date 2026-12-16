# Edge Box – componenta de baze de date

Proiect: Edge Box (PoliHack v20), monitorizare pentru echipamente frigorifice și de ventilație.
Tehnologie: SQLite (better-sqlite3), server Node.js/TypeScript.

## 1. Ideea proiectului

**Edge Box** este un sistem **offline** de mentenanță predictivă și securitate pentru echipamentele unei afaceri mici (frigidere, ventilație, compresoare etc.).

- **Noduri ESP32-C3** montate pe fiecare echipament măsoară temperatura, curentul, vibrațiile, ușa, umiditatea, lumina.
- **Hub-ul ESP32-S3** primește datele prin radio, aplică limite de siguranță care nu pot fi modificate și este singurul care comandă relee și alarme.
- **Raspberry Pi 5** (legat la S3 prin serial) rulează serverul și interfața web: salvează datele, învață comportamentul normal, prezice defecte lente și folosește un model AI local (llama.cpp) pentru explicații și propuneri de configurare.
- **Omul decide**: orice schimbare de comportament (nod nou, praguri noi) trebuie aprobată de proprietar pe tableta locală.
- **Cloud (opțional, pe VPS)**: hub-ul trimite o copie a datelor, ca proprietarul să le vadă de oriunde; din cloud nu se pot trimite comenzi.

## 2. Interfața web

Aplicație web instalabilă (PWA) în React + Vite, servită de Pi pe rețeaua locală, cu autentificare prin PIN. Ecranele:

| Ecran | Ce arată / ce face |
|---|---|
| Overview | starea tuturor echipamentelor, valori live |
| Equipment | detaliile unui echipament: senzori, istoric, grafice |
| Alerts | alarmele și confirmarea lor de către operator |
| Prediction | prognoza pe 14 zile și explicația AI a anomaliilor |
| Approvals | aprobarea nodurilor noi și a propunerilor de configurare |
| Config history | toate versiunile de configurație, cu rollback |
| Security | atacurile respinse (HMAC fals, replay, comenzi interzise) și ce „gândește” sistemul |
| Sign in | PIN-ul pentru dashboard-ul local |
| Cloud sign in / Cloud account | în varianta cloud: login cu parolă + 2FA și legarea unui hub |

## 3. Cum comunică interfața web cu bazele de date

Browserul **nu accesează niciodată direct baza de date**. Totul trece prin serverul Node.js (Fastify), care validează cererea și apoi citește/scrie în SQLite prin interogări parametrizate.

```
Senzori → ESP32-S3 → (serial, cadre semnate HMAC) → server Pi → SQLite hub
                                                          ↓
Browser/tabletă ← REST (JSON) + WebSocket (live) ← server Pi
                                                          ↓ (lot de date, mTLS)
Browser oriunde ← REST (JSON) ← server cloud ← SQLite cloud (VPS)
```

- **Citire (REST)**: ecranele cer date prin `GET /api/v1/...` (`/nodes`, `/telemetry`, `/alerts`, `/security`, `/config/versions`, `/status`). Serverul face `SELECT` pe tabelele `telemetry`, `node_samples`, `events`, `inventory`, `config_versions` și răspunde cu JSON.
- **Live (WebSocket)**: `/api/v1/stream` trimite imediat fiecare citire sau alarmă nouă, imediat după ce a fost scrisă în baza de date, ca ecranele să se actualizeze fără reîncărcare.
- **Scriere (POST)**: acțiunile omului (aprobare nod, rollback, confirmare alarmă) intră prin `POST`, se scriu într-o tranzacție în `approvals`, `config_versions`, `config_results`, `alert_acks`, apoi comanda pleacă spre S3.
- **Cloud**: hub-ul trimite periodic loturi noi la `/ingest/v1/batch` (identificat prin certificat TLS); cursorii din `sync_state` țin minte ce s-a trimis. Interfața cloud citește prin `/api/v1/hubs` etc., doar datele contului logat.

## 4. Arhitectura datelor
| Baza | Unde | Rol |
|---|---|---|
| Hub (web/src/server/store/index.ts) | local, pe Raspberry Pi | telemetrie, evenimente, aprobări, configurații, jurnal AI |
| Cloud (web/src/server/cloud/store.ts) | pe VPS | conturi multi-utilizator, hub-uri legate, copia datelor de la hub-uri |
| Sync state (web/src/server/sync/state.ts) | pe hub | cursorii trimiterii incrementale hub → cloud |

## 5. Baza hub – 11 tabele
| Tabel | Ce stochează | Chei / constrângeri |
|---|---|---|
| telemetry | citiri senzori (min/max/avg pe fereastră) | PK id; index compus (node_id, sensor, received_ts, id) |
| node_samples | starea nodurilor pe fiecare fereastră | PK compus (seq, node_id); index de istoric |
| events | alarme și evenimente de securitate | PK seq |
| alert_acks | confirmări ale alarmelor | PK event_seq |
| inventory | nodurile cunoscute | PK node_id |
| approvals | jurnal de aprobări înlănțuit cu hash | previous + hash; trigger-e blochează UPDATE/DELETE |
| config_versions | toate versiunile de configurație | PK cfg_ver; append-only |
| config_results | rezultatul configurațiilor trimise | approval_id UNIQUE; index unic parțial WHERE status='pending' |
| command_results | rezultatul comenzilor | cmd_id UNIQUE |
| llm_journal | jurnalul apelurilor la AI-ul local | append-only |
| counters | contoare anti-replay | un singur rând: CHECK(id=1) |

## 6. Baza cloud – 9 tabele cu chei străine
accounts 1–* users; accounts 1–* hubs; hubs 1–* hub_telemetry / hub_node_samples / hub_events / hub_inventory / hub_config_versions; accounts 1–* link_codes (created_by → users, hub_id → hubs)
- users: email UNIQUE, role CHECK IN ('owner','viewer'), parolă doar ca hash, TOTP pentru 2FA, last_totp_step anti-reutilizare
- hubs: cert_fingerprint UNIQUE (identitate prin certificat TLS), last_batch_seq pentru idempotență
- link_codes: doar hash-ul codului, cu expirare și folosire unică
- tabelele hub_*: chei compuse (hub_id, …) → izolare între clienți; UNIQUE(hub_id, hub_row) împiedică duplicatele
- PRAGMA foreign_keys=ON

## 7. Concepte aplicate
- Integritate: PK, FK, chei compuse, UNIQUE, CHECK, NOT NULL
- Indexare: indecși compuși pentru interogări pe intervale de timp; index unic parțial
- Trigger-e pentru tabele append-only (audit imuabil) și jurnal înlănțuit cu hash
- Tranzacții ACID pentru scrieri pe mai multe tabele
- WAL + synchronous=FULL (concurență cititor/scriitor, durabilitate)
- Migrații versionate cu PRAGMA user_version (schema hub ajunge la versiunea 7, cloud la versiunea 2)
- Sincronizare incrementală și idempotentă hub → cloud (cursori, numere de lot, confirmări)
- Interogări parametrizate, parole/coduri hash-uite, izolare multi-tenant
- Serii temporale: timpul producerii (ts) separat de timpul primirii (received_ts)

## 8. Diagrame ER

### Baza de date HUB (Raspberry Pi)

```mermaid
erDiagram
  inventory {
    TEXT node_id PK
    INTEGER seq
    INTEGER received_ts
    TEXT node "JSON: mac, equip, senzori"
  }
  telemetry {
    INTEGER id PK
    INTEGER seq
    TEXT node_id FK "-> inventory.node_id"
    TEXT sensor
    INTEGER ts "timpul masurarii"
    INTEGER received_ts "timpul primirii"
    TEXT sample "JSON: min, max, avg"
  }
  node_samples {
    INTEGER seq PK
    TEXT node_id PK, FK "-> inventory.node_id"
    INTEGER node_seq
    INTEGER ts
    INTEGER received_ts
    INTEGER period_s
    INTEGER win
    INTEGER age_s
    INTEGER run_s
    INTEGER cyc
    TEXT relays
    INTEGER rssi
  }
  events {
    INTEGER seq PK
    TEXT node_id FK "-> inventory.node_id"
    INTEGER ts
    INTEGER received_ts
    TEXT event "JSON"
    INTEGER ts_skewed
  }
  alert_acks {
    INTEGER event_seq PK, FK "-> events.seq"
    INTEGER acked_ts
  }
  approvals {
    INTEGER id PK
    TEXT payload
    TEXT previous "hash-ul intrarii anterioare"
    TEXT hash
  }
  config_versions {
    INTEGER cfg_ver PK
    TEXT config
    TEXT hash
    TEXT approval_id FK "-> approvals.payload"
    INTEGER stored_ts
  }
  config_results {
    INTEGER ref_seq PK
    TEXT approval_id UK, FK "-> approvals.payload"
    INTEGER target_ver FK "-> config_versions.cfg_ver"
    INTEGER expires
    TEXT status "UNIQUE partial WHERE pending"
    TEXT reason
    INTEGER ack_seq
    INTEGER ack_ver
  }
  command_results {
    INTEGER ref_seq PK
    TEXT cmd_id UK
    TEXT action
    TEXT approval_id FK "-> approvals.payload"
    INTEGER expires
    TEXT status
    TEXT reason
    INTEGER ack_seq
    INTEGER ack_ver
  }
  llm_journal {
    INTEGER id PK
    INTEGER ts
    TEXT task
    TEXT status
    TEXT reason
    INTEGER duration_ms
    TEXT raw_output
  }
  counters {
    INTEGER id PK "CHECK id=1"
    INTEGER rx
    INTEGER tx
  }
  sync_state {
    INTEGER id PK "CHECK id=1"
    INTEGER linked
    INTEGER next_batch_seq
    INTEGER last_acked_seq
    INTEGER last_sync_ts
    INTEGER last_telemetry_id
    INTEGER last_node_sample_rowid
    INTEGER last_event_seq
    INTEGER last_ack_ts
  }
  inventory ||..o{ telemetry : "masoara"
  inventory ||..o{ node_samples : "raporteaza"
  inventory |o..o{ events : "genereaza"
  events ||..o| alert_acks : "confirmat de"
  approvals ||..o| config_versions : "produce"
  approvals ||..o| config_results : "rezultat"
  approvals |o..o{ command_results : "autorizeaza"
  config_versions ||..o{ config_results : "versiune tinta"
```
### Baza de date CLOUD (VPS)
```mermaid
erDiagram
  accounts {
    INTEGER id PK
    INTEGER created_ts
  }
  users {
    INTEGER id PK
    INTEGER account_id FK "-> accounts.id"
    TEXT email UK
    TEXT role "CHECK owner sau viewer"
    TEXT password_hash
    BLOB totp_secret
    INTEGER last_totp_step
    INTEGER created_ts
  }
  link_codes {
    TEXT code_hash PK
    INTEGER account_id FK "-> accounts.id"
    INTEGER created_by FK "-> users.id"
    INTEGER expires_ts
    INTEGER used_ts
    INTEGER hub_id FK "-> hubs.id"
  }
  hubs {
    INTEGER id PK
    INTEGER account_id FK "-> accounts.id"
    TEXT cert_fingerprint UK
    INTEGER linked_ts
    INTEGER last_batch_seq
    INTEGER last_sync_ts
    TEXT status
  }
  hub_inventory {
    INTEGER hub_id PK, FK "-> hubs.id"
    TEXT node_id PK
    INTEGER received_ts
    TEXT node
  }
  hub_telemetry {
    INTEGER id PK
    INTEGER hub_id FK "-> hubs.id"
    INTEGER hub_row
    TEXT node_id
    TEXT sensor
    INTEGER ts
    INTEGER received_ts
    TEXT sample
  }
  hub_node_samples {
    INTEGER hub_id PK, FK "-> hubs.id"
    INTEGER seq PK
    TEXT node_id PK
    INTEGER ts
    INTEGER received_ts
    INTEGER win
    INTEGER run_s
    INTEGER cyc
    TEXT relays
  }
  hub_events {
    INTEGER hub_id PK, FK "-> hubs.id"
    INTEGER seq PK
    TEXT node_id
    INTEGER ts
    INTEGER received_ts
    TEXT event
    INTEGER acked_ts
  }
  hub_config_versions {
    INTEGER hub_id PK, FK "-> hubs.id"
    INTEGER cfg_ver PK
    TEXT hash
    TEXT approval_id
    TEXT approved_by
    INTEGER approved_ts
    TEXT source
    TEXT nodes
    TEXT diff
  }
  accounts ||--|{ users : "are"
  accounts ||--o{ hubs : "detine"
  accounts ||--o{ link_codes : "emite"
  users ||--o{ link_codes : "creeaza"
  hubs |o--o| link_codes : "legat prin"
  hubs ||--o{ hub_inventory : ""
  hubs ||--o{ hub_telemetry : ""
  hubs ||--o{ hub_node_samples : ""
  hubs ||--o{ hub_events : ""
  hubs ||--o{ hub_config_versions : ""
```
