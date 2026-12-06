# IF3141-Implementasi-K03-G01

Implementasi Sistem Informasi Operasional Percetakan **PT ELNI** menggunakan **Odoo 17 Community** (Docker) dengan modul *custom* `elni_printing`.

Tugas Besar IF3141 Sistem Informasi, Semester I 2026/2027, Institut Teknologi Bandung.

---

## Identitas Kelompok

| | |
|---|---|
| **Kelompok** | Kelompok 01 (**G01**) |
| **Kelas** | **K03** |
| **Nama Sistem** | Sistem Informasi Operasional Percetakan PT ELNI (modul Odoo `elni_printing`) |
| **Perusahaan** | PT ELNI, usaha percetakan *digital printing* dengan cabang Pasteur (pusat), Cimahi, dan Bojongsoang, Bandung |

| NIM | Nama |
|---|---|
| 13524012 | Tengku Naufal Saqib |
| 13524015 | Mahatma Brahmana |
| 13524036 | Edward David Rumahorbo |
| 13524081 | Alya Nur Rahmah |
| 13524138 | Ahmad Rinofaros Muchtar |

---

## Deskripsi Sistem

PT ELNI adalah percetakan yang melayani pelanggan *retail* dan korporat (B2B) di tiga cabang produksi. Sebelum sistem ini dibuat, pesanan dicatat berulang kali di Google Sheets, MeisterTask, dan catatan tiap bagian. Antrean produksi disusun manual, stok bahan di tiap cabang sulit dipantau, persetujuan desain dan pembelian tidak tercatat dengan jelas, dan data keuangan harus diketik ulang ke Accurate. Akibatnya, pesanan sering terlambat, terjadi cetak ulang karena warna tidak sesuai, dan manajemen kesulitan menilai kinerja operasional.

Sistem ini memusatkan seluruh alur operasional PT ELNI di Odoo melalui modul *custom* `elni_printing` yang dibangun dari nol (*Custom Add-Ons From Scratch*). Alurnya dimulai dari pesanan yang cukup dicatat sekali, baik oleh Sales/CSO maupun oleh pelanggan B2B lewat portal. Dari pesanan itu, sistem otomatis membentuk Surat Perintah Kerja (SPK) yang terkunci sampai tiga syarat terpenuhi: *preview* desain disetujui pelanggan, jadwal produksi disetujui Manajemen, dan stok bahan di cabang produksi mencukupi. Sistem kemudian mendukung penjadwalan produksi berbasis prioritas, pencatatan produksi dan *Quality Control*, stok multi-lokasi dengan peringatan batas minimum, RFQ dengan persetujuan Manager Keuangan, penyerahan pesanan, notifikasi pesanan siap, *invoice* dan piutang B2B, Dasbor KPI, pengelolaan akun dan *log* aktivitas, serta ekspor data ke Accurate.

Fitur yang diimplementasikan (F-01 sampai F-13, sesuai FR-01 sampai FR-13 pada Milestone 3):

| ID | Fitur |
|---|---|
| F-01 | Pencatatan Pesanan dan Pembentukan SPK Otomatis |
| F-02 | Persetujuan *Preview* Desain dan Pencatatan Revisi |
| F-03 | Rekomendasi Antrean dan Jadwal Produksi |
| F-04 | Pencatatan Produksi, Pemakaian Bahan, dan *Quality Control* |
| F-05 | Pengelolaan Stok Multi-Lokasi dan Peringatan Batas Minimum |
| F-06 | Pengajuan RFQ dan Persetujuan Pembelian |
| F-07 | Pencatatan Status Penyerahan Pesanan |
| F-08 | Notifikasi Otomatis Pesanan Siap Diambil |
| F-09 | Portal Pelanggan B2B untuk Pemesanan dan Pelacakan Status |
| F-10 | Pembuatan *Invoice* dan Pemantauan Piutang B2B |
| F-11 | *Dashboard* KPI Operasional |
| F-12 | Pengelolaan Akun, Hak Akses, dan *Log* Aktivitas |
| F-13 | Ekspor Data Penjualan dan Pembelian untuk Accurate |

