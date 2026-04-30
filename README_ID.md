# K24Klik Monitoring Stack

## Gambaran Umum Proyek

Repository ini berisi monitoring stack tingkat produksi untuk platform K24Klik Order API. Stack ini menyediakan observabilitas menyeluruh mulai dari metrik tingkat host hingga tingkat container, notifikasi alert secara proaktif, dan dashboard Grafana yang sudah dikonfigurasi otomatis — semuanya dapat dijalankan hanya dengan satu perintah `docker compose up -d`.

**Layanan yang dipantau:**

- K24Klik API Gateway (`:8080`)
- Order Service (`:3001`)
- Drug Service (`:3002`)
- Worker Process
- PostgreSQL (`:5432`)
- Redis (`:6379`)

**Komponen dalam stack ini:**


| Komponen                     | Peran                                                            |
| ---------------------------- | ---------------------------------------------------------------- |
| **Prometheus**               | Pengambilan dan penyimpanan metrik, evaluasi aturan alert        |
| **Grafana**                  | Dashboard visualisasi, dikonfigurasi otomatis (auto-provisioned) |
| **Alertmanager**             | Perutean dan deduplikasi alert (webhook Slack)                   |
| **node-exporter**            | Metrik tingkat host (CPU, RAM, disk, jaringan)                   |
| **cAdvisor**                 | Metrik per-container (CPU, memori, I/O jaringan)                 |
| **redis-exporter** *(bonus)* | Metrik instance Redis                                            |


---

## Diagram Arsitektur

```
┌─────────────────────────────────────────────────────────────────┐
│                    K24Klik Monitoring Stack                      │
│                                                                  │
│  ┌──────────────┐    scrape     ┌─────────────────────────────┐ │
│  │  Prometheus  │◄──────────────│  node-exporter   :9100      │ │
│  │  :9090       │◄──────────────│  cadvisor        :8080      │ │
│  │              │◄──────────────│  alertmanager    :9093      │ │
│  │              │◄──────────────│  redis-exporter  :9121      │ │
│  └──────┬───────┘               └─────────────────────────────┘ │
│         │ alerts                                                  │
│         ▼                                                         │
│  ┌──────────────┐    webhook    ┌─────────────────────────────┐ │
│  │ Alertmanager │──────────────►│  Slack #alerts-production   │ │
│  │  :9093       │               └─────────────────────────────┘ │
│  └──────────────┘                                                 │
│                                                                   │
│  ┌──────────────┐    queries    ┌─────────────────────────────┐ │
│  │   Grafana    │──────────────►│  Prometheus  :9090          │ │
│  │   :3000      │               └─────────────────────────────┘ │
│  └──────────────┘                                                 │
└─────────────────────────────────────────────────────────────────┘

Layanan Aplikasi K24Klik (di luar stack ini):
  API Gateway :8080 | Order Service :3001 | Drug Service :3002
  Worker Process | PostgreSQL :5432 | Redis :6379
```

---

## Prasyarat

```
- Docker >= 24.0
- Docker Compose plugin >= 2.24 (docker compose v2, BUKAN docker-compose v1)
- OS: Linux (Ubuntu 20.04+, Debian 11+) atau macOS 13+
- Port yang harus tersedia: 3000, 9090, 9093, 9100, 8080, 9121
- RAM minimum: 2GB bebas
```

> **Catatan mengenai redis-exporter:** Layanan `redis-exporter` mengasumsikan terdapat container Redis bernama `redis` yang berada pada Docker network `monitoring` yang sama. Jika Redis berjalan secara eksternal (di host atau network lain), perbarui nilai `REDIS_ADDR` pada `docker-compose.yml` agar mengarah ke host/IP Redis yang sebenarnya, contoh: `redis://192.168.1.100:6379`.

---

## Cara Menjalankan (Langkah demi Langkah)

```bash
# 1. Clone repository
git clone <url-repo-anda>
cd monitoring-stack

# 2. Jalankan stack
docker compose up -d

# 3. Tunggu sekitar 60 detik hingga semua layanan berstatus healthy
docker compose ps

# 4. Verifikasi bahwa target Prometheus berstatus UP
open http://localhost:9090/targets

# 5. Buka dashboard Grafana
open http://localhost:3000
# Login: admin / k24monitoring2026
# Navigasi ke: Dashboards → K24Klik → K24Klik Order API — Infrastructure Overview

# 6. Verifikasi aturan alert
open http://localhost:9090/rules

# 7. Verifikasi Alertmanager
open http://localhost:9093
```

---

## URL Antarmuka dan Kredensial


