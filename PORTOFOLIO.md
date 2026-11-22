# Portofolio Praktikum Sistem Operasi

## Identitas

- Nama: Lucky Ardillah
- NIM: 2510512029
- Kelompok: 6 (Kelas A)
- Judul proyek: Rancangan dan Implementasi Sistem Otomasi Backup Data Linux Berbasis Checksum dan Pembatasan Akses Docker
- Pilihan proyek: 5A Otomasi Backup dan Pemulihan Data
- Peran: Anggota 4, Pemulihan Data (Restore)

## Asal Proyek

Proyek ini dikerjakan secara berkelompok. Repository ini adalah *fork* dari repository utama kelompok:
https://github.com

| Nama | NIM | Komponen |
| :---- | :---- | :---- |
| Dimah Alika Cahyani | 2510512014 | Validasi sumber dan parameter |
| Audira Syifa Amalia Rasyid | 2510512011 | Pembuatan arsip dan kompresi data |
| Lucky Ardillah | 2510512029 | Pemulihan data (restore) |
| Dinda Azzahra | 2510512035 | Locking, logging, dan aktivitas Docker |
| Alya Dyah Sari | 2510512036 | Verifikasi integritas data dan checksum |

Proyek ini bukan karya pribadi sepenuhnya. Bagian yang saya kerjakan dijelaskan di bawah.

## Kontribusi Pribadi

**Skrip**
- `scripts/restore.sh`: memulihkan arsip cadangan `.tar.gz` ke direktori tujuan melalui validasi parameter, verifikasi checksum SHA-256 (`scripts/checksum.sh`), proteksi keamanan jalur (*path traversal* dan benturan direktori sumber), ekstraksi aman melalui direktori sementara (`mktemp`), serta pencatatan log ke `evidence/restore.log` dengan exit status `0`, `1`, `2`, `3`, `4`, dan `5`.

**Konfigurasi dan struktur**
- Menyelaraskan pemanggilan jalur relatif di dalam `scripts/restore.sh` agar dapat dieksekusi langsung dari direktori utama proyek.
- Menyiapkan lingkungan pengujian lokal (`dataBackup/` dan `dataUji/`) untuk simulasi pemulihan data dan pengujian arsip korup.

**Pengujian**
- Skenario Uji 4 (`KU-4.1` sampai `KU-4.4`) meliputi skenario positif dan negatif beserta bukti log dan tangkapan layar terminal.

**Dokumentasi (laporan)**
- Bagian 1.3, 3.4, 4.4, 5.4, Bab VI (Evaluasi dan Kesimpulan), serta pembaruan tabel bagian Anggota 4 di `README.md`.

## Bukti Kontribusi

| Pekerjaan | Tautan |
| :---- | :---- |
| `scripts/restore.sh` | https://github.com/commits/main |
| Log pengujian `evidence/restore.log` | https://github.com/commit/e2f9d35 |
| Pembaruan `README.md` kelompok | https://github.com/commits/main |
| Commit akhir repository pribadi | [ISI: salin URL halaman ini setelah commit PORTOFOLIO.md] |

Cara mengambil link commit: buka tab *Commits* di GitHub, klik commit yang dimaksud, lalu salin URL halaman.

## Skenario Individu: Pemulihan Data (Restore)

**Tujuan.** Membuktikan bahwa `restore.sh` mampu memulihkan berkas dari arsip valid secara utuh dan menolak arsip korup maupun jalur tujuan yang berbahaya sebelum proses ekstraksi berjalan.

**Kondisi awal.** Dijalankan dari direktori utama proyek. `dataBackup/` berisi arsip uji `tes_restore.tar.gz` beserta file `.sha256` yang valid, serta salinan `korup.tar.gz` yang telah dimodifikasi isinya. Direktori `dataUji/` dalam keadaan kosong dan dapat ditulis.

| ID | Perintah | Diharapkan | Aktual | Status |
| :---- | :---- | :---- | :---- | :---- |
| KU-4.1 | `./scripts/restore.sh dataBackup/tes_restore.tar.gz dataUji` | exit 0 | exit 0 | Lulus |
| KU-4.2 | `./scripts/restore.sh dataBackup/korup.tar.gz dataUji` | exit 4 | exit 4 | Lulus |
| KU-4.3 | `./scripts/restore.sh dataBackup/tes_restore.tar.gz dataSumber` | exit 3 | exit 3 | Lulus |
| KU-4.4 | `./scripts/restore.sh dataBackup/tes_restore.tar.gz dataUji` *(saat berisi berkas)* | exit 3 | exit 3 | Lulus |

**Verifikasi.** Exit status dibaca dengan `echo $?` tepat setelah skrip dijalankan. Isi berkas hasil pemulihan diperiksa dengan `ls -la dataUji/dataSumber/` dan `cat dataUji/dataSumber/file1.txt`, sedangkan riwayat eksekusi diperiksa dengan `cat evidence/restore.log`.

