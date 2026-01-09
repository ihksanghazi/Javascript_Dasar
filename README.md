# 🟦 Modul 15 Fetch API (Dasar)

**🎯 Tujuan Pembelajaran**

Setelah modul ini, siswa mampu:

- Memahami apa itu **API**
- Memahami konsep **request & response**
- Mengambil data dari **API public** menggunakan `fetch()`
- Mengolah data **JSON**
- Menampilkan data ke HTML
- Memahami komunikasi **Frontend ↔ Backend**

## 1️⃣ Apa itu API?

**📘 Penjelasan**
**API (Application Programming Interface)** adalah:
Cara **frontend meminta data ke backend**

API memungkinkan:

- Website mengambil data
- Aplikasi mobile mengambil data
- Sistem saling berkomunikasi

📌 Contoh di dunia nyata:

- Ambil data user
- Ambil data produk
- Ambil data cuaca

## 2️⃣ Konsep Request & Response

**📘 Penjelasan**

Alur komunikasi API selalu seperti ini:
Frontend → Request → Backend
Frontend ← Response ← Backend

Contoh:

- Frontend: “Minta data user”
- Backend: “Ini datanya (JSON)”

📌 Frontend **tidak tahu isi database**,
Frontend **hanya tahu response dari API**.

## 3️⃣ Apa itu JSON?

**📘 Penjelasan**
**JSON (JavaScript Object Notation)** adalah format data standar API.
Contoh JSON:

```json
{
  "name": "John Doe",
  "email": "john@mail.com"
}
```

📌 JSON **mudah dibaca JavaScript**

## 4️⃣ `fetch()`

**📘 Penjelasan**
`fetch()` digunakan untuk:

- Mengirim request ke API
- Menerima response dari server

Format dasar:

```js
fetch(url)
  .then((response) => response.json())
  .then((data) => {
    // gunakan data
  });
```

📌 `fetch()` adalah **asynchronous**
➡️ Konsep ini sudah kamu pelajari di `setTimeout` & `setInterval`

## Praktik

👉 Buat file `index.html`
👉 Ketik manual HTML berikut

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Fetch API Dasar</title>
  </head>
  <body>
    <h3>Daftar User</h3>

    <!-- Tombol untuk mengambil data dari API -->
    <button id="btnLoad">Ambil Data</button>

    <!-- List untuk menampilkan data user -->
    <ul id="userList"></ul>
  </body>
</html>
```

📌 `<ul id="userList">` adalah **target hasil data API**

Kita akan menggunakan **API public (gratis)** untuk latihan:
👉 API user dummy:

```txt
https://jsonplaceholder.typicode.com/users
```

API ini mengembalikan:

- Nama user
- Email
- Alamat
- dll

👉 Sekarang Tambahkan `<script>` **di bawah HTML**:

```html
<script>
  // =====================================
  // 1. Ambil elemen dari HTML
  // =====================================
  let tombol = document.getElementById("btnLoad");
  let list = document.getElementById("userList");

  // =====================================
  // 2. Event klik tombol
  // =====================================
  tombol.addEventListener("click", function () {
    // =====================================
    // 3. Kirim request ke API menggunakan fetch
    // =====================================
    fetch("https://jsonplaceholder.typicode.com/users")
      // Response dari server diubah ke JSON
      .then(function (response) {
        return response.json();
      })

      // Data JSON siap digunakan
      .then(function (data) {
        // Kosongkan list sebelum diisi
        list.innerHTML = "";

        // =====================================
        // 4. Loop data user
        // =====================================
        data.forEach(function (user) {
          // Buat elemen <li>
          let item = document.createElement("li");

          // Isi <li> dengan nama dan email
          item.innerText = user.name + " - " + user.email;

          // Masukkan ke <ul>
          list.appendChild(item);
        });
      });
  });
</script>
```

Alur yang Terjadi

Saat tombol diklik:

1. Frontend kirim request (fetch)
2. Backend kirim response (JSON)
3. JavaScript membaca JSON
4. Data ditampilkan ke HTML

## Kenapa Harus then()?

**📘 Penjelasan**
Karena `fetch()` adalah **asynchronous**:

- JavaScript **tidak menunggu**
- `then()` digunakan untuk:
  - Menunggu response selesai
  - Baru memproses data

📌 Tanpa `then()` → data belum siap

## 🧠 Latihan Mandiri

1️⃣ Tampilkan:

- Username saja

2️⃣ Tambahkan:

- Loading text saat fetch berjalan

3️⃣ Tambahkan:

- Tombol Clear Data

4️⃣ Tantangan:

- Tampilkan data dalam format:

```txt
Nama:
Email:
```
