# 🟦 Modul 16 Asynchronous JavaScript: `async / await`

**🎯 Tujuan Pembelajaran**
Setelah modul ini, siswa mampu:

- Memahami apa itu `async` dan `await`
- Menyederhanakan kode asynchronous
- Menggunakan `fetch` tanpa `.then()` berantai

## 1️⃣ Masalah pada `fetch()` dengan `then()`

**📘 Penjelasan**
Kode fetch dengan `then()` biasanya seperti ini:

```js
fetch(url)
  .then((response) => response.json())
  .then((data) => {
    // proses data
  });
```

Masalah untuk pemula:

- Terlalu banyak `.then()`
- Sulit dibaca
- Sulit debug
- Tidak natural seperti kode biasa

📌 Solusinya adalah `async / await`

## 2️⃣ Apa itu `async / await`?

📘 Penjelasan

- `async` → menandai function **asynchronous**
- `await` → menyuruh JavaScript **menunggu hasil async**

📌 Dengan `async / await`:

- Kode async terlihat seperti **kode biasa**
- Tidak perlu **.then()** panjang

## 3️⃣ Perbandingan: then() vs async/await

**📘 Perbandingan Konsep**
❌ **Dengan** `then()`

```js
fetch(url)
  .then((res) => res.json())
  .then((data) => {
    console.log(data);
  });
```

✅ **Dengan** `async / await`

```js
async function ambilData() {
  let res = await fetch(url);
  let data = await res.json();
  console.log(data);
}
```

📌 Lebih:

- Ringkas
- Mudah dibaca
- Mudah diajarkan

## 4️⃣ Aturan WAJIB `async / await`

**📘 Penjelasan**

❗ `await` **HANYA boleh dipakai di dalam function async**

❌ SALAH:

```js
await fetch(url);
```

✅ BENAR:

```js
async function ambilData() {
  await fetch(url);
}
```

## Praktik

👉 Gunakan kembali `index.html` dari Modul 15:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Fetch API - Async Await</title>
  </head>
  <body>
    <h3>Daftar User</h3>

    <button id="btnLoad">Ambil Data</button>

    <ul id="userList"></ul>
  </body>
</html>
```

👉 Tambahkan `<script>` di bawah HTML:

```html
<script>
  // ===============================
  // 1. Ambil elemen dari HTML
  // ===============================
  let tombol = document.getElementById("btnLoad");
  let list = document.getElementById("userList");

  // ===============================
  // 2. Function async ambil data
  // ===============================
  async function ambilUser() {
    // Tampilkan loading
    list.innerHTML = "<li>Loading...</li>";

    // Kirim request ke API
    let response = await fetch("https://jsonplaceholder.typicode.com/users");

    // Ubah response ke JSON
    let data = await response.json();

    // Kosongkan list
    list.innerHTML = "";

    // Tampilkan data ke HTML
    data.forEach(function (user) {
      let item = document.createElement("li");
      item.innerText = user.name + " - " + user.email;
      list.appendChild(item);
    });
  }

  // ===============================
  // 3. Event klik tombol
  // ===============================
  tombol.addEventListener("click", ambilUser);
</script>
```

## Alur Berpikir Async Await (WAJIB PAHAM)

Saat tombol diklik:

1. Function async dipanggil
2. fetch() dijalankan
3. await → tunggu response
4. response.json()
5. await → tunggu data siap
6. Data ditampilkan

📌 JavaScript **tidak freeze**, hanya **menunggu di function itu saja**

## Error Handling (Pengenalan Singkat)

**📘 Penjelasan**

Async/await bisa dikombinasikan dengan `try...catch`

```js
try {
  // kode async
} catch (error) {
  // jika error
}
```

Tambahkan try-catch (Opsional)

```js
async function ambilUser() {
  try {
    let response = await fetch("https://jsonplaceholder.typicode.com/users");
    let data = await response.json();
    console.log(data);
  } catch (error) {
    console.log("Terjadi error:", error);
  }
}
```

## 🧠 Latihan Mandiri (WAJIB)

1️⃣ Tampilkan hanya:

- Nama user saja

2️⃣ Tambahkan:

- Tombol **Clear Data**

3️⃣ Tambahkan:

- Loading + Error message

4️⃣ Tantangan:

- Gunakan `try...catch`
