# Latihan: Landing Page Restoran

## Deskripsi

- **Navbar:** Layout flexbox, tipografi, border-bottom
- **Hero section:** Background gradient (warm tones), heading besar dengan letter-spacing, subtitle dengan line-height
- **Menu section:** Grid 3 kolom, kartu menu dengan `bg-blend-multiply` overlay pada placeholder warna, hierarki tipografi (nama dish, deskripsi, harga), divider `border-b`
- **Gallery section:** Grid 4 kolom, placeholder warna dengan **grayscale** yang hilang saat hover, adjustment brightness/contrast, rounded corners
- **Testimonial section:** Kartu dengan teks italic besar, background **glassmorphism** (backdrop-blur), dekorasi **ring**, box shadow dengan efek glow
- **Footer:** Layout grid, **divide** utilities, **opacity** untuk teks muted

Latihan ini menguji pemahaman menyeluruh: flexbox, grid, spacing/sizing, tipografi, background/gradient/blend, border/ring, filter, dan efek (shadow, opacity, backdrop-blur).

---

## Langkah-Langkah

### 1. Siapkan file HTML

Buat file baru `latihan-landing-page-restoran.html` dengan boilerplate HTML dan Play CDN:

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Warung Nusantara</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
</head>
<body>
    <!-- langkah selanjutnya di sini -->
</body>
</html>
```

### 2. Styling body

Pada `<body>`, berikan background putih dan font anti-aliased:

```html
<body class="bg-white antialiased">
```

### 3. Navbar — container luar

Buat elemen navbar dengan border-bottom halus:

```html
<nav class="border-b border-gray-200">
    <!-- langkah selanjutnya di sini -->
</nav>
```

### 4. Navbar — struktur dalam

Di dalam nav, buat container dan layout flex:

```html
<div class="max-w-6xl mx-auto px-6 flex justify-between items-center h-16">
    <!-- langkah selanjutnya di sini -->
</div>
```

### 5. Navbar — logo dan menu

Di dalam div layout navbar, tambahkan logo di kiri dan menu navigasi di kanan:

```html
<span class="text-xl font-bold text-amber-700 tracking-tight">Warung Nusantara</span>
<div class="flex gap-6">
    <a class="text-sm text-gray-600 hover:text-amber-700 transition-colors duration-200">Menu</a>
    <a class="text-sm text-gray-600 hover:text-amber-700 transition-colors duration-200">Galeri</a>
    <a class="text-sm text-gray-600 hover:text-amber-700 transition-colors duration-200">Testimoni</a>
    <a class="text-sm text-gray-600 hover:text-amber-700 transition-colors duration-200">Kontak</a>
</div>
```

### 6. Hero section — container luar

Di bawah navbar, buat section hero dengan background gradient warm:

```html
<section class="bg-gradient-to-r from-amber-600 via-orange-500 to-rose-500 py-20 px-6">
    <!-- langkah selanjutnya di sini -->
</section>
```

### 7. Hero — konten

Di dalam section hero, buat container konten dengan heading besar, subtitle, dan tombol:

```html
<div class="max-w-3xl mx-auto text-center">
    <h1 class="text-5xl font-bold text-white tracking-tight mb-4">Cita Rasa Nusantara</h1>
    <p class="text-lg text-white/80 leading-relaxed mb-8">
        Nikmati sajian autentik dari berbagai penjuru Indonesia.
        Dimasak dengan resep turun-temurun dan bahan pilihan terbaik.
    </p>
    <a class="inline-block bg-white text-amber-700 font-semibold px-8 py-3 rounded-lg hover:bg-amber-50 transition duration-200">
        Lihat Menu
    </a>
</div>
```

### 8. Menu section — heading

Di bawah hero, buat section menu:

```html
<section class="py-20 px-6">
    <div class="max-w-6xl mx-auto">
        <h2 class="text-3xl font-bold text-gray-900 text-center tracking-tight mb-3">Menu Andalan</h2>
        <p class="text-gray-500 text-center max-w-xl mx-auto mb-12">
            Pilihan hidangan terbaik yang selalu menjadi favorit pelanggan kami.
        </p>
        <!-- langkah selanjutnya di sini -->
    </div>
</section>
```

### 9. Menu section — grid container

Di dalam container menu, buat grid 3 kolom:

```html
<div class="grid grid-cols-3 gap-8">
    <!-- langkah selanjutnya di sini -->
