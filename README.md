# docker-app

Kumpulan file `docker-compose` untuk menjalankan layanan infrastruktur sehari-hari (file server, media server, web server, database, message broker, cache) di satu mesin Linux.

Setiap sub-folder bersifat **standalone**: satu folder = satu stack = satu layanan. Tidak ada compose file di root, jadi tidak ada cara menjalankan semuanya sekaligus dari folder ini.

- Repository: `https://github.com/badruti94/docker-app.git`
- Branch utama: `main`
- Commit terakhir: `df6144b first init` (6 file, 78 baris)
- Status working tree: `README.md` dan `.gitignore` belum di-commit

## Prasyarat

Diverifikasi di host ini:

| Komponen | Versi |
|---|---|
| Docker Engine | 29.1.3 (build f52814d) |
| Docker Compose | v5.0.0 |

Tidak ada dependensi lain (tidak ada Dockerfile, tidak ada build lokal — semua memakai image resmi dari registry).

## Struktur

```
docker-app/
├── dufs/          docker-compose.yaml   file server HTTP
├── jellyfin/      docker-compose.yml    media server
├── nginx/         docker-compose.yaml   web server contoh
├── postgres/      docker-compose.yaml   PostgreSQL 16
├── rabbit-mq/     docker-compose.yaml   RabbitMQ + management UI
└── redis/         docker-compose.yaml   Redis 7
```

## Ringkasan layanan

| Folder | Image | Container | Port host → container | Volume | Restart |
|---|---|---|---|---|---|
| `dufs` | `sigoden/dufs:latest` | `dufs` | 5000 → 5000 | bind `/media/badru/BADRU-HDE/Videos` → `/data` (**ro**) | `unless-stopped` |
| `jellyfin` | `jellyfin/jellyfin:latest` | `jellyfin` | 8096 → 8096 | `./config`, `./cache`, `./media` (**ro**) | `unless-stopped` |
| `nginx` | `nginx:latest` | `nginx-example` | 3000 → 80 | — | tidak diset |
| `postgres` | `postgres:16-alpine` | `postgres-example` | 5432 → 5432 | named volume `pgdata` | tidak diset |
| `rabbit-mq` | `rabbitmq:3-management` | `rabbitmq_server` | 5672 → 5672, 15672 → 15672 | named volume `rabbitmq_data` | tidak diset |
| `redis` | `redis:7-alpine` | `redis-example` | 6379 → 6379 | named volume `redis-data` | tidak diset |

## Cara pakai

Jalankan dari dalam folder layanan yang diinginkan:

```bash
cd postgres
docker compose up -d          # start di background

docker compose ps             # cek status
docker compose logs -f        # lihat log
docker compose down           # stop + hapus container (volume tetap)
docker compose down -v        # stop + hapus container DAN volume (data hilang)
```

Ganti `postgres` dengan `redis`, `rabbit-mq`, `nginx`, `jellyfin`, atau `dufs`.

Karena tidak ada compose root, untuk menyalakan beberapa stack sekaligus harus dipanggil per folder:

```bash
for d in postgres redis rabbit-mq; do (cd "$d" && docker compose up -d); done
```

## Detail per layanan

### dufs — file server HTTP

```yaml
image: sigoden/dufs:latest
ports: ["5000:5000"]
volumes: ["/media/badru/BADRU-HDE/Videos:/data:ro"]
command: /data -A
```

- `-A` / `--allow-all` mengaktifkan semua operasi (upload, delete, dsb), tetapi volume di-mount `:ro` sehingga operasi tulis tetap gagal di level filesystem.
- Sumber bind adalah **path absolut ke drive eksternal** `/media/badru/BADRU-HDE`, bukan path relatif. Drive itu harus sudah ter-mount sebelum container dijalankan.
- **Kondisi saat ini (terverifikasi):** drive `BADRU-HDE` tidak ter-mount (`/media/badru/` hanya berisi `Windows-SSD`). Container `dufs` masih `Up 16 hours` (mount menempel pada inode lama), `GET http://127.0.0.1:5000/` menjawab `200` tetapi index kosong — tidak ada satu pun file yang tersaji. Perbaikan: mount drive-nya, lalu `cd dufs && docker compose up -d --force-recreate`.

### jellyfin — media server

- Berjalan sebagai `user: 1000:1000` (UID:GID pengguna host).
- Folder `./config`, `./cache`, `./media` **belum ada** di repo. Docker akan membuatnya otomatis dengan owner `root`, sehingga Jellyfin (UID 1000) berpotensi gagal menulis ke `config`/`cache`. Buat manual lebih dulu:

```bash
cd jellyfin
mkdir -p config cache media
sudo chown -R 1000:1000 config cache media
docker compose up -d
```

- `./media` di-mount read-only: Jellyfin tidak bisa menulis metadata/transcode ke dalam media (metadata tetap ditulis ke `./config`, aman).
- Akses web UI: `http://localhost:8096`.

### nginx — contoh web server

