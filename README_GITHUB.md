# Dashboard Anggaran Distribusi UP3 Jayapura — paket perbaikan

## Unggah ulang
1. Cadangkan JSON pada Register Tagihan dan Monitoring Pekerjaan dari dashboard lama.
2. Ekstrak ZIP ini. Upload index.html langsung pada root repository GitHub, menggantikan index.html lama. Jangan menaruhnya di dalam folder ZIP bersarang.
3. Template dan data pendukung boleh ikut diunggah. Semua komponen yang diperlukan dashboard sudah tertanam dalam index.html sehingga tidak bergantung pada jalur JS, logo, atau folder modul lama.
4. Setelah GitHub Pages selesai menerbitkan perubahan, buka URL situs dan tekan Ctrl+Shift+R. Jika Anda memakai domain sendiri, gunakan domain yang sama agar penyimpanan browser tetap konsisten.
5. Pastikan dua menu modul tampil. Klik Upload data, pilih file sesuai modul, Periksa data dan Terapkan. Cek jumlah serta total sebelum menerapkan. Link spreadsheet diperbarui manual melalui Ambil data & pratinjau.

## Data dan penyimpanan
Data awal: 67 tagihan, 84 pekerjaan. Dua modul tidak dijumlahkan karena sumber mungkin berkaitan. Data awal/templat tertanam dapat dibaca pengunjung yang memiliki akses situs. Perubahan disimpan pada browser masing-masing, bukan server bersama. JSON bisa dipakai untuk memindahkan data antarperangkat. Penyimpanan versi satu file sebelumnya tetap digunakan bila tersedia pada origin/browser yang sama. Backup dari versi yang lebih lama dapat diimpor sesuai modul.

Data tersimpan yang tidak valid disalin sebagai pemulihan dan aplikasi menampilkan data awal. Salinan tersedia dari menu Template & Data Sumber. Jangan menghapus data browser sebelum mencadangkan. Bila browser menolak penyimpanan, perubahan bertahan selama sesi dan aplikasi memberi peringatan.

## Perbaikan
Menu utama menunggu modul siap sebelum menerima perintah. Pergantian menu dan indikator zoom disinkronkan. Escape mengakhiri paparan dan mengembalikan menu. Upload mendukung XLSX, CSV koma/titik koma/tab, JSON, UTF-8 dan Windows-1252. Seluruh data divalidasi sebelum disimpan. CSV dengan teks berpetik/newline dipertahankan. Template Register Tagihan memilih DATA_TAGIHAN sebagai tab awal. Kedua template dan data sumber tetap disertakan.

## Pembatasan yang masih berlaku
Update link membutuhkan internet, sumber tanpa login dan CORS yang diizinkan sumber. Jika browser menolak link, gunakan unduh CSV/XLSX lalu Upload data. Tidak ada koneksi OAuth Google atau sinkronisasi server saat halaman ditutup. Fullscreen mengikuti dukungan dan izin browser. File XLSX memerlukan Chrome/Edge terbaru. Pagu tidak tersedia pada sumber, sehingga persentase pembayaran bukan penyerapan terhadap pagu.

## Pemeriksaan
Uji startup/render, seluruh menu modul, zoom, template, unggah XLSX/CSV dan pratinjau/penerapan, ekspor CSV/JSON, edit, link manual, serta penolakan sumber invalid lulus. Pemeriksaan checksum memastikan template/data tertanam sama dengan salinan yang disertakan. Uji tersebut dijalankan pada lingkungan JavaScript dengan simulasi DOM. Pratinjau visual browser jarak jauh tidak tersedia karena koneksi server lokal ditolak. Tidak ada jaminan kompatibilitas semua browser atau layanan spreadsheet.

CHECKSUMS.sha256 memuat SHA-256 semua berkas isi paket selain checksum itu sendiri.