</div>
```

### 10. Menu — kartu pertama (Nasi Goreng Spesial)

Buat kartu menu pertama. Area warna placeholder menggunakan `bg-blend-multiply` untuk efek overlay berwarna:

```html
<div class="bg-white rounded-xl shadow-md hover:shadow-xl transition duration-300">
    <div class="aspect-video bg-amber-800 bg-blend-multiply rounded-t-xl"></div>
    <div class="p-5">
        <h3 class="text-lg font-bold text-gray-800 mb-1">Nasi Goreng Spesial</h3>
        <p class="text-sm text-gray-500 mb-3">Nasi goreng dengan telur, ayam, dan sambal matah khas Bali.</p>
        <div class="border-b border-gray-200 mb-3"></div>
        <p class="text-amber-700 font-bold">Rp 35.000</p>
    </div>
</div>
```

### 11. Menu — kartu kedua (Rendang Sapi)

```html
<div class="bg-white rounded-xl shadow-md hover:shadow-xl transition duration-300">
    <div class="aspect-video bg-red-900 bg-blend-multiply rounded-t-xl"></div>
    <div class="p-5">
        <h3 class="text-lg font-bold text-gray-800 mb-1">Rendang Sapi</h3>
        <p class="text-sm text-gray-500 mb-3">Rendang daging sapi empuk dengan bumbu rempah Padang.</p>
        <div class="border-b border-gray-200 mb-3"></div>
        <p class="text-amber-700 font-bold">Rp 50.000</p>
    </div>
</div>
```

### 12. Menu — kartu ketiga (Soto Ayam Lamongan)

```html
<div class="bg-white rounded-xl shadow-md hover:shadow-xl transition duration-300">
    <div class="aspect-video bg-yellow-700 bg-blend-multiply rounded-t-xl"></div>
    <div class="p-5">
        <h3 class="text-lg font-bold text-gray-800 mb-1">Soto Ayam Lamongan</h3>
        <p class="text-sm text-gray-500 mb-3">Soto kuning khas Lamongan dengan koya dan perasan jeruk nipis.</p>
        <div class="border-b border-gray-200 mb-3"></div>
        <p class="text-amber-700 font-bold">Rp 30.000</p>
    </div>
</div>
```

### 13. Gallery section — heading

Di bawah section menu, buat section galeri:

```html
<section class="bg-gray-50 py-20 px-6">
    <div class="max-w-6xl mx-auto">
        <h2 class="text-3xl font-bold text-gray-900 text-center tracking-tight mb-3">Galeri Suasana</h2>
        <p class="text-gray-500 text-center max-w-xl mx-auto mb-12">
            Suasana hangat dan nyaman yang menemani setiap hidangan.
        </p>
        <!-- langkah selanjutnya di sini -->
    </div>
</section>
```

### 14. Gallery — grid 4 kolom

Di dalam container galeri, buat grid 4 kolom dengan item-item placeholder berwarna. Setiap item memiliki **grayscale** yang hilang saat hover, dan adjustment **brightness**:

```html
<div class="grid grid-cols-4 gap-4">
    <div class="aspect-square bg-amber-400 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
    <div class="aspect-square bg-orange-500 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
    <div class="aspect-square bg-rose-400 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
    <div class="aspect-square bg-red-700 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
    <div class="aspect-square bg-yellow-600 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
    <div class="aspect-square bg-amber-700 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
    <div class="aspect-square bg-orange-300 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
    <div class="aspect-square bg-rose-600 rounded-lg grayscale hover:grayscale-0 brightness-90 hover:brightness-110 transition duration-500"></div>
</div>
```

### 15. Testimonial section — container

Di bawah galeri, buat section testimonial dengan background gradient gelap:

```html
<section class="bg-gradient-to-br from-gray-900 via-gray-800 to-gray-900 py-20 px-6">
    <div class="max-w-3xl mx-auto text-center">
        <!-- langkah selanjutnya di sini -->
    </div>