- Hanya memetakan port `3000:80`, tanpa volume dan tanpa restart policy.
- Cocok sebagai placeholder; halaman default nginx akan tampil di `http://localhost:3000`.
- Tanpa `restart`, container tidak akan hidup lagi setelah reboot host atau Docker daemon restart.

### postgres — PostgreSQL 16

- Hanya `POSTGRES_PASSWORD: root` yang diset. Artinya user default `postgres`, database default `postgres`, dan password `root` — **kredensial lemah yang di-hardcode di repo**.
- Data persisten di named volume `pgdata`; `docker compose down -v` akan menghapusnya.
- Untuk pemakaian nyata tambahkan `POSTGRES_USER`, `POSTGRES_DB`, dan pindahkan password ke file `.env` (yang di-ignore git).

### rabbit-mq — RabbitMQ + management UI

- Image `rabbitmq:3-management` menyertakan UI di port `15672`; AMQP di `5672`.
- `hostname: rabbitmq-vps` di-hardcode, data di named volume `rabbitmq_data`.
- Healthcheck memakai `rabbitmq-diagnostics check_running` + `check_local_alarms` (interval 5s, retries 30, start_period 30s) sehingga status `healthy` bisa dipakai untuk menunggu broker siap.
- User default `guest`/`guest` hanya diizinkan login dari loopback; untuk diakses dari mesin lain buat user baru via `rabbitmqctl`.

### redis — Redis 7

- `--appendonly yes` (AOF aktif) → data persisten di volume `redis-data`.
- Tanpa password dan tanpa `protected-mode` override: jangan diekspos ke internet apa adanya.

## Catatan operasional di host ini

Status container yang sedang berjalan saat README ini dibuat:

| Container | Image | Status | Port host |
|---|---|---|---|
| `dufs` | `sigoden/dufs:latest` | Up 16 jam | 5000 |
| `ioa-verify-rabbit` | `rabbitmq:3-management` | Up 3 hari | 5672, 15672 |
| `ioa-verify-redis` | `redis:7-alpine` | Up 3 hari | 6379 |

Konsekuensinya:

1. **Konflik port.** `rabbit-mq` dan `redis` di repo ini tidak bisa dinyalakan sekarang: port 5672, 15672, dan 6379 sudah dipegang container dari project lain (`ioa-verify-*`). Hentikan container tersebut lebih dulu, atau ubah mapping port di compose file.
2. **dufs menyajikan direktori kosong** karena drive sumbernya tidak ter-mount (lihat bagian dufs).
3. **Kunci `version:` sudah dihapus.** Dulu `nginx`, `postgres`, dan `redis` memakai `version: "3.8"`; Docker Compose v2+ mengabaikannya dan mencetak warning `the attribute version is obsolete`. Ketiga baris itu sudah dihilangkan dan seluruh 6 stack kini lolos `docker compose config` tanpa warning.
4. **`.gitignore` sudah ditambahkan** (sebelumnya tidak ada). Yang di-ignore: `jellyfin/config/`, `jellyfin/cache/`, `jellyfin/media/`, `.env` (kecuali `.env.example`), file kunci, log, file override compose, serta artefak OS/editor. Dicek dengan `git check-ignore`: aturan bekerja, sementara semua `docker-compose.y*ml` tetap ter-track.
5. **Hanya 2 dari 6 stack punya `restart: unless-stopped`.** Untuk layanan yang harus hidup setelah reboot (`postgres`, `redis`, `rabbit-mq`), tambahkan `restart: unless-stopped`.

## Racikan cepat: menyalakan semua yang aman

```bash
# 1. pastikan tidak ada konflik port
docker ps --format '{{.Names}}\t{{.Ports}}'

# 2. siapkan folder jellyfin
cd jellyfin && mkdir -p config cache media && sudo chown -R 1000:1000 config cache media && cd ..

# 3. nyalakan stack yang port-nya bebas
(cd nginx && docker compose up -d)
(cd jellyfin && docker compose up -d)

# 4. dufs hanya setelah drive BADRU-HDE ter-mount
mount | grep BADRU-HDE && (cd dufs && docker compose up -d --force-recreate)
```

## Lisensi

MIT License — lihat [LICENSE](LICENSE). Copyright (c) 2026 Badru. Bebas dipakai, diubah, dan didistribusikan ulang dengan tetap menyertakan notice hak cipta.

File `.yaml` di repo ini hanya konfigurasi; image yang dipakai (`jellyfin/jellyfin`, `postgres`, `redis`, `rabbitmq`, `sigoden/dufs`, `nginx`) tunduk pada lisensi masing-masing proyek — Jellyfin GPL-2.0, PostgreSQL License, Redis: lihat catatan di bawah, RabbitMQ MPL-2.0, dufs MIT/Apache-2.0, nginx BSD-2-Clause.

> Catatan Redis: rilis resmi `redis:7-alpine` dari Docker Hub dibuat sebelum perubahan lisensi Redis 7.4 (RSALv2/SSPLv1). Kalau nanti naik ke `redis:8` atau image resmi terbaru, cek ulang lisensinya karena tidak lagi BSD-3.