# 🟦 Modul 13 Asynchronous JavaScript: `setTimeout`

**🎯 Tujuan Pembelajaran**
Setelah pertemuan ini, siswa mampu:

- Memahami perbedaan synchronous vs asynchronous
- Mengetahui kenapa ada kode yang tidak berjalan langsung
- Menggunakan setTimeout() untuk memberi delay
- Memahami konsep menunggu respon server

**⚠️ Penting:**
Kalau kamu tidak paham async, kamu **akan bingung** saat:

- Fetch API
- Backend
- Laravel
- Loading data

## 1️⃣ Apa itu Synchronous vs Asynchronous?

### 🔹 Synchronous (Berurutan)

Kode dijalankan **satu per satu**, harus menunggu baris sebelumnya selesai.

Contoh logika:

1. Jalankan baris 1
2. Selesai
3. Jalankan baris 2

📌 Cepat dipahami, tapi **tidak cocok** untuk:

- Ambil data server
- Proses berat
- Delay waktu

### 🔹 Asynchronous (Tidak Menunggu)

Kode **tidak menunggu proses lama selesai**.
Contoh Logika :

1. Jalankan proses A (lama)
2. Lanjutkan proses lain
3. Nanti saat A selesai → baru diproses

📌 Inilah cara kerja:

- Website modern
- API
- Backend
- Laravel

## 2️⃣ Kenapa Perlu Asynchronous?

**📘 Penjelasan**
Bayangkan:

- User klik tombol
- Website ambil data dari server
- Server butuh waktu 2–3 detik

❓ Kalau website **menunggu tanpa async**:

- Halaman freeze
- User mengira website error

✅ Solusi:

- Tampilkan **loading**, lalu update data saat siap

## 3️⃣ `setTimeout()`

**📘 Penjelasan**
`setTimeout()` digunakan untuk:

- Menjalankan kode **setelah waktu tertentu**
- Memberi **delay eksekusi**

Format dasar:

```js
setTimeout(function () {
  // kode dijalankan setelah delay
}, waktu_dalam_milidetik);
```

📌 1 detik = **1000 ms**

## 🧪 Praktik

👉 Buat file index.html
👉 Ketik kode berikut manual

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Asynchronous JavaScript - setTimeout</title>
  </head>
  <body>
    <h3>Status</h3>

    <!-- Teks ini akan diubah oleh JavaScript -->
    <p id="statusText"></p>
  </body>
</html>
```

📌 `<p id="statusText">` adalah **target** yang akan diubah nanti.

👉 Sekarang Tambahkan `<script>` di bawah HTML:

```html
<script>
  // Mengambil elemen <p> dari HTML
  let status = document.getElementById("statusText");

  // Menampilkan teks awal
  status.innerText = "Loading...";
</script>
```

📌 **COBA SEKARANG**:

- Buka di browser
- Teks “Loading…” muncul

👉 Lanjutkan script yang sama:

```html
<script>
  let status = document.getElementById("statusText");

  // Teks awal
  status.innerText = "Loading...";

  // Menjalankan kode setelah 3 detik
  setTimeout(function () {
    // Kode di dalam sini TIDAK dijalankan langsung
    status.innerText = "Data berhasil dimuat";
  }, 3000); // 3000 ms = 3 detik
</script>
```

📌 **COBA SEKARANG**:

1. Refresh halaman
2. Perhatikan:
   - Awalnya: Loading…
   - Setelah 3 detik: Data berhasil dimuat

➡️ **Inilah asynchronous JavaScript**

## 7️⃣ Penjelasan Alur

Urutan yang terjadi **BUKAN** ini:

- Loading → tunggu → tampil

Tapi ini:

1. Loading ditampilkan
2. setTimeout disiapkan
3. JavaScript lanjut jalan
4. Setelah 3 detik → callback dijalankan

📌 **Callback** = function yang dijalankan belakangan

## 8️⃣ Simulasi Dunia Backend

**📘 Penanaman Konsep Backend**

- Menunggu respon server butuh waktu

Simulasi:

- Loading… → request ke server
- 3 detik → server kirim response
- Data berhasil dimuat → response ditampilkan

📌 Inilah yang akan kamu temui di:

- Fetch API
- AJAX
- Laravel Controller
- API

## 🧠 Latihan Mandiri

1️⃣ Ubah:

- Delay menjadi 5 detik

2️⃣ Ubah teks:

- “Mengambil data…”
- “Data siap digunakan”

3️⃣ Tambahkan:

- Tombol “Mulai Loading”
  (setTimeout hanya berjalan saat tombol diklik)
