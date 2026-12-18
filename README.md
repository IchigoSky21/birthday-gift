<h1 align="center">Birthday Card Generator</h1>

<p align="center">
  <b>Kartu ulang tahun interaktif yang bisa dibuat siapa saja.</b><br>
  Isi nama dan usia, buka pintu dengan kunci, tarik surat dari amplopnya, lalu simpan hasilnya sebagai foto kartu pos untuk kenang-kenangan.
</p>

<p align="center">
  <a href="https://ichigosky21.github.io/birthday-gift/"><img alt="Coba sekarang" src="https://img.shields.io/badge/Coba%20sekarang-ichigosky21.github.io%2Fbirthday--gift-f4a62a?style=for-the-badge&labelColor=2b2130"></a>
</p>

<p align="center">
  <img alt="Tanpa build step" src="https://img.shields.io/badge/build%20step-tidak%20ada-7a6656?style=flat-square">
  <img alt="Vanilla JS" src="https://img.shields.io/badge/vanilla-JS-c9952b?style=flat-square">
  <img alt="File tunggal" src="https://img.shields.io/badge/aplikasi-1%20file%20HTML-b5532c?style=flat-square">
  <a href="LICENSE"><img alt="Lisensi kode: MIT" src="https://img.shields.io/badge/kode-MIT-4e7d3a?style=flat-square"></a>
  <img alt="Musik: Pixabay Content License" src="https://img.shields.io/badge/musik-Pixabay%20License-5b8def?style=flat-square">
</p>

<p align="center">
  <img src="docs/preview.png" alt="Empat tahap Birthday Card Generator di layar HP: form nama dan usia, pintu dengan kunci, medali usia dengan amplop, dan surat ucapan dengan pemutar musik" width="860">
</p>

---

## Apa ini?

Kartu ulang tahun biasanya berhenti di satu gambar yang dikirim lewat chat. Proyek ini mencoba membuatnya terasa seperti **memberi kado**: penerima harus membuka pintu, mengambil medali usianya, lalu membuka sendiri amplop berisi ucapan.

Siapa pun bisa memakainya. Cukup masukkan nama dan usia penerima, lalu bagikan hasilnya. Setiap kartu dibuat dengan **tema warna, lagu, dan teks ucapan yang dipilih acak**, sehingga dua kartu hampir tidak pernah sama. Di akhir, penerima bisa menyimpan **foto kartu pos** yang siap disimpan atau dibagikan.

Seluruh aplikasi adalah **satu file `index.html`** tanpa framework dan tanpa build step.

## Cara memakai