---

## Cara Menjalankan Sistem

### Prasyarat

- Docker (Docker Desktop di Windows/Mac) dan Git
- Port `8069` belum dipakai aplikasi lain

### 1. Clone repository

```bash
git clone https://github.com/alyanrrhma/IF3141-Implementasi-K03-G01.git
cd IF3141-Implementasi-K03-G01
```

**Expected result:** folder repository berisi `docker-compose.yml`, `custom_addons/elni_printing`, `config/`, dan `scripts/`.

![Hasil clone repository](docs/images/01-clone.png)

### 2. Siapkan file `.env`

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

Buka `.env`, lalu ganti `POSTGRES_PASSWORD` dengan password bebas. Nilai lain (`ODOO_DB_NAME=odoo_app`, `ODOO_PORT=8069`) boleh dibiarkan.

**Expected result:** file `.env` tersedia dengan `POSTGRES_PASSWORD` yang sudah diisi.

![Isi file .env](docs/images/02-env.png)

### 3. Jalankan database dan pasang modul beserta data demo

```bash
docker compose up -d db
docker compose run --rm web odoo -d odoo_app -i elni_printing --stop-after-init
```

Perintah kedua membuat database `odoo_app`, memasang modul `elni_printing`, dan memuat data demo (akun tiap *role*, cabang, produk, bahan, dan pelanggan contoh). Langkah ini harus dijalankan **sebelum** `docker compose up -d` yang pertama. Kalau tidak, database sudah telanjur dibuat dengan opsi `--without-demo=all` dan akun demo tidak ikut terpasang.

**Expected result:** log diakhiri baris seperti `Modules loaded.` dan `Stopping gracefully`, tanpa `ERROR`.

![Log pemasangan modul](docs/images/03-install-modul.png)

### 4. Jalankan Odoo

```bash
docker compose up -d
```

**Expected result:** container `db` dan `web` berstatus *running* (`docker compose ps`).

![Container berjalan](docs/images/04-compose-up.png)

### 5. Buka Odoo di browser

Buka <http://localhost:8069>, lalu login dengan salah satu akun pada bagian [Kredensial](#kredensial), misalnya `sales@elni.test` / `demo`.

**Expected result:** halaman login Odoo muncul.

![Halaman login](docs/images/05-halaman-login.png)

### 6. Gunakan sistem sesuai *role*

Setelah login, menu **PT ELNI** (Penjualan, Produksi, Persediaan, Pembelian, Keuangan, Laporan, Konfigurasi) hanya menampilkan bagian yang sesuai hak akses akun.

**Expected result (Sales/CSO):** daftar Pesanan pada menu Penjualan › Pesanan.

![Beranda Sales](docs/images/06-beranda-sales.png)

**Expected result (Logistik):** menu Persediaan › Stok per Lokasi; bahan yang stoknya di bawah batas minimum ditandai merah.

![Contoh tampilan Logistik](docs/images/08-contoh-logistik.jpg)

### 7. Buka portal pelanggan B2B

Login dengan `pelanggan@elni.test` / `demo`. Akun ini adalah akun portal, jadi Odoo langsung membuka halaman *My account* yang berisi menu **Pesanan Cetak**.

**Expected result:** halaman *My account* dengan menu Pesanan Cetak.

![Portal pelanggan](docs/images/07-portal-pelanggan.png)

### Perintah lain

| Keperluan | Perintah |
|---|---|
| Lihat log | `docker compose logs -f web` |
| Berhenti (data tetap) | `docker compose down` |
| Berhenti dan **menghapus data** | `docker compose down -v` |
| *Upgrade* modul setelah mengubah model | `docker compose run --rm web odoo -d odoo_app -u elni_printing --stop-after-init` |
| Menjalankan test modul | `docker compose run --rm web odoo -d odoo_test -i elni_printing --test-enable --test-tags /elni_printing --stop-after-init` |
| Backup / restore database | `./scripts/export_db.sh` / `./scripts/import_db.sh` (Windows: `.cmd`) |

