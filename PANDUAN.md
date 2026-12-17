# AR Ortografik: Panduan Guru

Aplikasi web AR untuk soalan Rajah 1 hingga Rajah 4 (unjuran sudut ketiga). Pelajar mengimbas kod QR pada lembaran kerja dan bungkah 3D muncul di atas kod QR itu. Aplikasi berjalan terus dalam pelayar telefon tanpa perlu dipasang.

## Kandungan folder

| Fail | Fungsi |
|---|---|
| `index.html` | Aplikasi utama: mod AR dan mod 3D |
| `marker.png` … `marker4.png` | Gambar kod QR Rajah 1 hingga 4 yang dijejak oleh kamera |
| `targets.mind` | Kedua-dua penanda yang telah disusun (mengikut turutan), supaya aplikasi dibuka dengan cepat |
| `compile.html` | Alat guru untuk menyusun penanda baharu dan menukar kod guru |

## Ciri-ciri

1. **Butang pandangan (3D, Hadapan, Atas, Sisi).** Dalam mod 3D, kamera beralih kepada pandangan ortografik sebenar. Dalam mod AR pula, objek dipusingkan atau dibaringkan supaya muka yang dipilih menghadap ke atas, ke arah telefon.
2. **Kotak kaca.** Animasi empat langkah: kotak muncul, garisan unjuran bergerak ke dinding, setiap pandangan terbentuk, kemudian kotak dibuka rata mengikut susunan sudut ketiga. Pelajar boleh menjeda animasi dan menyeret gelangsar untuk melihat setiap langkah.
3. **Ukuran.** Tekan butang ini untuk bertukar antara Tiada, mm dan Kotak (1 kotak = 10 mm). Ukuran yang selari dengan arah pandangan disembunyikan secara automatik.
4. **Latihan berperingkat.** Paparan ini meniru Rajah 1a dan dibuka mengikut urutan: Petunjuk 1 (garisan unjuran), kemudian Petunjuk 2 (garis luar), dan akhirnya Jawapan yang dikunci dengan kod guru.

**Kod guru lalai: `KEDAH2026`.** Sila tukar kod ini sebelum aplikasi digunakan oleh pelajar (lihat langkah 4 di bawah).

## Langkah pemasangan (percuma, kira-kira 15 minit)

### 1. Muat naik ke GitHub Pages
1. Daftar atau log masuk di github.com, kemudian cipta repositori baharu (contohnya `ar-ortografik`) dan tetapkannya sebagai **Public**.
2. Pilih **Add file → Upload files**, kemudian seret semua fail dari folder ini dan tekan **Commit**.
3. Pergi ke **Settings → Pages**. Di bawah *Branch*, pilih `main` dan `/ (root)`, kemudian tekan **Save**.
4. Selepas 1–2 minit, alamat aplikasi akan dipaparkan, contohnya `https://namaanda.github.io/ar-ortografik/`.

> Kamera hanya berfungsi melalui **https**, dan GitHub Pages sudah menyediakannya. Fail `index.html` tidak boleh dibuka terus dari komputer (`file://`) untuk menggunakan AR.

### 2. Jana kod QR baharu
Kod QR pada lembaran kerja sekarang menghala ke p3d.in, jadi anda perlu satu kod QR baharu bagi setiap soalan:
1. Jana kod QR untuk alamat aplikasi menggunakan mana-mana penjana QR:
   - Rajah 1: `https://namaanda.github.io/ar-ortografik/?s=1`
   - Rajah 2: `https://namaanda.github.io/ar-ortografik/?s=2`
   - Rajah 3: `https://namaanda.github.io/ar-ortografik/?s=3`
   - Rajah 4: `https://namaanda.github.io/ar-ortografik/?s=4`
2. Gantikan kod QR lama pada lembaran kerja dengan kod QR baharu ini. **Cetak sekurang-kurangnya 4 cm × 4 cm** supaya penjejakan lebih stabil.

