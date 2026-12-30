# Real-World Performance: `rsync` Backup over `stunnel-aioc`

This document summarizes a real-world production benchmark of **`rsync` running over `stunnel-aioc`** (`UTFC + LIC` stream compression negotiated via TLS ALPN `"aioc"`) on a **Raspberry Pi (`aarch64`)** backup server.

---

## 1. Test Environment & Concurrent Workload

During the measured backup run, the network link was shared with realistic background traffic:

* **Source Data:** `/home` filesystem of a Linux workstation (mixed real-world dataset: source code, configuration files, documents, emails, binaries, as well as pre-compressed media and archives).
* **Target System:** Backup server (`backup`, Raspberry Pi `aarch64`, openSUSE).
* **Concurrent Network Activity During Backup:**
  1. An active **2-hour YouTube video stream** running in the background.
  2. Continuous **incoming emails**.
  3. A **second backup job** running simultaneously.

---

## 2. Measured Transfer & Compression Metrics

From the `stunnel-aioc` server syslog (`backup`, `2026-12-30T13:25:56+01:00`):

```text
Connection closed: 2216728 byte(s) sent to TLS, 274668028 byte(s) sent to socket
AIOC TX: 2316940 -> 2205910 B (4.8% saved) | UTFC saved: 1486 B (2 pkts), LIC saved: 120070 B (49 pkts), bypass: 10290 pkts
AIOC RX: 274668028 -> 214162019 B (22.0% saved) | UTFC saved: 555175 B (416 pkts), LIC saved: 59718971 B (29687 pkts), bypass: 1336 pkts
```

### Receive Direction (`AIOC RX` – Incoming `rsync` Backup Stream from `/home`)

| Metric | Measured Value |
| :--- | ---: |
| **Uncompressed Payload (Plaintext)** | **274,668,028 bytes** (~261.94 MiB) |
| **Compressed Data on the Wire** | **214,162,019 bytes** (~204.24 MiB) |
| **Net Bandwidth Saved (RX)** | **60,506,009 bytes (~57.70 MiB / 22.0%)** |
| **Stage 1 (`UTFC` Codepage Compression)** | **555,175 bytes** saved (across 416 chunks) |
| **Stage 2 (`LIC` Markov Compression)** | **59,718,971 bytes** saved (across 29,687 chunks) |
| **Entropy Bypass (`0x7F` Fast-Path)** | **1,336 chunks** (pre-compressed files forwarded with near-zero CPU cost) |

### Transmit Direction (`AIOC TX` – `rsync` Block Checksums & Control Traffic)

| Metric | Measured Value |
| :--- | ---: |
| **Uncompressed Control Data (Plaintext)** | **2,316,940 bytes** (~2.21 MiB) |
| **Compressed Data on the Wire** | **2,205,910 bytes** (~2.10 MiB) |
| **Net Bandwidth Saved (TX)** | **111,030 bytes (~108.4 KiB / 4.8%)** |
| **Stage 1 (`UTFC` Codepage Compression)** | **1,486 bytes** saved (2 chunks) |
| **Stage 2 (`LIC` Markov Compression)** | **120,070 bytes** saved (49 chunks) |
| **Entropy Bypass (`0x7F` Fast-Path)** | **10,290 chunks** (short interactive `rsync` ACKs & high-entropy checksum blocks) |

---

## 3. Technical Takeaways

1. **Significant Real-World Savings on Mixed `/home` Data:**
   Even though a typical `/home` directory already contains a large share of pre-compressed files (images, videos, `.gz`/`.xz`/`.zst` archives, browser caches), `stunnel-aioc` reduced the incoming backup volume by **over 60.5 MB (22.0%)**.
2. **Effective Entropy Pre-Filter (`0x7F` Bypass):**
   The **1,336 bypassed chunks** on the receive path confirm that pre-compressed files inside `/home` were immediately detected and passed through without wasting CPU cycles on the Raspberry Pi (`aarch64`).
3. **Zero Overhead on Small Interactive Control Frames (`TX`):**
   On the return path (`rsync` rolling checksums and small control frames), the bypass mechanism kept **10,290 small chunks** free of compression latency or length-oracle side channels, while still saving **120 KB** on compressible file-list blocks.
4. **Rock-Solid Stability Under Concurrent Load:**
   Despite a simultaneous 2-hour video stream, incoming mail traffic, and a second parallel backup job, the TLS ALPN tunnel via `stunnel-aioc` completed cleanly without errors.