---

## Kredensial

Semua akun di bawah ini berasal dari data demo modul (`custom_addons/elni_printing/demo/demo.xml`) dan **hanya untuk database lokal atau demo**.

| *Role* | Email login | Password | Menu utama |
|---|---|---|---|
| Administrator Odoo | `admin` | `admin` | Seluruh menu dan pengaturan Odoo |
| Sales, CSO & GA | `sales@elni.test` | `demo` | Penjualan (Pesanan, Notifikasi Pesanan Siap, Penyerahan) |
| Designer | `designer@elni.test` | `demo` | Penjualan › Preview Desain |
| Operator Produksi | `operator@elni.test` | `demo` | Produksi › Work Order |
| Quality Assurance | `qa@elni.test` | `demo` | Produksi › Quality Check |
| Logistik & Pembelian | `logistik@elni.test` | `demo` | Persediaan, Pembelian › RFQ & Pembelian |
| Manager Keuangan | `fm@elni.test` | `demo` | Pembelian › Persetujuan Pembelian |
| A/R Staff | `ar@elni.test` | `demo` | Keuangan › Piutang |
| Chief Akunting | `akunting@elni.test` | `demo` | Keuangan › Ekspor Accurate, Impor Saldo Awal |
| Manajemen | `manajemen@elni.test` | `demo` | Produksi › Jadwal Produksi, Laporan › Dasbor KPI, Konfigurasi › Pengaturan |
| IT & Tech | `it@elni.test` | `demo` | Konfigurasi (Pengguna, Hak Akses, Log Aktivitas, Status Backup) |
| Pelanggan B2B (portal) | `pelanggan@elni.test` | `demo` | Portal › Pesanan Cetak |

---

## Struktur Repository

| Path | Isi |
|---|---|
| `custom_addons/elni_printing/` | Modul *custom* PT ELNI: `models/`, `views/`, `security/`, `data/`, `demo/`, `wizard/`, `tests/` |
| `custom_addons/starter_cats/` | Modul contoh dari template asisten |
| `config/odoo.conf` | Konfigurasi Odoo untuk *development* |
| `scripts/` | Skrip backup/restore database dan skrip data demo tambahan |
| `docs/images/` | Screenshot untuk README |

---

## Kesimpulan dan Saran

**Kesimpulan.** Ketiga belas kebutuhan fungsional pada Milestone 3 berhasil diimplementasikan dalam satu modul Odoo, sehingga alur PT ELNI dari pesanan sampai pelaporan kini tercatat di satu sistem. Pesanan cukup dicatat sekali, SPK tidak bisa dikerjakan sebelum desain, jadwal, dan stok siap, stok di tiga cabang terpantau beserta peringatan batas minimumnya, dan pembelian bernilai besar wajib disetujui Manager Keuangan. Manajemen dapat memantau ketepatan waktu, rasio cetak ulang, dan pemakaian bahan langsung dari Dasbor KPI. Hak akses per jabatan dan *log* aktivitas menjaga setiap pengguna tetap pada tugasnya dan setiap perubahan dapat ditelusuri.

**Saran.** Pengiriman notifikasi WhatsApp masih dilakukan manual oleh CSO, sehingga ke depan dapat diintegrasikan dengan WhatsApp Business API. Pertukaran data dengan Accurate juga masih berbasis file CSV dan dapat dikembangkan menjadi integrasi otomatis setelah masa transisi. Selain itu, aturan prioritas antrean saat ini tetap di kode dan belum memperhitungkan kapasitas per mesin atau pola musiman, sehingga dapat dikembangkan agar lebih fleksibel. Sebelum dipakai di lingkungan produksi, gunakan `config/odoo.prod.conf.example`, ganti seluruh password demo, dan aktifkan backup terjadwal.