### 3. Kemas kini penanda
Kamera mengecam kod QR yang dicetak, jadi `marker.png` mesti sama dengan kod QR baharu:
1. Simpan gambar kod QR baharu sebagai `marker.png` (Rajah 1), `marker2.png` (Rajah 2), `marker3.png` (Rajah 3) dan `marker4.png` (Rajah 4).
2. Buka `https://namaanda.github.io/ar-ortografik/compile.html`, pilih **semua gambar mengikut turutan** (Rajah 1, 2, 3, 4), tekan **Susun**, kemudian muat turun `targets.mind`.
3. Muat naik gambar penanda dan `targets.mind` yang baharu ke repositori, dan gantikan fail lama.

> Jika `targets.mind` tiada, aplikasi akan menyusun penanda terus dari `marker.png` pada telefon pelajar. Cara ini juga berfungsi, tetapi pelajar perlu menunggu kira-kira 10–30 saat.

### 4. Tukar kod guru
1. Buka `compile.html`, kemudian taip kod baharu di bahagian **Tukar kod guru**.
2. Salin nilai yang terhasil, kemudian dalam `index.html` gantikan nilai `KOD_GURU_SHA256`.
3. (Pilihan) Tetapkan `BUKA_JAWAPAN_SELEPAS = '2027-01-15'` supaya jawapan dibuka secara automatik selepas tarikh itu.

> Kod guru menghalang pelajar daripada terus melihat jawapan, tetapi kod itu bukan sistem keselamatan sebenar. Pelajar yang mahir boleh membaca kod sumber halaman.

## Cara pelajar menggunakan aplikasi
1. Imbas kod QR dengan kamera telefon, kemudian buka pautan yang dipaparkan.
2. Tekan **Mula AR** dan benarkan akses kamera.
3. Halakan kamera ke kod QR sehingga bungkah muncul. Pastikan kawasan meja cukup terang.
4. Gunakan butang pandangan, Kotak kaca, Ukuran dan Latihan.

Jika telefon tidak menyokong AR, pelajar boleh menekan **Lihat 3D tanpa kamera**. Objek boleh dipusingkan dengan jari, dan semua ciri lain tetap berfungsi.

## Menambah soalan baharu
Dalam `index.html`, cari bahagian `const SOALAN = {` dan salin satu blok soalan (contohnya `'2': {...}`) menjadi `'3': {...}`. Objek boleh dibina dengan salah satu daripada dua cara:
- `kotak` (seperti Rajah 2): senarai blok segi empat `[x0, y0, z0, x1, y1, z1]` dalam mm. Paksi x ialah lebar, y ialah tinggi, dan z ialah dalam (0 di belakang). Blok boleh bertindih. Ukuran mesti dalam gandaan 10 mm.
- `profil` + `dalam` (seperti Rajah 1): bucu bentuk pandangan hadapan, ditolak ke belakang sedalam nilai `dalam`. Cara ini juga sesuai untuk permukaan condong.

Medan lain:
- `pandangan`: senarai garisan bagi setiap pandangan dalam format `[u1, v1, u2, v2, 'luar' | 'dalam' | 'sembunyi']`. Format koordinat: hadapan (x, y), atas (x, z), sisi (z, y).
- `dicari`: pandangan yang perlu dilukis pelajar, iaitu `'atas'`, `'sisi'`, `'hadapan'` atau `'semua'` (ketiga-tiga pandangan, seperti Rajah 4).
- `grid`: kedudukan pandangan pada grid lembaran kerja (dalam unit kotak).
- `ukuran` dan `petunjuk`: ikut contoh soalan sedia ada.
- `penanda`: nombor gambar QR dalam senarai `PENANDA` (bermula dari 0). Tambah gambar QR baharu ke senarai itu, kemudian susun semula `targets.mind` dengan semua gambar mengikut turutan.

Bentuk yang ada permukaan condong dalam beberapa arah (seperti Rajah 3) disimpan sebagai data `mesh` yang dijana oleh alat khas; minta saya menyediakannya. Bentuk yang ada lubang, bulatan atau lengkung memerlukan model GLB. Saya boleh tambah sokongan untuk model GLB jika diperlukan.

## Teknologi
MindAR 1.2.5 (penjejakan imej) dan Three.js 0.160, dimuatkan dari cdn.jsdelivr.net. Telefon pelajar memerlukan sambungan internet semasa membuka aplikasi.