**Pemulihan.** Menghapus berkas sementara di `dataBackup/*` dan `dataUji/*` setelah pengujian selesai agar repository lokal tetap bersih.

## Analisis Konsep Sistem Operasi

- **Integritas Data (Hashing SHA-256).** Sebelum `tar` mengekstrak berkas ke sistem berkas, skrip memanggil `checksum.sh verify` untuk membandingkan nilai *hash* arsip saat ini dengan nilai *hash* aslinya. Perubahan sekecil apa pun (1 bit/karakter) akan mengubah hasil *hash* sehingga skrip membatalkan proses (`exit 4`) demi mencegah pemulihan data yang rusak.
- **Keamanan Sistem Berkas & Proteksi Jalur.** Skrip memindai daftar isi arsip (`tar -tzf`) menggunakan `awk` untuk mencegah serangan *Zip Slip / Path Traversal* (jalur yang diawali `/` atau mengandung `..`). Selain itu, fungsi `realpath -m` memetakan jalur absolut sumber dan tujuan agar ekstraksi tidak menimpa `dataSumber/` asli maupun direktori tujuan yang masih berisi berkas (`exit 3`).
- **Isolasi Proses & Atomisitas (*Staging*).** Ekstraksi awal tidak langsung dilakukan ke `dataUji/`, melainkan ke direktori sementara di sistem berkas melalui `mktemp -d`. Mekanisme `trap 'rm -rf "$TMP_DIR"' EXIT` menjamin direktori sementara otomatis dibersihkan oleh *shell* baik saat skrip selesai normal maupun terhenti karena *error*.
- **Proses dan Exit Status.** Skrip memisahkan kode keluar (*exit code*) ke proses induk (*shell*): `0` untuk sukses, `1` parameter kosong, `2` berkas arsip/skrip tidak ditemukan, `3` masalah izin/direktori tujuan, `4` checksum gagal, dan `5` kesalahan ekstraksi arsip. Pemisahan ini memudahkan otomatisasi maupun audit kesalahan.

Keterbatasan yang saya sadari: skrip saat ini baru mendukung pemulihan penuh seluruh isi arsip ke direktori tujuan yang benar-benar kosong, serta belum memiliki fitur pemulihan selektif untuk satu berkas spesifik saja. Ke depannya, skrip dapat ditingkatkan dengan menambahkan opsi parameter nama berkas tertentu (`--file`) serta mode *overwrite* interaktif dengan pencadangan otomatis sebelum menimpa berkas lama.

## Kendala dan Penyelesaian

| Kendala | Penyelesaian |
| :---- | :---- |
| Jalur relatif di dalam `scripts/restore.sh` (seperti `../evidence/restore.log` dan `./checksum.sh`) gagal dijalankan dari direktori utama proyek. | Menyelaraskan seluruh jalur pemanggilan menggunakan perintah `sed -i` agar konsisten dieksekusi dari direktori utama proyek. |
| Kesalahan sintaks tanda kutip ganda (`unexpected EOF`) saat menyunting skrip secara manual di editor `nano`. | Mengembalikan berkas ke versi bersih dari repository menggunakan `git checkout -- scripts/restore.sh` lalu menerapkan perubahan jalur secara otomatis. |
| Berkas arsip simulasi di `dataBackup/` dan hasil ekstraksi di `dataUji/` ikut terbaca pada perubahan lokal saat akan melakukan `git push`. | Membersihkan berkas simulasi menggunakan `rm -rf dataBackup/* dataUji/*` dan memastikan hanya `evidence/restore.log` yang di-stage dengan `git add`. |

## Refleksi

**Yang sudah saya kuasai.** Mekanisme pengarsipan dan ekstraksi (`tar -czf` dan `tar -xzf`), validasi integritas checksum SHA-256, pemetaan jalur absolut (`realpath`), isolasi direktori sementara (`mktemp` dan `trap`), klasifikasi *exit status* pada Bash, serta alur kolaborasi Git (*branch*, *commit*, *pull*, dan *push*).

**Yang masih perlu saya pelajari.** Teknik *atomic file replacement* tingkat lanjut pada sistem berkas Linux, pembuatan kerangka pengujian otomatis Bash (seperti BATS), serta penanganan konflik penggabungan (*merge conflict*) pada skala proyek kolaboratif yang lebih besar.

## Sumber dan Atribusi

Proyek dikerjakan secara berkelompok. Referensi: manual Linux (`man bash`, `man tar`, `man realpath`, `man mktemp`), modul praktikum Sistem Operasi UPN "Veteran" Jakarta, serta bantuan AI Gemini untuk peninjauan skrip, analisis pengujian, dan penyusunan draf dokumentasi.
