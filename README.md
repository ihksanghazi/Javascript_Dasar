# 🟦 Modul 1 Pengenalan JavaScript

**🎯 Tujuan Pembelajaran**
Setelah pertemuan ini, peserta mampu:

- Memahami fungsi JavaScript dalam pengembangan web
- Menjelaskan perbedaan HTML, CSS, dan JavaScript
- Menjalankan JavaScript di browser
- Menggunakan `alert()` dan `console.log()` untuk debugging dasar

## 1️⃣ Apa itu JavaScript?

**JavaScript** adalah bahasa pemrograman yang digunakan untuk membuat website **interaktif dan dinamis**.
Jika:

- HTML → kerangka bangunan
- CSS → tampilan & desain
- JavaScript → perilaku & interaksi

JavaScript memungkinkan:

- Tombol bisa diklik
- Form divalidasi
- Data berubah tanpa reload
- Animasi berjalan
- Komunikasi dengan server (API)

📌 JavaScript **dijalankan langsung di browser**, bukan di server (kecuali Node.js).

### 🧪 Praktik 1: JavaScript Pertama

Buat file `index.html`, lalu isi:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Belajar JavaScript</title>
  </head>
  <body>
    <h1>Halo JavaScript</h1>

    <script>
      alert("Selamat datang di JavaScript!");
    </script>
  </body>
</html>
```

👉 Buka di browser
👉 Akan muncul **popup alert**

## 2️⃣ Perbedaan HTML, CSS, dan JavaScript

| Teknologi  | Fungsi             | Contoh            |
| ---------- | ------------------ | ----------------- |
| HTML       | Struktur konten    | Heading, paragraf |
| CSS        | Tampilan & layout  | Warna, posisi     |
| JavaScript | Interaksi & logika | Klik, validasi    |

### 🧪 Praktik 2: Peran Masing-masing

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      h1 {
        color: blue;
      }
    </style>
  </head>
  <body>
    <h1 id="judul">Halo Dunia</h1>

    <script>
      document.getElementById("judul").innerText = "Halo JavaScript!";
    </script>
  </body>
</html>
```

📌 Yang terjadi:

- HTML → menampilkan teks
- CSS → memberi warna
- JavaScript → **mengubah isi teks**

## 3️⃣ Cara Kerja JavaScript di Browser

**📘 Alur Kerja:**

1. Browser membaca HTML
2. CSS diproses
3. JavaScript dijalankan
4. JavaScript bisa:
   - Mengubah HTML
   - Mengubah CSS
   - Merespons event (klik, input)

📌 JavaScript **dieksekusi dari atas ke bawah**

### 🧪 Praktik 3: Urutan Eksekusi

```html
<script>
  console.log("Script pertama dijalankan");
</script>

<script>
  console.log("Script kedua dijalankan");
</script>
```

Buka **Inspect → Console**
👉 Perhatikan urutan tampilnya

## 4️⃣ Cara Menulis JavaScript

### 🔹 1. Inline JavaScript (Tidak Direkomendasikan)

```html
<button onclick="alert('Tombol diklik')">Klik Saya</button>
```

📌 Cocok untuk demo cepat, **tidak untuk project besar**

### 🔹 2. Internal JavaScript

```html
<script>
  alert("Ini dari internal JavaScript");
</script>
```

📌 Cocok untuk latihan & contoh sederhana

### 🔹 3. External JavaScript (Best Practice)

📁 Struktur file:

- project/
  - index.html
  - script.js

#### index.html

```html
<!DOCTYPE html>
<html>
  <body>
    <h1>External JavaScript</h1>

    <script src="script.js"></script>
  </body>
</html>
```

#### script.js

```js
alert("Ini dari file JavaScript terpisah");
```

✅ Kode lebih rapi
✅ Mudah dimaintenance
✅ Digunakan di industri

## 5️⃣ console.log()

```html
<script>
  console.log("Halo dari console");
  console.log(10 + 5);
  console.log("Belajar JavaScript itu seru");
</script>
```

👉 Buka **Inspect → Console**

### 🧪 Praktik 5: Simulasi Debugging

```html
<script>
  let nama = "Andi";
  let umur = 22;

  console.log("Nama:", nama);
  console.log("Umur:", umur);
</script>
```

## 🧠 Latihan Mandiri

1️⃣ Buat alert berisi:

```txt
"Belajar JavaScript Hari Pertama"
```

2️⃣ Tampilkan di console:

- Nama
- Umur
- Status mahasiswa / pekerja

3️⃣ Gunakan **external JavaScript**
