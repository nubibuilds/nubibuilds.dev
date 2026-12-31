---
title: "NubiShell"
summary: "Empat tema gelap bernuansa terminal hijau untuk VS Code, lebih lembut untuk sesi panjang, dengan 9.420 pemeriksaan otomatis yang harus lolos sebelum dikemas."
year: "2026"
role: "Proyek pribadi: desain warna dan development"
timeline: "14 Nov 2026 → 29 Des 2026"
status: "Live (v0.4.0)"
stack: ["VS Code", "JavaScript", "Node.js", "GitHub Actions"]
order: 0
draft: false
publishedAt: 2026-12-29

highlights:
  problem: "Tema lama saya lolos semua pemeriksaan kontras, tetapi teksnya terlalu terang untuk sesi panjang dan ketiga variannya nyaris tidak bisa dibedakan."
  architecture: "Setiap tema punya palet sendiri di atas satu set aturan yang sama, dengan konsekuensi tema lama dihapus dan pengguna harus memilih ulang."
  implementation: "Teks yang lebih lembut menyisakan ruang kontras lebih sempit, jadi setiap sorotan disetel ulang per tema, dan Prism diuji lewat simulasi buta warna serta 46 grammar bahasa."
  result: "Kontras teks utama turun dari 13,5:1 ke sekitar 10:1, sementara 9.420 pemeriksaan di empat tema tetap lolos tanpa satu pun gagal."

metrics:
  - value: "9,420 / 0"
    label: "Pemeriksaan kontras dan jarak warna di empat tema / yang gagal"
  - value: "10.1:1"
    label: "Kontras teks utama di Root, turun dari 13,5:1 di NubiBuilds Dark"
  - value: "4.53:1"
    label: "Kontras teks terendah pada pasangan yang wajib memenuhi 4,5:1 (WCAG AA)"
  - value: "357 / 46"
    label: "Token yang diuji / grammar bahasa, untuk Prism tanpa language server"

repo: "https://github.com/nubibuilds/nubibuilds-vscode-theme"
demo: "https://marketplace.visualstudio.com/items?itemName=danaharliansyah.nubibuilds-dark"

cover: "../assets/nubishell/cover.png"
coverAlt: "Tulisan NubiShell dan tagline Four dark terminal themes for VS Code di atas empat jendela editor berlabel Phosphor, Root, Prism, dan Moss yang menampilkan kode yang sama"
gallery:
  - src: "../assets/nubishell/editor-root.png"
    alt: "VS Code dengan NubiShell Root: Explorer, sample.ts, dan terminal di satu latar hijau kehitaman, dengan keyword hijau, string warna pasir, dan fungsi cyan"
    caption: "Root: terminal modern, titik awal yang disarankan"
  - src: "../assets/nubishell/editor-phosphor.png"
    alt: "Jendela yang sama dengan NubiShell Phosphor: hampir semua kode dalam gradasi hijau, hanya angka dan konstanta yang berwarna kuning hangat"
    caption: "Phosphor: CRT hijau klasik"
  - src: "../assets/nubishell/editor-moss.png"
    alt: "Jendela yang sama dengan NubiShell Moss: latar hijau zaitun yang lebih terang dengan keyword hijau kekuningan"
    caption: "Moss: paling lembut, untuk sesi panjang"
  - src: "../assets/nubishell/theme-picker.png"
    alt: "Pemilih Color Theme yang difilter dengan kata NubiShell, menampilkan Moss, Root, Prism, dan Phosphor"
    caption: "Keempat tema ada dalam satu extension"
---

## Masalah

Pada November saya merilis [NubiBuilds Dark](/id/work/nubibuilds-dark-vscode-theme/), tema VS Code yang memakai palet situs ini. Secara angka tema itu beres: setiap pasangan warna diperiksa skrip dan semuanya lolos. Setelah dipakai, muncul dua masalah yang tidak ditangkap skrip mana pun.

Pertama, **terlalu terang untuk sesi panjang**. Teks utamanya mencapai 13,5:1 terhadap latar, tiga kali batas minimum WCAG AA. String memakai hijau aksen yang sama terangnya, padahal string ada di mana-mana. Pemeriksaan saya hanya punya batas bawah, jadi tidak ada yang memberi tahu ketika kontrasnya berlebihan.

Kedua, **tiga varian yang sebenarnya satu tema**. Dark, Dark Void, dan Dark Float hanya berbeda susunan latar. Memilih di antara ketiganya hampir tidak mengubah apa pun pada kode yang dibaca.

**Batasan**

