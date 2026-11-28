# Portofolio Praktikum Sistem Operasi

## Identitas

- Nama: Lucky Ardillah
- NIM: 2510512029
- Kelompok: 6 (Kelas A)
- Judul proyek: Rancangan dan Implementasi Sistem Otomasi Backup Data Linux Berbasis Checksum dan Pembatasan Akses Docker
- Pilihan proyek: 5A Otomasi Backup dan Pemulihan Data
- Peran: Anggota 4, Pemulihan Data (Restore) dan Evaluasi Sistem

## Asal Proyek

Proyek ini dikerjakan secara berkelompok. Repository ini adalah *fork* dari repository utama kelompok:
https://github.com

| Nama | NIM | Komponen | Skrip Utama |
| :---- | :---- | :---- | :---- |
| Dimah Alika Cahyani | 2510512014 | Validasi sumber dan parameter | `scripts/validasi.sh` |
| Audira Syifa Amalia Rasyid | 2510512011 | Pembuatan arsip dan kompresi data | `scripts/backup.sh` |
| Alya Dyah Sari | 2510512036 | Verifikasi integritas data dan checksum | `scripts/checksum.sh` |
| Lucky Ardillah | 2510512029 | Pemulihan data (restore) & evaluasi | `scripts/restore.sh` |
| Dinda Azzahra | 2510512035 | Locking, logging, dan aktivitas Docker | `scripts/backup-lock.sh` |

Proyek ini bukan karya pribadi sepenuhnya. Rincian bagian yang saya kerjakan secara teknis maupun dokumentasi dijelaskan di bawah ini.

## Kontribusi Pribadi

**1. Pengembangan Skrip (`scripts/restore.sh`)**
Merancang dan mengimplementasikan skrip pemulihan data berarsitektur 8 tahap untuk mengembalikan berkas dari arsip `.tar.gz` ke direktori tujuan (`dataUji`):
- **Validasi Argumen & Prasyarat (Tahap 1–2):** Memastikan parameter berkas arsip terisi (`exit 1`) serta memastikan keberadaan berkas arsip dan skrip `scripts/checksum.sh` (`exit 2`).
- **Verifikasi Integritas Pra-Ekstraksi (Tahap 3):** Memanggil `bash scripts/checksum.sh verify "$ARSIP"` untuk mencocokkan *hash* SHA-256 sebelum menyentuh direktori tujuan (`exit 4` jika gagal).
- **Sanitasi Struktur & Jalur Arsip (Tahap 4):** Memeriksa keterbacaan arsip (`tar -tzf`) serta memindai daftar isi dengan `awk` untuk memblokir jalur absolut (`/`) dan serangan *path traversal* (`..`) dengan `exit 5`.
- **Proteksi Direktori Sumber & Tujuan (Tahap 5–6):** Menggunakan `realpath -m` untuk memastikan tujuan tidak menimpa atau mencakup `dataSumber/`, memeriksa izin tulis (`-w`), serta memindai kekosongan direktori tujuan via `find` (`exit 3` jika tidak kosong).
- **Ekstraksi Atomik & Pelaporan (Tahap 7–8):** Mengekstrak arsip ke direktori transit sementara (`mktemp -d`) yang dilindungi `trap 'rm -rf "$TMP_DIR"' EXIT`, menyalin utuh ke tujuan akhir via `cp -a`, dan mencatat jejak audit ke `evidence/restore.log` (`exit 0`).

**2. Konfigurasi, Pengujian, dan Kolaborasi Repository**
- Menyelaraskan pemanggilan jalur relatif di dalam `scripts/restore.sh` agar konsisten dieksekusi dari direktori utama proyek pada lingkungan Debian GNU/Linux 13 (trixie).
- Melaksanakan pengujian fungsional skenario positif dan negatif (`KU-4.1` s.d. `KU-4.4` serta uji tambahan arsip hilang) dan mendokumentasikan hasilnya pada `evidence/restore.log`.
- Melakukan sinkronisasi kolaborasi Git (unggah skrip Anggota 5 `scripts/backup-lock.sh`, `evidence/locking.log`, `evidence/backup.log`, `output/laporan.txt` dengan atribusi *co-authored*) serta menyelaraskan struktur dokumentasi `README.md` kelompok.

