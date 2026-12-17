# PelabuhanRasa: Catatan Resep Masakan
by afh_dayitakama © 2026

Aplikasi web (PWA) untuk mencatat resep: kategori, foto, gambar kartun otomatis, pencarian,
backup & pulihkan lewat Google Drive. Bisa dibuka di HP (dipasang di Layar Utama) dan di laptop lewat browser.

## Isi folder
| File | Fungsi |
|---|---|
| index.html | Seluruh aplikasi |
| config.js | Tempat Client ID Google (satu-satunya yang diisi sendiri) |
| manifest.webmanifest | Info aplikasi untuk Layar Utama |
| sw.js | Agar tetap bisa dibuka tanpa internet |
| icon-180/192/512.png | Ikon |

## Langkah pemasangan

### A. Taruh di GitHub Pages
1. Buka github.com, login, klik **New repository**. Nama: `pelabuhanrasa`, pilih **Public**, klik Create.
2. Klik **uploading an existing file**, tarik semua file di folder ini, klik **Commit changes**.
3. Buka **Settings → Pages**. Di "Branch" pilih `main` dan folder `/ (root)`, klik **Save**.
4. Tunggu 1-2 menit. Alamat aplikasi: `https://USERNAME.github.io/pelabuhanrasa/`

### B. Buat Client ID Google (untuk backup)
1. Buka console.cloud.google.com, buat **New Project** (nama bebas).
2. **APIs & Services → Library**, cari **Google Drive API**, klik **Enable**.
3. **APIs & Services → OAuth consent screen**: pilih External, isi nama aplikasi dan email, simpan. Di **Test users** tambahkan emailmu sendiri.
4. **Credentials → Create credentials → OAuth client ID**, jenis **Web application**.
   - Authorized JavaScript origins: `https://USERNAME.github.io`
   - Authorized redirect URIs: `https://USERNAME.github.io/pelabuhanrasa/` (garis miring di akhir wajib)
5. Salin **Client ID** (berakhiran `.apps.googleusercontent.com`).
6. Di GitHub, buka `config.js` → ikon pensil → tempel di antara tanda kutip → **Commit changes**.

### C. Pasang di HP dan laptop
- **iPhone**: buka alamat aplikasi di Safari → Bagikan → **Tambahkan ke Layar Utama**.
- **Android**: Chrome → menu ⋮ → **Instal aplikasi**.
- **Laptop**: buka alamat yang sama di Chrome/Edge/Safari. Di Chrome/Edge ada ikon Install di kolom alamat.

### D. Pakai
- **Tampilan**: di samping kolom cari ada tombol ▦ (ikon) dan ☰ (daftar baris: gambar kartun kecil, nama, dan kategori saja, tanpa bahan). Pilihan diingat di perangkat itu.
- **Resep baru**: isi nama, kategori, bahan, langkah (satu per baris). Foto opsional dan hanya tampil di halaman detail; di daftar resep selalu tampil gambar kartun otomatis (dipilih dari kata di nama/kategori).
- **Backup**: ⚙️ → Backup sekarang (pertama kali akan diminta login Google dan centang izin Drive). Setelah itu backup otomatis tiap ada perubahan.
- **Foto semua resep**: ⚙️ → Foto (ZIP), satu folder berisi semua foto dengan nama file = judul resep.
- **Unduh gambar**: buka sebuah resep → tombol 🖼 Unduh gambar (hasilnya PNG satu halaman resep).
- **Unduh resep**: ⚙️ → Unduh semua resep (Excel) atau (Word). Excel: satu baris per resep; Word: dikelompokkan per kategori.
- **Pulihkan** (HP/laptop baru): buka aplikasi → ⚙️ → Pulihkan dari Google Drive.
- Tanpa Google: ⚙️ → Ekspor / Impor file `.json`.
- **Unduh semua resep**: ⚙️ → Excel (.xlsx) atau Word (.docx), sudah termasuk foto yang diunggah; bisa dipakai tanpa internet.
- **Email akun Google** yang tersambung tampil di halaman utama dan di Pengaturan; tombol "Keluar dari akun Google" memutuskan sambungan.

## Catatan teknis
- Data lokal ada di IndexedDB per perangkat/browser; HP dan laptop tidak sinkron otomatis, tapi bisa saling pulihkan lewat backup.
- Foto dikecilkan maks. 1000 px (JPEG 75%). File backup: `pelabuhanrasa-backup.json`. Izin Google hanya `drive.file`.
- Setelah mengubah file, naikkan versi `CACHE` di `sw.js` (mis. `pelabuhanrasa-v15`).
- Jika nama repository bukan `pelabuhanrasa`, ganti redirect URI di Google Cloud sesuai alamat barunya.