- Satu orang, untuk desain, kode, dan pengujian.
- Extension sudah tayang di Marketplace, jadi pembaruan harus tetap sampai ke siapa pun yang sudah memasangnya.
- Teks tetap minimal 4,5:1 dan indikator UI minimal 3:1, di semua permukaan dan di bawah semua sorotan.
- Tema yang sudah dirilis tidak boleh berubah diam-diam ketika tema baru ditambahkan.

## Arsitektur

Fondasinya sama seperti versi pertama: file tema tidak ditulis tangan, tetapi dihasilkan oleh satu skrip, lalu file *hasilnya* yang diperiksa. Yang berubah adalah isinya. Sekarang ada empat palet, dan dari dua pemeriksa menjadi empat. GitHub Actions menjalankan semuanya di setiap pull request.

```text
  scripts/build-theme.mjs
  ├── palettes  root · phosphor · moss · prism
  ├── alphas    kekuatan sorotan, disetel per tema
  └── rules     842 Color ID + aturan token, dipakai bersama
            │  npm run build
            ▼
  themes/*.json   empat file tema
            │  npm run check
            ▼
  check-contrast    2.265 per tema, 2.625 untuk Prism
  check-coverage    ID resmi, palet, satu latar
  check-vision      simulasi buta warna   (Prism)
  check-languages   357 token, 46 grammar (Prism)
            │  ada yang gagal → exit 1
            ▼
  vsce package  →  nubibuilds-dark-0.4.0.vsix
```

### Satu palet per tema, bukan satu latar per tema

| Tema | Karakter | Teks utama |
| --- | --- | --- |
| **Root** | Terminal modern: keyword hijau, string warna pasir, fungsi cyan | 10,1:1 |
| **Phosphor** | CRT klasik: gradasi hijau; warna hangat untuk angka, konstanta, peringatan, dan error | 9,9:1 |
| **Moss** | Hijau kekuningan di latar yang lebih terang | 9,5:1 |
| **Prism** | Penuh warna di atas latar Phosphor | 11,5:1 |

Peran syntax juga dipisah dari warna sinyal antarmuka. Dulu amber berarti "tipe" sekaligus "peringatan", jadi satu tidak bisa diubah tanpa mengubah yang lain.

- **Alasan:** Setiap tema sekarang punya alasan untuk dipilih, dan warna kode bisa dilembutkan tanpa melemahkan peringatan dan error.
- **Konsekuensi:** Setiap palet harus disetel sendiri. Nilai sorotan yang lolos di satu tema belum tentu lolos di tema lain.

### Nama baru, ID extension lama

Nama tampilannya menjadi NubiShell, tetapi ID-nya tetap `danaharliansyah.nubibuilds-dark`.

- **Alasan:** ID baru berarti extension baru. Pengguna lama akan tertinggal di 0.1.2 tanpa pernah diberi tahu.
- **Konsekuensi:** ID dan nama tidak lagi cocok. Ketiga tema lama juga dihapus, jadi setelah memperbarui, pengguna harus memilih tema lagi. Changelog dan catatan rilis menjelaskan caranya.

### Satu latar untuk seluruh jendela

Di 0.2.0 editor sengaja dibuat paling terang, dengan sidebar dan bar yang lebih gelap. Di layar, hasilnya justru membuat editor tampak seperti panel terpisah. Versi 0.3.0, yang rilis beberapa jam kemudian, membalik keputusan itu: editor, tab, sidebar, panel, terminal, dan semua bar memakai satu warna, dipisahkan garis samar.

- **Alasan:** Terminal adalah satu permukaan. Garis tipis sudah cukup untuk menunjukkan batas.
- **Konsekuensi:** Keseragaman mudah rusak oleh satu suntingan, jadi pemeriksa coverage sekarang gagal kalau salah satu dari 31 latar atau 24 garis pemisah menyimpang. Menu dan pop-up tetap punya warna sendiri supaya terlihat mengambang.

### Aturan baru hanya berlaku untuk Prism

Prism membutuhkan aturan yang tidak dimiliki tema lain, misalnya warna tersendiri untuk parameter, `this`, dan decorator. Palet boleh mendefinisikan peran itu; kalau tidak, peran tersebut meminjam warna yang sudah ada.

- **Alasan:** Root, Phosphor, dan Moss tetap identik byte demi byte dengan versi 0.3.0.
- **Konsekuensi:** Perbaikan bahasa yang ditemukan untuk Prism belum dinikmati ketiga tema lain.

## Implementasi

### Teks lebih lembut, ruang kontras lebih sempit

