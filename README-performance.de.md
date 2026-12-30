# Real-World Performance: `rsync` Backup über `stunnel-aioc`

Dieses Dokument fasst einen realen Produktions-Messlauf von **`rsync` über `stunnel-aioc`** (`UTFC + LIC` Stream-Kompression ausgehandelt via TLS ALPN `"aioc"`) auf einem **Raspberry Pi (`aarch64`)** zusammen.

---

## 1. Ausgangslage & Lastprofil

Während des gemessenen Backup-Laufs war die Internetanbindung durch parallele Hintergrundlast realitätsnah ausgelastet:

* **Quelle:** `/home`-Dateisystem eines Linux-Arbeitsplatzrechners (gemischter Datenbestand: Quellcode, Konfigurationsdateien, Dokumente, E-Mails, Binärdaten sowie bereits komprimierte Medien/Archive).
* **Zielsystem:** Backup-Server (`backup`, Raspberry Pi `aarch64`, openSUSE).
* **Parallele Netzlast während des Backups:**
  1. Laufendes **2-Stunden-YouTube-Video** im Hintergrund.
  2. Kontinuierlich **einlaufende E-Mails**.
  3. Ein **zweites, parallel laufendes Backup**.

---

## 2. Gemessene Übertragungs- und Kompressionswerte

Aus den Syslog-Einträgen des `stunnel-aioc`-Servers (`backup`, `2026-12-30T13:25:56+01:00`):

```text
Connection closed: 2216728 byte(s) sent to TLS, 274668028 byte(s) sent to socket
AIOC TX: 2316940 -> 2205910 B (4.8% saved) | UTFC saved: 1486 B (2 pkts), LIC saved: 120070 B (49 pkts), bypass: 10290 pkts
AIOC RX: 274668028 -> 214162019 B (22.0% saved) | UTFC saved: 555175 B (416 pkts), LIC saved: 59718971 B (29687 pkts), bypass: 1336 pkts
```

### Empfangsrichtung (`AIOC RX` – Eingehender `rsync`-Backup-Strom vom `/home`-Dateisystem)

| Metrik | Messwert |
| :--- | ---: |
| **Unkomprimierte Nutzdaten (Klartext)** | **274.668.028 Bytes** (~261,94 MiB) |
| **Komprimierte Daten auf der Leitung** | **214.162.019 Bytes** (~204,24 MiB) |
| **Netto-Dateneinsparung (RX)** | **60.506.009 Bytes (~57,70 MiB / 22,0 %)** |
| **Stufe 1 (`UTFC` Codepage-Kompression)** | **555.175 Bytes** gespart (über 416 Chunks) |
| **Stufe 2 (`LIC` Markov-Kompression)** | **59.718.971 Bytes** gespart (über 29.687 Chunks) |
| **Entropie-Bypass (`0x7F` Fast-Path)** | **1.336 Chunks** (bereits komprimierte Dateien ohne CPU-Last durchgereicht) |

### Senderichtung (`AIOC TX` – `rsync`-Block-Checksummen & Steuerdaten)

| Metrik | Messwert |
| :--- | ---: |
| **Unkomprimierte Steuerdaten (Klartext)** | **2.316.940 Bytes** (~2,21 MiB) |
| **Komprimierte Daten auf der Leitung** | **2.205.910 Bytes** (~2,10 MiB) |
| **Netto-Dateneinsparung (TX)** | **111.030 Bytes (~108,4 KiB / 4,8 %)** |
| **Stufe 1 (`UTFC` Codepage-Kompression)** | **1.486 Bytes** gespart (2 Chunks) |
| **Stufe 2 (`LIC` Markov-Kompression)** | **120.070 Bytes** gespart (49 Chunks) |
| **Entropie-Bypass (`0x7F` Fast-Path)** | **10.290 Chunks** (kurze interaktive `rsync`-Quittungen & Hash-Blöcke) |

---

## 3. Technische Bewertung

1. **Hohe Real-World-Einsparung auf gemischten `/home`-Daten:**
   Obwohl ein `/home`-Verzeichnis typischerweise bereits einen erheblichen Anteil vor-komprimierter Dateien enthält (Bilder, Videos, `.gz`/`.xz`/`.zst`-Archive, Browser-Caches), reduzierte `stunnel-aioc` das eingehende Datenvolumen um **über 60,5 MB (22,0 %)**.
2. **Effektiver Entropie-Vorfilter (`0x7F` Bypass):**
   Die **1.336 Bypass-Chunks** im Empfangspfad zeigen, dass vor-komprimierte Dateien im `/home`-Verzeichnis sofort erkannt und ohne Rechenzeitverlust auf dem Raspberry Pi (`aarch64`) durchgereicht wurden.
3. **Schutz kleiner interaktiver Kontrollpakete (`TX`):**
   Auf dem Rückkanal (`rsync`-Prüfsummen und kleine Steuerblöcke unterhalb der Kompressionsschwelle bzw. mit hoher Hash-Entropie) schützte der Bypass-Mechanismus **10.290 kleine Chunks** vor Latenz- und Längen-Overhead, während komprimierbare Dateilisten-Blöcke dennoch **120 KB** einsparten.
4. **Stabiler Parallelbetrieb unter Netzlast:**
   Trotz gleichzeitigem 2-Stunden-Videostream, einlaufenden E-Mails und einem zweiten parallelen Backup-Job lief der TLS-ALPN-Tunnel über `stunnel-aioc` stabil und fehlerfrei durch.