## Riwayat versi
- 1.15.0: (1) Foto tidak lagi terkunci 4:3. Di layar "Atur foto" kotak potong bisa ditarik bebas dari sudut atau sisi, digeser, dan dipilih rasionya (Bebas, 4:3, 1:1, 16:9, 3:4), plus tombol Putar. Foto tampil utuh dengan ukuran aslinya di halaman detail dan di unduhan gambar. (2) Tombol baru di Pengaturan: "Foto (ZIP)" mengunduh semua foto resep dalam satu folder (foto-resep), nama file sesuai judul resep. Data tidak diubah.
- 1.14.0: unduhan Excel dan Word sekarang berupa file asli (.xlsx dan .docx) dan menyertakan foto yang diunggah (gambar kartun otomatis tidak ikut). Excel: kolom Foto di paling kiri; Word: foto di bawah judul tiap resep. Resep tanpa foto tetap seperti biasa. Data tidak diubah.
- 1.13.0: saat memilih foto muncul layar "Atur foto": foto bisa digeser, diperbesar (slider atau cubit dua jari), dan diputar, dengan bingkai 4:3 seperti tampilan di halaman resep. Foto yang sudah ada bisa diatur lagi lewat tombol "Potong / atur foto" di form. Data tidak diubah.
- 1.12.0: konfirmasi ganda sebelum menghapus: hapus resep dan pulihkan backup (yang menggantikan semua resep) harus dikonfirmasi dua kali; hapus foto dikonfirmasi satu kali. Tombol Batal otomatis terpilih. Data tidak diubah.
- 1.11.0: tombol ✕ di kolom pencarian untuk menghapus semua ketikan sekaligus. Data tidak diubah.
- 1.10.1: tulisan di bawah judul resep menjadi "by ifaafi_afifah"; tulisan "@dayitakama-chendayu" menjadi "@pelabuhan_rasa". Data tidak diubah.
- 1.10.0: Pengaturan dirapikan dan dikelompokkan (Cadangan Google Drive, Unduh semua resep, File cadangan, Keluar akun) dengan ikon garis; di halaman resep tombol Tutup jadi X di pojok gambar, Hapus jadi ikon tempat sampah, dan tombol Gambar/Ubah dibuat lebih kecil. Data tidak diubah.
- 1.9.0: tulisan di bawah judul resep menjadi "by.afh-nfs"; di bawah "Diperbarui (tanggal)" ditambah "@dayitakama-chendayu" (miring), juga di bagian bawah gambar unduhan.
- 1.8.0: Bahan dan Langkah bernomor otomatis (tidak perlu mengetik nomor). Baris yang diakhiri titik dua (:) jadi sub-judul (mis. "Bahan utama:", "Bahan tambahan:") dan nomor mulai dari 1 lagi di bawahnya. Berlaku di halaman detail, unduhan gambar, dan unduhan Word. Data lama tidak diubah.
- 1.7.0: tombol "Unduh gambar" di halaman detail resep: resep disimpan sebagai gambar PNG (judul, foto/gambar kartun, bahan, langkah, catatan). Di HP, gambar bisa langsung dibagikan/disimpan ke Foto. Tulisan "by.afh" di unduhan Word dibuat lebih jelas.
- 1.6.0: tulisan kecil "by.afh @dayitakama-chendayu" di bawah judul tiap resep (daftar, detail, dan unduhan Word).
- 1.5.2: resep bertanda "Dewasa + Anak" otomatis ikut tampil saat memilih Dewasa maupun Anak-Anak (termasuk kategorinya).
- 1.5.1: di halaman utama hanya tombol "Untuk" yang tampil dulu; deretan kategori muncul setelah salah satunya diklik (berisi kategori milik pilihan itu saja).
- 1.5.0: kolom baru "Untuk" (Dewasa / Anak-Anak / Dewasa + Anak) di form resep, dengan tombol saring di halaman utama; tampil di daftar, detail, dan unduhan Excel/Word. Kategori lama tetap bebas diisi.
- 1.4.0: tombol tampilan di samping kolom cari: Ikon (kartu bergambar kartun) atau Daftar (baris ke bawah dengan gambar kartun kecil, nama resep, dan kategori, tanpa bahan).
- 1.3.0: tambah 16 gambar kartun (bawang goreng, cemilan, piring makanan utama, tahu/tempe, bubur, burger, es krim, donat, pisang, jagung, roti, pangsit, kentang goreng, sambal, puding, kopi/teh). Total 28 jenis.
- 1.2.0: daftar resep memakai gambar kartun buatan sendiri (28 jenis, tanpa internet); foto tetap opsional dan tampil di halaman detail.
- 1.1.0: unduh semua resep ke Excel dan Word, tampilan email akun Google, tombol keluar akun.
- 1.0.0: versi pertama.