**3. Dokumentasi Laporan Akhir & Presentasi**
- Menyusun naskah teknis bagian Anggota 4 (Bab 1.3, Bab 3.4, Bab 4.4, Bab 5.4) serta menyusun keseluruhan **Bab VI (Evaluasi Ketercapaian Keberhasilan Proyek — Tabel 6.1, Keterbatasan Sistem, dan Kesimpulan)** dan materi demonstrasi pengujian.

## Bukti Kontribusi

| Pekerjaan | Tautan |
| :---- | :---- |
| Pembuatan & pembaruan `scripts/restore.sh` | https://github.com/commits/main |
| Log pengujian `evidence/restore.log` | https://github.com/commit/e2f9d35 |
| Sinkronisasi `README.md` & struktur repo kelompok | https://github.com/commits/main |
| Commit akhir repository pribadi | [ISI: tempel URL commit terakhir dari tab Commits repository pribadimu setelah menyimpan file ini] |

## Skenario Individu: Pemulihan Data (Restore)

**Tujuan.** Membuktikan bahwa `restore.sh` mampu memulihkan berkas dari arsip valid secara utuh dan menolak arsip korup maupun jalur tujuan yang berbahaya sebelum proses ekstraksi berjalan.

**Kondisi awal.** Dijalankan dari direktori utama proyek pada Debian GNU/Linux 13. Direktori `dataBackup/` berisi arsip uji `tes_restore.tar.gz` beserta file `.sha256` yang valid, serta salinan `korup.tar.gz` yang telah dimodifikasi isinya. Direktori `dataUji/` dalam keadaan kosong dan dapat ditulis.

| ID | Skenario & Perintah Eksekusi | Diharapkan | Aktual | Status |
| :---- | :---- | :---- | :---- | :---- |
| **KU-4.1** | **Uji Positif (Arsip Valid):**<br>`./scripts/restore.sh dataBackup/tes_restore.tar.gz dataUji` | Verifikasi SHA-256 lulus, berkas pulih utuh ke `dataUji`, `exit 0` | SHA-256 `OK`, berkas terekstrak identik, tercatat `[SUCCESS]`, `exit 0` | **Lulus** |
| **KU-4.2** | **Uji Negatif (Arsip Korup):**<br>`./scripts/restore.sh dataBackup/korup.tar.gz dataUji` | Verifikasi checksum gagal, ekstraksi dibatalkan, `exit 4` | Checksum `FAILED`, ekstraksi dibatalkan sebelum menyentuh tujuan, `exit 4` | **Lulus** |
| **KU-4.3** | **Uji Negatif (Menimpa Sumber):**<br>`./scripts/restore.sh dataBackup/tes_restore.tar.gz dataSumber` | Proteksi jalur menolak penimpaan direktori sumber, `exit 3` | Ditolak dengan pesan benturan direktori sumber, `exit 3` | **Lulus** |
| **KU-4.4** | **Uji Negatif (Tujuan Tidak Kosong):**<br>`./scripts/restore.sh dataBackup/tes_restore.tar.gz dataUji` *(berisi berkas)* | Penolakan karena direktori tujuan tidak kosong, `exit 3` | Ditolak sebelum ekstraksi berjalan, `exit 3` | **Lulus** |

**Bukti Log Aktual (`evidence/restore.log`):**
```text
[2026-11-22 14:52:27] [SUCCESS] Restore arsip 'dataBackup/tes_restore.tar.gz' berhasil ke '/home/lucky/kelompok6_5A_SistemOperasi/dataUji'.
[2026-11-22 16:48:04] [ERROR] Verifikasi checksum gagal. Restore dibatalkan.
[2026-11-23 00:38:53] [ERROR] Arsip 'dataBackup/tes_restore.tar.gz' tidak ditemukan.
[2026-11-23 00:43:38] [ERROR] Tujuan restore berada di dalam direktori sumber.
[2026-11-23 00:45:45] [ERROR] Direktori tujuan tidak kosong. Restore dibatalkan.
```
*(Catatan: Baris ke-3 merupakan uji validasi tambahan tahap ke-2 untuk memastikan skrip mengembalikan `exit code 2` saat berkas arsip target tidak ditemukan).*