</section>
```

### 16. Testimonial — heading

Tambahkan heading section:

```html
<h2 class="text-3xl font-bold text-white tracking-tight mb-12">Kata Mereka</h2>
```

### 17. Testimonial — kartu glassmorphism

Buat kartu testimonial dengan efek glassmorphism, ring dekoratif, dan shadow glow:

```html
<div class="backdrop-blur-lg bg-white/10 border border-white/20 rounded-2xl p-8 shadow-xl shadow-amber-500/20 ring-2 ring-offset-4 ring-offset-gray-900 ring-amber-300">
    <p class="text-xl text-white italic leading-relaxed mb-6">
        "Rendangnya luar biasa! Rasanya persis seperti masakan nenek saya di Padang.
        Suasana restoran juga sangat nyaman dan pelayanan ramah."
    </p>
    <p class="text-amber-300 font-semibold">— Siti Rahmawati</p>
    <p class="text-white/50 text-sm">Pelanggan Setia</p>
</div>
```

### 18. Footer — container

Di bawah testimonial, buat footer:

```html
<footer class="bg-gray-900 py-12 px-6">
    <div class="max-w-6xl mx-auto">
        <!-- langkah selanjutnya di sini -->
    </div>
</footer>
```

### 19. Footer — grid layout

Di dalam container footer, buat grid 3 kolom dengan divide vertikal:

```html
<div class="grid grid-cols-3 gap-8 divide-x divide-gray-700">
    <!-- langkah selanjutnya di sini -->
</div>
```

### 20. Footer — kolom pertama (brand)

Di kolom pertama, tambahkan nama brand dan deskripsi singkat:

```html
<div class="pr-8">
    <h3 class="text-lg font-bold text-white mb-3">Warung Nusantara</h3>
    <p class="text-sm text-white/50 leading-relaxed">
        Menyajikan cita rasa autentik Nusantara sejak 2010.
        Setiap hidangan dibuat dengan cinta dan bahan pilihan.
    </p>
</div>
```

### 21. Footer — kolom kedua (jam buka)

```html
<div class="pl-8 pr-8">
    <h3 class="text-lg font-bold text-white mb-3">Jam Buka</h3>
    <div class="space-y-2">
        <p class="text-sm text-white/50">Senin - Jumat: 10:00 - 22:00</p>
        <p class="text-sm text-white/50">Sabtu - Minggu: 09:00 - 23:00</p>
    </div>
</div>
```

### 22. Footer — kolom ketiga (kontak)

```html
<div class="pl-8">
    <h3 class="text-lg font-bold text-white mb-3">Kontak</h3>
    <div class="space-y-2">
        <p class="text-sm text-white/50">Jl. Merdeka No. 123, Jakarta</p>
        <p class="text-sm text-white/50">021-555-1234</p>
        <p class="text-sm text-white/50">info@warungnusantara.id</p>
    </div>
</div>
```

### 23. Footer — copyright

Di bawah grid footer (masih di dalam container), tambahkan copyright dengan opacity rendah:

```html
<div class="border-t border-gray-700 mt-8 pt-8 text-center">
    <p class="text-sm text-white opacity-40">2025 Warung Nusantara. Semua hak dilindungi.</p>
