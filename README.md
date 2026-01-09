# 🟦 Modul 14 Asynchronous JavaScript: `setInterval`

**🎯 Tujuan Pembelajaran**
Setelah modul ini, siswa mampu:

- Memahami kode yang **berjalan berulang berbasis waktu**
- Menggunakan `setInterval()` untuk membuat timer
- Menghentikan proses dengan `clearInterval()`
- Memahami konsep **proses background & scheduler** (fondasi backend)

**⚠️ Catatan penting:**
Kalau kamu paham setInterval, kamu akan **lebih siap** menghadapi:

- Proses background di backend
- Job scheduler
- Queue & cron job di Laravel

## 1️⃣ Apa itu `setInterval`?

📘 **Penjelasan**
`setInterval()` digunakan untuk:

- Menjalankan kode **berulang-ulang**
- Dengan **jarak waktu tertentu**

Berbeda dengan:

- `setTimeout()` → **jalan satu kali**
- `setInterval()` → **jalan terus-menerus**

Format dasar:

```js
setInterval(function () {
  // kode yang diulang
}, waktu_dalam_milidetik);
```

📌 1 detik = 1000 milidetik

## 2️⃣ Kapan setInterval Digunakan?

**📘 Penjelasan**
Contoh penggunaan di dunia nyata:

- Timer
- Jam digital
- Counter
- Auto refresh data
- Background process

## 🧪 Praktik

👉 Buat file `index.html` dan ketik manual kode berikut

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Asynchronous JavaScript - setInterval</title>
  </head>
  <body>
    <h3>Timer</h3>

    <!-- Angka timer akan ditampilkan di sini -->
    <p id="timer">0</p>

    <!-- Tombol untuk menghentikan timer -->
    <button id="stopBtn">Stop Timer</button>
  </body>
</html>
```

📌 `<p id="timer">` adalah **tempat counter ditampilkan**
📌 Tombol **Stop Timer** akan dipakai untuk menghentikan proses

👉 Tambahkan `<script>` **di bawah HTML**:

```html
<script>
  // ================================
  // 1. Mengambil elemen dari HTML
  // ================================
  let timerText = document.getElementById("timer");

  // ================================
  // 2. Membuat variabel counter
  // ================================
  let counter = 0;

  // ================================
  // 3. Menjalankan setInterval
  // ================================
  let interval = setInterval(function () {
    // Counter bertambah 1 setiap 1 detik
    counter++;

    // Menampilkan counter ke HTML
    timerText.innerText = counter;
  }, 1000); // 1000 ms = 1 detik
</script>
```

📌 COBA SEKARANG:

1. Simpan file
2. Buka di browser
3. Angka akan bertambah setiap detik

➡️ **Ini adalah proses asynchronous berulang**

## Menghentikan Proses: `clearInterval()`

`setInterval()` akan berjalan **selamanya** jika tidak dihentikan.

Untuk menghentikannya, gunakan:

```js
clearInterval(intervalID);
```

📌 `intervalID` adalah hasil dari `setInterval()`

## Praktik

👉 Lengkapi script menjadi seperti ini:

```html
<script>
  let timerText = document.getElementById("timer");
  let stopBtn = document.getElementById("stopBtn");

  let counter = 0;

  // Menyimpan ID interval
  let interval = setInterval(function () {
    counter++;
    timerText.innerText = counter;
  }, 1000);

  // Event klik tombol Stop
  stopBtn.addEventListener("click", function () {
    // Menghentikan proses setInterval
    clearInterval(interval);
  });
</script>
```

📌 COBA SEKARANG:

- Timer jalan
- Klik **Stop Timer**
- Angka berhenti bertambah

➡️ **Inilah kontrol proses async**

## Alur Berpikir

1. setInterval disiapkan
2. JavaScript tetap bisa menjalankan kode lain
3. Setiap 1 detik → callback dijalankan
4. clearInterval → proses dihentikan

📌 JavaScript **tidak menunggu**, tapi **menjadwalkan**

## 🧠 Latihan Mandiri

1️⃣ Ubah:

- Timer mulai dari 10

2️⃣ Tambahkan:

- Tombol **Start Timer**

3️⃣ Tambahkan:

- Reset timer ke 0

4️⃣ Tantangan:

- Timer berhenti otomatis saat mencapai angka tertentu