| Layanan        | URL                                                            | Kredensial                |
| -------------- | -------------------------------------------------------------- | ------------------------- |
| Grafana        | [http://localhost:3000](http://localhost:3000)                 | admin / k24monitoring2026 |
| Prometheus     | [http://localhost:9090](http://localhost:9090)                 | —                         |
| Alertmanager   | [http://localhost:9093](http://localhost:9093)                 | —                         |
| node-exporter  | [http://localhost:9100/metrics](http://localhost:9100/metrics) | —                         |
| cAdvisor       | [http://localhost:8080](http://localhost:8080)                 | —                         |
| redis-exporter | [http://localhost:9121/metrics](http://localhost:9121/metrics) | —                         |


---

## Keputusan Teknis

**Keputusan 1: Ambang batas disk ditetapkan di 20%**

Prometheus TSDB menyimpan data time-series secara lokal. Dengan retensi default 15 hari dan pengambilan data dari 5 exporter setiap 15 detik, pertumbuhan TSDB bisa cukup signifikan. Ambang batas 20% memberikan waktu yang cukup bagi engineer on-call (biasanya beberapa jam) untuk bertindak sebelum disk penuh dan Prometheus berhenti menulis data. Ambang batas 15% terlalu ketat untuk eskalasi di luar jam kerja; 20% menyeimbangkan antara sensitivitas dan kemampuan untuk ditindaklanjuti.

**Keputusan 2: `for: 2m` pada HighCPUUsage**

Lonjakan CPU bersifat umum dan sementara, lonjakan singkat saat deployment restart atau cache miss Redis tidak seharusnya membangunkan tim. Window 2 menit menyaring noise dari lonjakan sementara yang sah, sekaligus tetap menangkap beban yang berkelanjutan dan perlu diselidiki. `CriticalCPUUsage` di atas 95% menggunakan `for: 1m` karena pada level tersebut periode mana pun yang bertahan benar-benar berbahaya bagi kepatuhan SLA.

**Keputusan 3: `depends_on` Grafana dengan `condition: service_healthy`**

Provisioning datasource Grafana terhubung ke Prometheus saat startup. Jika Prometheus belum siap, uji datasource gagal dan dashboard mungkin tidak termuat dengan benar. Penggunaan `condition: service_healthy` memastikan Prometheus terkonfirmasi sehat sebelum Grafana mulai berjalan, mencegah race condition pada `docker compose up -d`.

**Keputusan 4: Recording rules untuk CPU dan memori**

`k24klik:cpu_usage:avg5m` dan `k24klik:memory_usage:pct` dihitung terlebih dahulu setiap 15 detik. Ekspresi yang sama digunakan di: 

- aturan alert, 
- 3 panel Grafana, dan 
- kueri time-series pada dashboard.

Tanpa recording rules, Prometheus mengevaluasi ulang perhitungan `rate()` + `avg()` yang mahal untuk setiap konsumen. Recording rules menghitung sekali dan menyimpan hasilnya, mengurangi waktu evaluasi dari O(n_konsumen × biaya_query) menjadi O(1 × biaya_query). Ini penting ketika Grafana melakukan refresh setiap 30 detik oleh banyak pengguna dashboard secara bersamaan.

---

## Penjelasan Referensi PromQL

Kueri CPU inti:

```promql
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```


| Bagian                                | Penjelasan                                                       |
| ------------------------------------- | ---------------------------------------------------------------- |
| `node_cpu_seconds_total{mode="idle"}` | Counter detik yang dihabiskan setiap core CPU dalam kondisi idle |
| `rate(...[5m])`                       | Mengubah counter menjadi laju per detik dalam jendela 5 menit    |
| `avg by(instance)(...)`               | Merata-rata seluruh core CPU per instance host                   |
| `* 100`                               | Mengubah pecahan (0–1) menjadi persentase                        |
| `100 - (...)`                         | Membalik persentase idle menjadi persentase penggunaan           |


---

## Keterbatasan yang Diketahui


| Item                                                             | Alasan                                                                                                                                                    |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| URL webhook Slack yang sesungguhnya                              | Memerlukan workspace Slack aktif. URL dummy `http://localhost:5001` digunakan sebagai placeholder. Ganti dengan Slack incoming webhook yang sebenarnya.   |
| Metrik tingkat aplikasi (HTTP request rate, latensi, error rate) | Layanan aplikasi K24Klik tidak mengekspos endpoint `/metrics` dalam lingkup tes ini. Perlu instrumentasi layanan Node.js/Go dengan library `prom-client`. |
| TLS/HTTPS pada Grafana                                           | Di luar lingkup stack pengembangan lokal. Untuk produksi, gunakan reverse proxy (Nginx/Traefik) dengan Let's Encrypt.                                     |
| Prometheus `remote_write`                                        | Tidak dikonfigurasi. Untuk retensi jangka panjang, integrasikan dengan Thanos atau Grafana Mimir.                                                         |


---

## Pemecahan Masalah

**Dashboard Grafana tidak termuat saat pertama kali dijalankan:**

```bash
docker compose restart grafana
```

Kondisi ini jarang terjadi, namun bisa muncul jika Prometheus membutuhkan waktu lebih lama dari yang diharapkan. Konfigurasi `depends_on: condition: service_healthy` biasanya mencegah hal ini.

**Target Prometheus menampilkan status DOWN:**

- Pastikan semua container berjalan: `docker compose ps`
- Periksa network monitoring: `docker network inspect monitoring-stack_monitoring`
- Untuk node-exporter di macOS, `/proc` dan `/sys` mungkin tidak tersedia — ini adalah perilaku yang diharapkan; exporter akan kembali menggunakan metrik host yang tersedia.

**Konflik port:**

```bash
# Periksa proses mana yang menggunakan suatu port (contoh: 9090)
lsof -i :9090
```

**Menghentikan stack:**

```bash
# Hentikan tanpa menghapus volume (data tetap tersimpan)
docker compose down

# Hentikan dan hapus semua data (mulai dari awal)
docker compose down -v
```

