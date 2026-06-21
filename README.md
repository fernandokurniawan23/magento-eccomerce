# Magento 2 E-Commerce (Mage-OS)

Proyek ini adalah instalasi lengkap **Magento 2 (Mage-OS)** yang dijalankan menggunakan infrastruktur **Docker Compose** dari Mark Shust's `docker-magento`. Lingkungan ini sudah terkonfigurasi dengan sampel data Luma, kustomisasi mata uang Rupiah, dan penyesuaian harga ke format lokal.

## Persyaratan Sistem

Pastikan sistem Anda (Windows/WSL2 atau Linux/Mac) sudah terinstal:
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- [Composer](https://getcomposer.org/)

## Arsitektur & Perubahan Utama

- **Web & App Server**: Nginx + PHP-FPM
- **Database**: MariaDB
- **Search Engine**: **Elasticsearch 8** (Diganti dari bawaan OpenSearch untuk memenuhi *system requirements* Magento)
- **Tema & Tampilan**: Tema Default Luma + Modul Swissup Breeze (terinstal)
- **Kustomisasi Lainnya**: 
  - Penonaktifan *Two-Factor Authentication* (2FA) untuk *developer mode*.
  - Mengubah konfigurasi mata uang *base* dan *default* ke **Rupiah (IDR)**.
  - Skala harga *Sample Data* disesuaikan dengan nilai *rate* Rupiah (dikali 15.000).
  - Teks *banner* halaman utama (CMS Blocks) dan Halaman *Customer Service* (CMS Pages) diterjemahkan dan diubah nominal dolarnya menjadi Rupiah.

## Struktur Direktori

Folder sudah dirapikan dengan struktur bawaan docker-magento:
- `bin/`: Kumpulan skrip otomatis (seperti `bin/setup-install`, `bin/magento`).
- `compose.yaml`: Pengaturan konfigurasi container Docker secara keseluruhan.
- `env/`: Konfigurasi *environment*, termasuk konfigurasi kredensial admin dan database (`magento.env`).
- `magento_full_schema.sql`: Berisi *dump database* untuk dipulihkan jika Anda atau tim Anda men-*clone* *setup* ulang tanpa harus melakukan instalasi dan *convert* harga dari awal.

*(Catatan: File `update_cms_page.sql` dan `update_cms.sql` telah dihapus secara permanen untuk menjaga kerapian folder kerja)*.

## Langkah Menjalankan Lingkungan (Local)

1. **Konfigurasi Host**  
   Pastikan Anda telah menambahkan konfigurasi *host local* di file `C:\Windows\System32\drivers\etc\hosts` (Jalankan Notepad sebagai Administrator):
   ```text
   127.0.0.1 fashion.test
   ```

2. **Menyalakan Docker Container**  
   Buka terminal di dalam folder proyek ini (seperti Ubuntu WSL) lalu jalankan:
   ```bash
   docker compose up -d
   ```

3. **Restore Database & Sinkronisasi**  
   Untuk mengembalikan instalasi utuh beserta seluruh konversi harga dan data sampel dari repositori ini, jalankan perintah berikut secara berurutan:
   ```bash
   # 1. Masukkan file SQL ke dalam MariaDB
   docker compose exec -T db mariadb -u root -pmagento magento < magento_full_schema.sql
   
   # 2. Bangun ulang indeks Elasticsearch untuk katalog pencarian
   docker compose exec -T -u app phpfpm bin/magento indexer:reindex
   
   # 3. Bersihkan Cache sistem
   docker compose exec -T -u app phpfpm bin/magento cache:clean
   ```

4. **Kredensial Akses Admin**  
   Untuk masuk ke halaman Admin (https://fashion.test/backend):
   - **Username**: `admin`
   - **Password**: `Password123`

## Menjalankan Perintah Magento CLI

Segala interaksi dengan Magento CLI tidak perlu repot mengetik perintah panjang, Anda cukup memanfaatkan skrip eksekusi yang sudah disiapkan di folder `bin`. 

**Contoh:**
```bash
# Membersihkan Cache
bin/magento cache:clean

# Re-index Data
bin/magento indexer:reindex

# Melihat Daftar Modul
bin/magento module:status
```
