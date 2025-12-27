# Portfolio Website - Nur Azizah Tuzzahroh

Selamat datang di repositori website portfolio profesional **Nur Azizah Tuzzahroh**. Website ini dirancang untuk menampilkan pengalaman, portfolio projects, skills, dan informasi kontak secara interaktif dan responsif.

## 📋 Daftar Isi
- [Fitur Utama](#fitur-utama)
- [Struktur File](#struktur-file)
- [Cara Menggunakan](#cara-menggunakan)
- [Panduan Mengedit](#panduan-mengedit)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Responsive Design](#responsive-design)

## ✨ Fitur Utama

### 1. **Navigation & Burger Menu**
- Menu navigasi responsif di desktop
- Burger menu (hamburger icon) otomatis muncul di tablet/mobile
- Animasi hamburger icon berubah menjadi X saat menu dibuka
- Menu tertutup otomatis saat user klik link navigasi

### 2. **Hero Section**
- Pengenalan nama dan deskripsi profesional
- Gambar profil (avatar)
- Layout responsif yang menyesuaikan di mobile

### 3. **Experiences Section**
- Menampilkan 4 pengalaman profesional:
  - Public Speaking & Event Experience
  - Small Business Experience (Baking)
  - Creative Writing Project
  - Content Creation & Education
- Card design dengan hover effect

### 4. **Portfolio Section**
- Showcase 4 portfolio projects dengan:
  - Cover image
  - Project title
  - Tags/kategori
  - Deskripsi project

### 5. **Skills & Education**
- Timeline pendidikan (education)
- Daftar soft skills (komunikasi, leadership, dll)
- Daftar hard skills (baking, coding, design, dll)
- Layout grid yang responsif

### 6. **Contact Information**
- Alamat lengkap
- Nomor telepon
- Email untuk kontak
- Social media icon (Instagram, LinkedIn, GitHub, Facebook)

### 7. **Footer**
- Social media icons dengan hover effect
- Copyright information

---

## 📁 Struktur File

```
Portfolio Website/
│
├── index.html              # File HTML utama website
├── styles.css              # Stylesheet utama (448 baris)
├── responsive.css          # Media queries untuk responsiveness (132 baris)
├── main.js                 # JavaScript untuk burger menu dan smooth scroll
├── README.md              # Dokumentasi ini
│
├── assets/                # Folder untuk aset website
│   ├── hero.png          # Gambar hero section
│   ├── portfolio 1.JPG   # Portfolio image 1
│   ├── portfolio 2.jpeg  # Portfolio image 2
│   ├── portfolio 3.png   # Portfolio image 3
│   ├── portfolio 4.jpeg  # Portfolio image 4
|   └── CV NUR AZIZAH TUZZAHROH (1).pdf
```

---

## 🚀 Cara Menggunakan

### Menjalankan Website Secara Lokal

Website ini menggunakan Python HTTP Server. Untuk menjalankan:

```bash
# Di terminal Replit, server sudah berjalan otomatis pada port 5000
# Atau jalankan manual:
python3 -m http.server 5000
```

Kemudian buka di browser:
- **Lokal**: `http://localhost:5000`
- **Replit**: Lihat di panel preview Replit

### Upload Foto ke Website

Untuk menambahkan foto/asset baru ke website:

1. **Via Replit File Manager**:
   - Buka folder `assets/` atau `images/`
   - Drag & drop file foto ke folder tersebut
   - Atau upload via file upload tools

2. **Referensikan di HTML**:
   ```html
   <img src="assets/nama-foto.jpg" alt="Deskripsi">
   ```

---

## ✏️ Panduan Mengedit

### Mengedit Konten (Text/Bio)
Edit file `index.html` bagian yang ingin diubah:

**Contoh mengubah deskripsi hero:**
```html
<p class="hero-description">
  Teks deskripsi Anda di sini
</p>
```

**Contoh mengubah portfolio:**
```html
<div class="portfolio">
  <img src="assets/portfolio-baru.jpg" alt="Judul">
  <h4>Judul Project</h4>
  <p>Deskripsi project Anda di sini</p>
</div>
```

### Mengedit Design/Styling
Edit file `styles.css` untuk mengubah warna, ukuran font, dll:

```css
/* Warna utama (purple) */
--primaryIconColor: #7e74f1;

/* Warna background */
--primaryBackgroundColor: #fff;

/* Font size */
font-size: 1rem;
```

### Mengedit Responsive Breakpoints
Edit file `responsive.css` untuk mengubah tampilan di mobile/tablet:

```css
/* Breakpoint tablet (825px ke bawah) */
@media screen and (max-width: 825px) {
  /* Styling untuk tablet */
}

/* Breakpoint mobile (640px ke bawah) */
@media screen and (max-width: 640px) {
  /* Styling untuk mobile */
}
```

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Keterangan |
|-----------|-----------|
| **HTML5** | Struktur semantik website |
| **CSS3** | Styling dengan CSS Variables dan Grid Layout |
| **JavaScript (ES6)** | Interaktivitas burger menu dan smooth scrolling |
| **Google Fonts** | Font "Roboto" untuk typography |
| **Responsive Design** | Mobile-first approach |

### CSS Features yang Digunakan:
- ✅ CSS Grid dan Flexbox
- ✅ CSS Variables (custom properties)
- ✅ Media Queries (responsive breakpoints)
- ✅ CSS Transitions & Animations
- ✅ Hover effects

### JavaScript Features:
- ✅ DOM Manipulation (querySelector, classList)
- ✅ Event Listeners
- ✅ Smooth Scrolling (scrollIntoView)
- ✅ Toggle Classes

---

## 📱 Responsive Design

Website ini dirancang **mobile-first** dan responsif di semua ukuran layar:

### Breakpoints:

| Ukuran | Lebar | Deskripsi |
|--------|-------|-----------|
| **Desktop** | > 1200px | Menu horizontal, layout full |
| **Large Tablet** | 825px - 1200px | Menu mulai horizontal, burger siap |
| **Small Tablet** | 640px - 825px | **Burger menu aktif**, layout 1 kolom |
| **Mobile** | < 640px | Full responsif, ukuran font lebih kecil |

### Fitur Responsif:
- 🔄 Navigation menu berubah jadi burger menu di ≤825px
- 📱 Grid layout otomatis adjust jumlah kolom
- 🎯 Font size lebih kecil di mobile
- 🖼️ Images scale sesuai layar
- 📏 Padding/margin adjust untuk space lebih efisien

---

## 🎨 Palet Warna

Website menggunakan palet warna profesional:

```css
/* Primary Text */
--primaryTextColor: #232e35;        /* Dark blue-gray */

/* Secondary Text */
--secondaryTextColor: #656d72;      /* Medium gray */

/* Background */
--primaryBackgroundColor: #fff;     /* White */
--secondaryBackground: #fbfbfb;     /* Off-white */
--thirdBackgroundColor: #f5f3fe;    /* Light purple */

/* Accent (Icon Color) */
--primaryIconColor: #7e74f1;        /* Purple */
--primaryIconColorHover: #5d51e8;   /* Darker purple */

/* Borders */
--borderColor: #f1f1f1;             /* Very light gray */
--lineColor: #d9d9d9;               /* Light gray */
```

---

## 🔄 Burger Menu Functionality

### Cara Kerja:

```javascript
// 1. User klik burger icon
.burger addEventListener('click', () => {
  // 2. Toggle class 'nav-active' pada <nav>
  nav.classList.toggle('nav-active');
  
  // 3. Animate hamburger lines
  line1.classList.toggle('toggle-burger');
  line2.classList.toggle('toggle-burger');
  line3.classList.toggle('toggle-burger');
});

// 4. Ketika user klik menu item
navLinks.addEventListener('click', () => {
  // 5. Menu otomatis menutup
  nav.classList.remove('nav-active');
});
```

### Visual States:

**Burger Closed:**
```
☰ (hamburger icon)
```

**Burger Open:**
```
✕ (X icon - rotated lines)
```

---

## 📝 Tips untuk Menambah Konten Baru

### Menambah Portfolio Project Baru:

1. **Siapkan foto project** di folder `assets/`
2. **Edit `index.html`** dan copy struktur portfolio existing
3. **Ganti gambar dan teks** sesuai project baru

```html
<div class="portfolio">
  <div class="portfolio-cover">
    <img src="assets/portfolio-baru.jpg" alt="Project Baru">
  </div>
  <div class="portfolio-info">
    <div class="portfolio-title">
      <h4>Judul Project Baru</h4>
    </div>
    <div class="portfolio-tags">
      <div>Tag 1</div>
      <div>Tag 2</div>
    </div>
    <p>Deskripsi project Anda di sini...</p>
  </div>
</div>
```

### Menambah Skill Baru:

Edit section Skills & Education, tambahkan ke list:

```html
<ul>
  <li>Skill Baru Anda</li>
</ul>
```

---

## 🌐 Publishing/Deploy

Website sudah ter-publish ke Replit! 

### Update Website:
1. Edit file HTML/CSS/JS sesuai kebutuhan
2. **Tidak perlu republish** jika hanya edit teks/konten
3. **Republish diperlukan** jika mengubah struktur HTML atau cara styling

---

## 📞 Contact Information

**Nur Azizah Tuzzahroh**
- 📍 Palembang, South Sumatra
- 📱 +62 831 3934 0350
- 📧 nurazizahtuzzahroh@gmail.com
- 📎 [LinkedIn] | [Instagram] | [GitHub] | [Facebook]

---

## ✅ Checklist Website

- ✅ Navigation menu responsif
- ✅ Burger menu berfungsi
- ✅ All portfolio images loaded
- ✅ Responsive design tested
- ✅ Contact information updated
- ✅ Social media links ready
- ✅ Smooth scrolling active

---

## 🐛 Troubleshooting

### Burger menu tidak berfungsi?
- Pastikan `main.js` ter-load dengan baik (cek browser console)
- Jika error, refresh halaman atau clear cache

### Foto tidak muncul?
- Pastikan path file benar: `assets/nama-file.jpg`
- Cek huruf besar/kecil nama file (case sensitive)
- File harus di folder `assets/` bukan folder lain

### Website tidak responsif?
- Cek browser's responsive mode (F12 → toggle device toolbar)
- Pastikan `responsive.css` ter-load

---

## 📚 Referensi Cepat

| Kebutuhan | File | Action |
|-----------|------|--------|
| Edit konten teks | `index.html` | Edit bagian paragraf/heading |
| Ubah warna/design | `styles.css` | Edit CSS properties |
| Ubah responsiveness | `responsive.css` | Edit media queries |
| Tambah interaktivitas | `main.js` | Edit JavaScript |
| Tambah foto | `assets/` folder | Upload via file manager |

---

**Last Updated**: December 24, 2025  
**Version**: 1.0  
**Status**: Live & Published ✅

---

*Website ini dibuat untuk showcase profesional dan personal branding. Designed dengan mobile-first approach dan modern web standards.*