</div>
```

---

## Hasil yang Diharapkan

```
┌─────────────────────────────────────────────────────┐
│  Warung Nusantara          Menu Galeri Testimoni    │  ← navbar + border-b
├─────────────────────────────────────────────────────┤
│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│
│░░░░░      Cita Rasa Nusantara           ░░░░░░░░░░░░│  ← gradient hero
│░░░░░      Nikmati sajian autentik...     ░░░░░░░░░░░│     text-5xl, tracking-tight
│░░░░░      [Lihat Menu]                  ░░░░░░░░░░░░│
│░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│
├─────────────────────────────────────────────────────┤
│                                                     │
│              Menu Andalan                           │
│         Pilihan hidangan terbaik...                 │
│                                                     │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐     │
│  │▓▓▓▓▓▓▓▓▓▓▓▓│  │▓▓▓▓▓▓▓▓▓▓▓▓│  │▓▓▓▓▓▓▓▓▓▓▓▓│     │  ← bg-blend-multiply
│  │ Nasi Goreng│  │ Rendang    │  │ Soto Ayam  │     │
│  │ desc...    │  │ desc...    │  │ desc...    │     │
│  │ ────────── │  │ ────────── │  │ ────────── │     │  ← border-b divider
│  │ Rp 35.000  │  │ Rp 50.000  │  │ Rp 30.000  │     │
│  └────────────┘  └────────────┘  └────────────┘     │
├─────────────────────────────────────────────────────┤
│░░░░░░░░░░ Galeri Suasana ░░░░░░░░░░░░░░░░░░░░░░░░░│  ← bg-gray-50
│░░ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ░░░░░░░░░░░░░░░░░░░░│
│░░ │▓▓▓▓│ │▓▓▓▓│ │▓▓▓▓│ │▓▓▓▓│ ░░░░░░░░░░░░░░░░░░░░│  ← grayscale, 4 kolom
│░░ └────┘ └────┘ └────┘ └────┘ ░░░░░░░░░░░░░░░░░░░░│     hover: color + bright
│░░ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ░░░░░░░░░░░░░░░░░░░░│
│░░ │▓▓▓▓│ │▓▓▓▓│ │▓▓▓▓│ │▓▓▓▓│ ░░░░░░░░░░░░░░░░░░░░│
│░░ └────┘ └────┘ └────┘ └────┘ ░░░░░░░░░░░░░░░░░░░░│
├─────────────────────────────────────────────────────┤
│▓▓▓▓▓▓▓▓▓▓ Kata Mereka ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│  ← gradient gelap
│▓▓ ┌───────────────────────────────────────────┐  ▓▓│
│▓▓ │  "Rendangnya luar biasa!..."              │  ▓▓│  ← glassmorphism + ring
│▓▓ │   — Siti Rahmawati                        │  ▓▓│     + shadow glow amber
│▓▓ └───────────────────────────────────────────┘  ▓▓│
├────────────────────────────────────────────────────┤
│▓▓ Warung       │ Jam Buka      │ Kontak          ▓▓│  ← footer grid + divide-x
│▓▓ Nusantara    │ Sen-Jum 10-22 │ Jl. Merdeka     ▓▓│
│▓▓ desc...      │ Sab-Min 09-23 │ 021-555-1234    ▓▓│
│▓▓ ────────────────────────────────────────────── ▓▓│  ← border-t
│▓▓        2025 Warung Nusantara...                ▓▓│  ← opacity-40
└────────────────────────────────────────────────────┘
```

---

## Checklist Penyelesaian

### Navbar
- [ ] Layout menggunakan `flex justify-between items-center`
- [ ] Ada `border-b border-gray-200` di nav
- [ ] Logo menggunakan `text-xl font-bold tracking-tight`
- [ ] Link menu memiliki `hover:text-amber-700` dengan transisi

### Hero Section
- [ ] Background menggunakan `bg-gradient-to-r from-amber-600 via-orange-500 to-rose-500`
- [ ] Heading menggunakan `text-5xl font-bold tracking-tight`
- [ ] Subtitle menggunakan `leading-relaxed` dan `text-white/80`
- [ ] Padding menggunakan `py-20 px-6`

### Menu Section
- [ ] Layout menggunakan `grid grid-cols-3 gap-8`
- [ ] Area placeholder menu menggunakan `bg-blend-multiply`
- [ ] Setiap kartu memiliki `shadow-md` dan `hover:shadow-xl` dengan transisi
- [ ] Ada divider `border-b border-gray-200` antara deskripsi dan harga
- [ ] Harga menggunakan `text-amber-700 font-bold`

### Gallery Section
- [ ] Layout menggunakan `grid grid-cols-4 gap-4`
- [ ] Setiap item menggunakan `aspect-square` dan `rounded-lg`
- [ ] Filter: `grayscale hover:grayscale-0` dengan `transition duration-500`
- [ ] Brightness: `brightness-90 hover:brightness-110`

### Testimonial Section
- [ ] Background menggunakan gradient gelap (`from-gray-900 via-gray-800 to-gray-900`)
- [ ] Kartu menggunakan glassmorphism (`backdrop-blur-lg bg-white/10 border border-white/20`)
- [ ] Dekorasi ring: `ring-2 ring-offset-4 ring-offset-gray-900 ring-amber-300`
- [ ] Shadow glow: `shadow-xl shadow-amber-500/20`
- [ ] Teks quote menggunakan `italic` dan `leading-relaxed`

### Footer
- [ ] Layout menggunakan `grid grid-cols-3 gap-8`
- [ ] Kolom-kolom dipisahkan `divide-x divide-gray-700`
- [ ] Teks deskripsi menggunakan `text-white/50` (opacity rendah)
- [ ] Copyright menggunakan `opacity-40`
- [ ] Ada `border-t border-gray-700` sebagai pemisah copyright

---
