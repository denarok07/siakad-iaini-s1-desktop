# SIAKAD IAINI S1 — Aplikasi Desktop Windows (`.exe`)

Paket pembungkus **Windows Desktop Native (Electron + NSIS + Portable)** untuk **Portal SIAKAD IAINI Program Sarjana (S1: HKI, PBA, IAT, IHA, MPI & Kampus Ma'had) — Institut Agama Islam Nurul Iman**.

## Dua File `.exe` yang Dihasilkan Otomatis oleh GitHub Actions
1. **`SIAKAD-IAINI-S1-Setup-1.0.0.exe` (Installer Resmi):** Memasang shortcut **SIAKAD IAINI S1** berikon resmi di Desktop & Start Menu Windows 10/11 (tanpa wajib hak Administrator penuh sehingga praktis untuk PC TU/Anjungan/Lab).
2. **`SIAKAD-IAINI-S1-Portable-1.0.0.exe` (Versi Portabel):** Langsung klik-jalan dari flashdisk atau folder jaringan kampus tanpa instalasi.

## Dirancang Berdampingan dengan Desktop S2 MHKI & Ramah Anjungan TU
- **ID & Partisi Terpisah (`ac.id.iaini.siakad.desktop` / `persist:siakad-iaini-s1`):** Dapat diinstal dan dibuka **bersamaan** dengan aplikasi Desktop **SIAKAD S2 MHKI** di satu layar PC TU tanpa tumpang tindih sesi, dan bebas dari bentrok multi-akun Google di Chrome/Edge.
- **Dukungan Penuh Copas Spreadsheet (`H/A/I/S` & Nilai):** Izin clipboard diaktifkan otomatis untuk copy-paste matriks Kehadiran Pagi/Siang dan Nilai antara Excel/Google Sheets dan Portal TU/Dosen.
- **Mode Kios Anjungan TU (`F11` + Auto-Reset Idle 3 Menit):** Tersedia opsi centang **Auto-Reset Sesi Anjungan (3 Menit Tanpa Aktivitas)** di menu atas *Tampilan & Anjungan* agar komputer pelayanan di depan ruang TU otomatis keluar ke halaman lobi apabila mahasiswa lupa menekan tombol Keluar.
- **Simpan & Cetak PDF 1 Lembar Instan:** Unduhan KHS, Transkrip, KRS Paket, Jadwal Per Kelas/Dosen, dan Arsip Surat langsung memunculkan dialog simpan Windows + tombol buka PDF 1 klik.

## Cara Build Otomatis
1. URL `/exec` Portal SIAKAD IAINI S1 sudah dikonfigurasi di `config.json`. Jika deployment berubah, perbarui nilai `gasExecUrl` dengan URL `/exec` yang baru.
2. Push ke repository GitHub (`main`) — workflow `Build Windows Desktop EXE SIAKAD IAINI S1` merakit kedua file `.exe` di tab **Actions → Artifacts**.