1. Buka [Birthday Card Generator](https://ichigosky21.github.io/birthday-gift/), isi **Name** (maksimal 30 karakter) dan **Age** (minimal 1), lalu tekan **Create Birthday Card**.
2. Tekan **kunci** untuk membuka pintu. Musik mulai diputar setelah langkah ini, karena browser hanya mengizinkan suara setelah ada interaksi.
3. Medali usia muncul bersama deretan bendera abu-abu. Jumlah bendera mengikuti usia, maksimal 50.
4. Ketuk **amplop**. Bendera menyala berwarna, surat keluar dari amplop, membesar menjadi kartu, lalu teks ucapan tampil.
5. Tekan **Save as photo** untuk mengunduh foto kartu pos berformat PNG.

## Tahapan pengalaman

| Tahap | Yang terjadi |
|---|---|
| **Form** | Nama dan usia penerima. Input divalidasi, lalu tema, lagu, dan ucapan dipilih acak saat kartu dibuat. |
| **Pintu dan kunci** | Pintu dengan kunci yang bisa ditekan. Membuka pintu juga memulai musik. |
| **Medali dan bendera** | Usia tampil sebagai medali dengan pita, di atas deretan bendera yang masih abu-abu. |
| **Amplop** | Satu rangkaian animasi: bendera menyala, flap terbuka, surat naik, membesar menjadi kartu, amplop memudar, disertai confetti. |
| **Ucapan** | Satu dari tiga gaya ucapan, ditulis ulang dengan nama dan usia penerima. |
| **Musik dan simpan** | Pemutar mini dengan jeda dan seek, plus tombol simpan foto. |

## Fitur

- **Lima tema pastel** yang dipilih acak, dengan warna teks aksen yang otomatis disesuaikan agar tetap terbaca (rasio kontras minimal 4,5:1).
- **Tiga variasi ucapan**: hangat dan penuh doa, ceria dan playful, serta tulus dan reflektif. Variasi yang tampil di layar sama dengan yang ikut tersimpan di foto.
- **Lima lagu bebas royalti**, dipilih acak, dengan pemutar mini (play, pause, progress, dan seek).
- **Foto kartu pos** untuk disimpan, berukuran 2160 x 2700 px (rasio 4:5), lengkap dengan prangko usia, bingkai surat pos udara, tanggal, dan tulisan tangan.
- **Efek suara UI** dari Web Audio API, tanpa file audio tambahan.
- **Responsif**: diuji dari lebar 360 px (HP) sampai 1440 px (desktop) tanpa overflow.
- **Ringan di perangkat lemah**: animasi berulang hanya memakai `transform` dan `opacity`. Pada Chromium dengan CPU diperlambat 4x, frame time tetap sekitar 16,6 ms saat idle dan saat disorot kursor.
- **Ramah aksesibilitas**: amplop bisa dibuka dengan keyboard (`Enter` atau `Space`), kontrol punya label ARIA, fokus keyboard terlihat, dan animasi dikurangi untuk `prefers-reduced-motion`.

## Foto kartu pos

<p align="center">
  <img src="docs/postcard.png" alt="Contoh foto kartu pos hasil unduhan: bingkai garis diagonal, prangko berisi angka 21, ucapan tulisan tangan, dan bendera bunting di bagian atas" width="420">
</p>

Foto dibuat dari elemen tersembunyi berukuran tetap **1080 x 1350 px** yang dirender dengan skala 2x, sehingga hasilnya sama persis di HP maupun desktop. Isinya:

- label **POSTCARD**, judul usia (misalnya "Happy 21st Birthday"), dan prangko berisi angka usia;
- baris **To:** berisi nama penerima, lengkap dengan tanggal saat kartu dibuat;
- teks ucapan lengkap dalam tulisan tangan (font Caveat) yang otomatis mengecil bila terlalu panjang;
- bingkai garis diagonal dan bendera bunting yang warnanya mengikuti tema.

Nama file unduhan berformat `birthday-postcard-<nama>.png`.

## Tema

| Tema | Gaya |
|---|---|
| **Honey Mint** | Latar krem, aksen madu hangat, pintu hijau mint lembut |
| **Lavender Bloom** | Latar lavender lembut dengan aksen ungu dan pink |
| **Blush Petal** | Latar pink lembut dengan aksen rose dan peach |
| **Sage Garden** | Latar hijau sage lembut dengan aksen lime dan cyan |
| **Peach Sunset** | Latar peach lembut dengan aksen oranye dan rose |

## Kredit musik

Semua lagu berasal dari Pixabay dan dipakai di bawah [Pixabay Content License](https://pixabay.com/service/license-summary/), **bukan** lisensi MIT repo ini. Atribusi tidak diwajibkan oleh lisensi tersebut, tetapi dicantumkan di sini sebagai bentuk penghargaan kepada para musisi. Daftar putar ada di array `PLAYLIST` pada `index.html`.

| File | Judul | Musisi | Sumber | Sertifikat lisensi |
|---|---|---|---|---|
| `birthday-1.mp3` | Happy Birthday | [Sub Clair](https://pixabay.com/users/sub_clair-55456531/) | [Pixabay #592177](https://pixabay.com/music/instrumental-happy-birthday-592177/) | [berkas](licenses/birthday-1-592177.txt) |
| `birthday-2.mp3` | Happy Birthday | [Sub Clair](https://pixabay.com/users/sub_clair-55456531/) | [Pixabay #586350](https://pixabay.com/music/happy-childrens-tunes-happy-birthday-586350/) | [berkas](licenses/birthday-2-586350.txt) |
| `birthday-3.mp3` | Birthday | [Sub Clair](https://pixabay.com/users/sub_clair-55456531/) | [Pixabay #584568](https://pixabay.com/music/instrumental-birthday-584568/) | [berkas](licenses/birthday-3-584568.txt) |
| `birthday-4.mp3` | Birthday | [Atlas Audio](https://pixabay.com/users/atlasaudio-54514918/) | [Pixabay #606219](https://pixabay.com/music/orchestral-birthday-606219/) | [berkas](licenses/birthday-4-606219.txt) |
| `birthday-5.mp3` | Happy Birthday | [Andriih](https://pixabay.com/users/andriih-56549121/) | [Pixabay #575820](https://pixabay.com/music/traditional-jazz-happy-birthday-575820/) | [berkas](licenses/birthday-5-575820.txt) |

Folder [`licenses/`](licenses/) berisi sertifikat lisensi (License Certificate) yang diterbitkan Pixabay saat setiap lagu diunduh, sebagai bukti sumber dan tanggal unduhan (18 Desember 2026).

Satu lagu dipilih acak setiap kartu dibuat dan diputar dari detik 0 setelah pintu dibuka.

## Cara kerja singkat

<details>
<summary><b>Tema dan kontras warna</b></summary>

Semua warna berasal dari custom property CSS yang diisi dari array `THEMES`. Untuk teks kecil, aksen tema dicampur ke warna teks gelap sampai rasio kontras terhadap latar mencapai 4,5:1 (`--accent2-text`). Judul besar memakai varian yang lebih terang dengan target 3:1 (`--accent2-large`), sehingga tidak terlihat kecokelatan.
</details>

<details>
<summary><b>Animasi amplop</b></summary>

Kartu ucapan dan amplop berada di satu wadah (`.env-stage`). Saat amplop diketuk, kartu asli diskalakan dan dipotong tepat sebesar area surat di dalam amplop, lalu transisi CSS menaikkannya dan membesarkannya ke ukuran penuh. Karena itu tidak ada pergantian dari "surat tiruan" ke kartu: yang keluar dari amplop memang kartu yang sama. Setelah selesai, wadah menyerahkan layout ke aliran halaman normal.
</details>

<details>
<summary><b>Ekspor foto</b></summary>

Tombol simpan memakai [html2canvas](https://html2canvas.hertzen.com/) 1.4.1 untuk merender elemen `#exportCard` yang diletakkan di luar layar (bukan `display: none`, agar tetap bisa dirender). Beberapa fitur CSS tidak didukung html2canvas, jadi **tidak dipakai di dalam kartu ekspor**: `color-mix()`, `clip-path`, dan `box-shadow: inset`. Gerigi prangko dibuat dari elemen lingkaran, dan pola bingkai dibuat dari canvas kecil yang diubah menjadi data URL.
</details>

<details>
<summary><b>Performa animasi</b></summary>

Animasi yang berjalan terus-menerus dibatasi pada properti yang bisa ditangani compositor (`transform` dan `opacity`). Properti yang memicu paint ulang, seperti `border-radius`, `box-shadow`, `filter: blur`, dan `backdrop-filter`, tidak dianimasikan. Latar blob memakai `radial-gradient`, bukan blur.
</details>

## Struktur proyek

```
birthday-gift/
├── index.html        # seluruh aplikasi: HTML, CSS, dan JavaScript
├── birthday-1.mp3    # lagu (Sub Clair)
├── birthday-2.mp3    # lagu (Sub Clair)
├── birthday-3.mp3    # lagu (Sub Clair)
├── birthday-4.mp3    # lagu (Atlas Audio)
├── birthday-5.mp3    # lagu (Andriih)
├── docs/             # gambar untuk README
├── licenses/         # sertifikat lisensi Pixabay untuk tiap lagu
├── LICENSE
└── README.md
```

## Pengembangan

Tidak ada dependensi yang harus dipasang dan tidak ada build step. Cukup browser modern.

```bash
git clone https://github.com/IchigoSky21/birthday-gift.git
cd birthday-gift
python3 -m http.server 8000   # buka http://localhost:8000
```

Disarankan memakai server lokal agar perilakunya sama seperti di GitHub Pages.

Untuk memublikasikan sendiri lewat GitHub Pages: **Settings > Pages**, pilih branch `main` dan folder `/ (root)`.

### Bagian yang paling sering diubah

Semuanya ada di bagian `<script>` pada `index.html`.

| Ingin mengubah | Cari |
|---|---|
| Daftar lagu | `PLAYLIST`. Taruh file audio di samping `index.html`, lalu tambahkan satu baris `{ file, title, artist, startAt }`. |
| Teks ucapan | `MESSAGES`. Tiap variasi punya `greeting`, `body1`, `body2`, `closing`, dan `signoff`. Pakai `{name}` dan `{age}` sebagai placeholder. |
| Warna tema | `THEMES`. Tiap tema punya `accent`, `accent2`, `bg`, `bgDeep`, `metal`, dan warna pintu. |
| Volume musik | `bgMusic.volume` di fungsi `tryPlayMusic`. |

> [!NOTE]
> Penutup (`signoff`) ditujukan kepada penerima, sehingga `{name}` di sana adalah nama penerima, bukan nama pengirim. Tulis misalnya "Happy birthday, {name}!", bukan "With love, {name}".

> [!TIP]
> Menambah lagu? Pilih musik yang lisensinya mengizinkan penggunaan publik. Repo ini publik, jadi file audionya ikut terunduh oleh siapa pun yang meng-clone-nya.

## Kontribusi

Menemukan bug, punya ide tema baru, atau ingin menambah variasi ucapan? [Buka issue](https://github.com/IchigoSky21/birthday-gift/issues/new). Pull request juga diterima.

## Catatan

- Foto kartu pos memuat html2canvas dari CDN jsDelivr, jadi tombol **Save as photo** membutuhkan koneksi internet, kecuali library sudah ada di cache browser.
- Font (Fredoka, Karla, dan Caveat) dimuat dari Google Fonts. Tanpa koneksi, tampilan memakai font cadangan sistem.
- Musik otomatis mengikuti kebijakan autoplay browser. Karena diputar setelah penerima menekan kunci, biasanya tidak diblokir.
- Teks ucapan dan label di aplikasi berbahasa Inggris. Tanggal pada foto mengikuti jam perangkat yang membuat kartu.
- Teks ucapan variasi pertama menyertakan salam dalam bahasa Korea. Tampilannya bergantung pada font CJK di perangkat.
- Pengujian visual dan performa dilakukan di Chromium. Perangkat nyata, terutama HP lama, bisa berbeda.

## Lisensi

- **Kode**: [MIT](LICENSE) © 2026 IchigoSky21.
- **Musik**: dari Pixabay, tunduk pada [Pixabay Content License](https://pixabay.com/service/license-summary/), bukan lisensi repo ini. Rincian musisi dan sertifikat ada di bagian [Kredit musik](#kredit-musik). Lisensi tersebut membatasi penjualan dan distribusi ulang file audio secara mandiri, jadi periksa ketentuan terbaru sebelum memakai ulang file MP3 di luar proyek ini.
- **Font**: Fredoka, Karla, dan Caveat dimuat dari Google Fonts di bawah SIL Open Font License 1.1.
- **html2canvas**: [MIT](https://github.com/niklasvh/html2canvas/blob/master/LICENSE), dimuat dari CDN.