Seleksi, hasil pencarian, dan baris diff digambar sebagai lapisan transparan di bawah kode. Setiap lapisan menggerus kontras teks di atasnya. Karena palet barunya lebih lembut, nilai lama tidak bisa dibawa begitu saja. Dengan nilai lama di Root, komentar pada baris aktif turun ke 4,28:1 di bawah seleksi dan 4,11:1 di bawah hasil pencarian aktif.[^1] Jadi setiap lapisan disetel ulang per tema:

| Sorotan | NubiBuilds Dark | Root | Phosphor | Moss |
| --- | --- | --- | --- | --- |
| Seleksi | 15% | 11,5% | 10% | 12,5% |
| Hasil pencarian aktif | 17% | 12% | 11% | 13% |
| Baris diff + kata | 9% + 6% | 7,5% + 4% | 6,5% + 3,5% | 8% + 4,5% |
| Baris eksekusi debug | 16% | 12% | 11% | 13% |

Harganya jelas: sorotan lebih samar daripada di tema lama.

### Seleksi biru di tema hijau

Di Prism, seleksi yang samar terasa tidak cukup. Dengan hijau aksen, batasnya sekitar 12%; sedikit di atas itu, coral sudah jatuh di bawah 4,5:1. Hijau terang ikut menaikkan luminansi latar, dan luminansilah yang dihitung rasio kontras.

Solusinya biru tua, `#2b62b8`. Karena gelap, ia bisa dipakai sampai 30,5% dengan kontras terendah 4,53:1. Jarak warnanya dari latar naik dari ΔE 14,8 menjadi 22,4: lebih mudah terlihat, dengan kontras teks yang praktis sama.[^1]

![NubiShell Prism dengan beberapa baris kode terseleksi: latar seleksi biru tua, sementara keyword, tipe, string, dan parameter di atasnya tetap terbaca](../assets/nubishell/prism-selection.png "Seleksi biru 30,5% di Prism: mencolok tanpa meredupkan kode di atasnya")

### Menguji warna untuk mata yang berbeda

Tema penuh warna hanya berguna kalau warnanya bisa dibedakan. `check-vision.mjs` menyimulasikan protanopia, deuteranopia, dan tritanopia, lalu mengukur jarak setiap pasangan warna yang penting.

```js title="scripts/check-vision.mjs"
// Fourteen syntax roles cannot all stay apart for two-cone vision. The upright
// roles that fill most code must; parameters, `this`, decorators and comments
// are also italic, and tags sit between angle brackets.
const groups = [
  ['Main syntax roles', 9, pairsOf(['keyword', 'func', 'string', 'type', 'number', 'property', 'fg'])],
  ['Error, warning, information, success', 11, pairsOf(['coral', 'amber', 'cyan', 'accent'])],
  ['Neighbouring bracket levels', 15, [1, 2, 3, 4, 5, 6].map((i) => [`b${i}`, `b${(i % 6) + 1}`])],
];
```

Pemeriksaan ini tidak menuntut semua pasangan berbeda, karena untuk empat belas warna itu tidak mungkin. Yang wajib terpisah adalah peran yang mengisi sebagian besar kode, warna sinyal, dan tingkat bracket yang bertetangga. Sisanya dibantu huruf miring atau tanda kurung sudut.

> [!IMPORTANT]
> Hanya Prism yang memenuhi syarat ini. Ketika pemeriksa yang sama saya arahkan ke Root, keyword hijau dan string warna pasir berjarak ΔE 0,5 pada protanopia: praktis warna yang sama.[^2] Kalau Anda buta warna, pakailah Prism.

![NubiShell Prism di VS Code: Explorer, sample.ts, dan terminal di satu latar gelap, dengan keyword hijau, tipe cyan, fungsi biru, properti ungu, dan parameter merah muda](../assets/nubishell/editor-prism.png "Prism: setiap peran punya warnanya sendiri")

### Menutup celah antarbahasa

Grammar tiap bahasa menamai token dengan cara berbeda. Tanpa language server, `string` di C# dianggap keyword dan kunci di file `.env` dianggap teks biasa. `check-languages.mjs` menjalankan contoh kode lewat 46 grammar TextMate dan memeriksa peran warna 357 token. Tanpa aturan tambahan, 17 token di 10 bahasa dan format berwarna salah.[^2] Dengan aturan itu, tidak ada.

Prism juga menetapkan 74 warna yang disediakan Error Lens, GitLens, dan GitHub Pull Requests untuk tema.

### Dibangun bersama Claude Code

Sebagian besar skrip, dan artikel ini, dikerjakan bersama Claude Code. Saya memilih arah dari beberapa prototype (Prism dipilih dari tiga kandidat), mengambil keputusan rilis, dan menjalankan uji manual di VS Code. Uji manual 0.2.0 dan 0.4.0 lolos tanpa temuan.

**Tahapan**