**Verifikasi & Pemulihan Lingkungan.** Exit status dibaca langsung dengan `echo $?` setelah eksekusi skrip. Keutuhan isi berkas diperiksa melalui `ls -la dataUji/dataSumber/`, lalu direktori uji dibersihkan kembali (`rm -rf dataBackup/* dataUji/*`) setelah pengujian selesai.

## Analisis Konsep Sistem Operasi

- **Integritas Data (*Cryptographic Hashing* SHA-256).** Memanfaatkan sifat *avalanche effect* pada `sha256sum` sebelum proses ekstraksi dimulai (`exit 4`). Perubahan sekecil 1 byte pada arsip saat disimpan (*data at rest*) langsung terdeteksi sehingga mencegah pemulihan data yang rusak atau dimodifikasi.
- **Keamanan Sistem Berkas & Proteksi Jalur.** Mengombinasikan pemindaian pola isi arsip (`tar -tzf` + `awk`) untuk mencegah serangan *Zip Slip / Path Traversal* (`..`) dengan kanonisasi jalur absolut (`realpath -m`) guna mencegah benturan penimpaan direktori sumber maupun berkas lama (*accidental overwrite*, `exit 3`).
- **Atomisitas & Isolasi Proses (*Staging*).** Ekstraksi awal dilakukan ke direktori sementara yang unik (`mktemp -d`) dengan pembersihan otomatis melalui sinyal *shell* (`trap ... EXIT`). Mekanisme ini menjamin tidak ada berkas setengah jadi (*corrupted partial files*) yang tertinggal di direktori tujuan apabila proses terhenti di tengah jalan.
- **Komunikasi Antar-Proses & *Exit Status*.** Mengklasifikasikan kode keluar secara deterministik (`0` sukses, `1` argumen kurang, `2` berkas tidak ditemukan, `3` kesalahan direktori/izin, `4` checksum gagal, `5` arsip rusak/gagal ekstrak) sehingga status eksekusi dapat diaudit dan diintegrasikan dengan skrip lain.

**Keterbatasan yang Disadari.** Skrip `restore.sh` saat ini baru mendukung pemulihan penuh seluruh isi arsip ke direktori tujuan yang kosong total (`exit 3` jika berisi berkas) serta belum mendukung pemulihan selektif untuk satu berkas tertentu. Selain itu, berkas `.sha256` masih disimpan pada direktori yang sama dengan arsip (`dataBackup/`), sehingga pengguna berhak tulis secara teknis masih dapat menghitung ulang nilai *hash*-nya.

## Kendala dan Penyelesaian

| Kendala | Penyelesaian |
| :---- | :---- |
| Perbedaan jalur eksekusi relatif pada `scripts/restore.sh` (`../evidence/restore.log` vs `evidence/restore.log`) yang menyebabkan kegagalan pemanggilan `checksum.sh` dari direktori utama. | Menyelaraskan seluruh jalur pemanggilan relatif agar konsisten dijalankan dari direktori utama proyek serta memverifikasi izin eksekusi (`chmod +x scripts/*.sh`). |
| Kesalahan sintaks tanda kutip ganda (`unexpected EOF`) saat menyunting skrip secara manual di editor terminal. | Mengembalikan berkas ke versi bersih dari repository menggunakan `git checkout` sebelum menerapkan ulang perubahan terstruktur. |
| Kebersihan berkas *staging* Git dan penghapusan berkas dokumentasi duplikat (`KasusUji4.md`) setelah digabungkan ke `restore.log`. | Membersihkan direktori uji sementara (`rm -rf dataBackup/* dataUji/*`), menggabungkan penjelasan ke `evidence/restore.log`, serta menyinkronkan repositori lokal melalui `git pull origin main`. |

## Refleksi

**Yang sudah saya kuasai.** Pemahaman alur kerja sistem backup-restore secara utuh dari hulu ke hilir, mekanisme pengarsipan (`tar -czf` / `tar -xzf`), validasi integritas SHA-256 pra-ekstraksi, kanonisasi jalur absolut (`realpath -m`), isolasi direktori sementara (`mktemp` & `trap`), klasifikasi *exit status* Bash, serta kolaborasi Git (*fork*, *sync*, *commit*, dan *pull*).