1. 14–26 Nov: NubiBuilds Dark 0.1.0 sampai 0.1.2, tiga varian dari satu palet.
2. 29 Des, 00.54 WIB: v0.2.0 di GitHub. Nama baru, dengan Root, Phosphor, dan Moss menggantikan tema lama.
3. 29 Des, 06.50 WIB: v0.3.0. Satu latar untuk seluruh jendela; versi NubiShell pertama di Marketplace.
4. 29 Des, 23.52 WIB: v0.4.0. Prism, dua pemeriksa baru, dan cover empat tema; tayang di Marketplace lima menit kemudian.

## Hasil

NubiShell 0.4.0 tayang di [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=danaharliansyah.nubibuilds-dark). Cari NubiShell di tampilan Extensions, atau buka Quick Open (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>P</kbd>) dan jalankan `ext install danaharliansyah.nubibuilds-dark`. Paket [di GitHub](https://github.com/nubibuilds/nubibuilds-vscode-theme/releases/tag/v0.4.0) berukuran sekitar 60 KB.

- **9.420 pemeriksaan, 0 gagal:** 2.265 untuk masing-masing dari Root, Phosphor, dan Moss, serta 2.625 untuk Prism.[^3]
- **Teks utama lebih lembut:** dari 13,5:1 ke 10,1:1 di Root, 9,9:1 di Phosphor, dan 9,5:1 di Moss.
- **4,53:1** adalah kontras teks terendah pada pasangan yang wajib memenuhi 4,5:1: coral di bawah seleksi pada baris aktif di Prism.
- **Buta warna (Prism):** peran syntax utama berjarak minimal ΔE 9,9 di ketiga simulasi.
- **842 dari 971** Color ID resmi ditetapkan di setiap tema, naik dari 837.
- **Satu latar terbukti di layar:** pada tangkapan layar keempat tema, activity bar, sidebar, tab, editor, panel, status bar, dan title bar memiliki nilai piksel yang sama persis.[^4]

Yang belum terbukti adalah kenyamanannya. Angka kontras yang lebih rendah bukan bukti mata lebih nyaman; itu perlu pemakaian berminggu-minggu dan pendapat orang lain. Penggunanya juga masih sedikit: Marketplace mencatat 7 instalasi per 31 Desember 2026.

**Yang akan saya lakukan berikutnya**

- Membawa perbaikan bahasa dari Prism ke Root, Phosphor, dan Moss.
- Memeriksa latar menyatu dengan Modern UI VS Code dinyalakan, dan menilai 59 Color ID antarmuka baru yang masih dibiarkan default.
- Menerbitkan ke Open VSX, supaya VSCodium dan editor sejenis bisa memasangnya.
- Mempertimbangkan varian High Contrast, yang sampai sekarang belum ada.

## Pelajaran

- **Batas bawah saja tidak cukup.** Pemeriksa yang hanya bertanya "apakah cukup kontras?" akan meloloskan tema yang melelahkan.
- **Varian harus berbeda pada hal yang dilihat pengguna.** Tiga susunan latar lebih murah dirawat, tetapi tidak memberi pilihan yang berarti.
- **Lindungi yang sudah dirilis.** Dengan aturan Prism yang terpisah, saya bisa bereksperimen tanpa mengubah satu warna pun di tema yang sudah dirilis.

[^1]: Dihitung pada 31 Desember 2026 dengan rumus yang sama seperti `check-contrast.mjs`: lapisan ditumpuk di atas warna baris aktif, dengan alpha yang dibulatkan ke 8 bit untuk Prism. ΔE adalah CIE76, diukur dari latar editor.

[^2]: Diukur pada 31 Desember 2026 di salinan repositori: `check-vision.mjs` dijalankan pada palet Root, dan `check-languages.mjs` dijalankan setelah aturan celah bahasa dinonaktifkan. Keduanya bukan bagian dari `npm run check`, yang hanya menjalankan dua pemeriksaan ini untuk Prism.

[^3]: Dari `npm run check` pada commit `3033601`, 31 Desember 2026. Per tema: 240 pasangan teks di atas permukaan, 1.764 pasangan syntax di atas lapisan transparan, 57 komponen non-teks, 167 teks UI, 28 jarak kategori, dan 9 pengecualian dengan batas 3:1. Prism menambah 360 pemeriksaan untuk warna extension.

[^4]: Tangkapan layar diambil pada 31 Desember 2026 di VS Code 1.151 (code-server) dengan `.vsix` 0.4.0 yang dirilis, pada salinan folder `samples/`, dengan tata letak bawaan. Diagnostik TypeScript dimatikan. Cover adalah hasil render, bukan tangkapan layar.
