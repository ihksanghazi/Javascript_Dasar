# 🟦 Modul 12 DOM Lanjutan: Update & Delete Element

**🎯 Tujuan Pembelajaran**
Setelah pertemuan ini, siswa mampu:

- Mengubah isi elemen DOM (UPDATE)
- Menghapus elemen DOM (DELETE)
- Menggunakan event pada elemen yang dibuat lewat JavaScript
- Memahami konsep **CRUD di frontend**

## 1️⃣ Review Singkat (Agar Tidak Bingung)

Sebelumnya (Pertemuan 11), kamu sudah bisa:

- Membuat elemen `<li>` dengan `createElement()`
- Menampilkannya ke `<ul>` dengan `appendChild()`

Sekarang kita lanjutkan:
➡️ **Mengubah data**
➡️ **Menghapus data**

📌 Inilah yang disebut **CRUD di frontend**:

- Create → tambah data
- Update → ubah data
- Delete → hapus data

## 🧪 Praktik

Sebelum masuk JavaScript, **pastikan HTML berikut ADA**.
JavaScript hanya akan **mengambil & memodifikasi HTML ini**.

👉 Buat file `index.html`
👉 Gunakan struktur HTML berikut:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>DOM Update & Delete</title>
  </head>
  <body>
    <h3>Daftar Tugas</h3>

    <input type="text" id="inputData" placeholder="Masukkan tugas" />
    <button id="btnTambah">Tambah</button>

    <ul id="listData"></ul>
  </body>
</html>
```

📌 `<ul id="listData">` adalah **wadah data dinamis**
📌 Semua `<li>` akan dibuat oleh JavaScript

### Mengubah Isi Elemen (UPDATE)

Mengubah isi elemen DOM bisa dilakukan dengan:

- `innerText`
- Biasanya dipicu oleh **event klik**

📌 Contoh kasus kita:

- Klik item → status berubah jadi **“Selesai”**

👉 Tambahkan `<script>` di bawah HTML:

```html
<script>
  // Ambil elemen dari HTML
  let input = document.getElementById("inputData");
  let tombol = document.getElementById("btnTambah");
  let list = document.getElementById("listData");

  // Event tambah data
  tombol.addEventListener("click", function () {
    let nilai = input.value;

    if (nilai === "") {
      alert("Input tidak boleh kosong");
      return;
    }

    // Buat elemen <li>
    let item = document.createElement("li");
    item.innerText = nilai;

    // EVENT UPDATE:
    // Saat item diklik, ubah teksnya
    item.addEventListener("click", function () {
      item.innerText = item.innerText + " (Selesai)";
    });

    list.appendChild(item);
    input.value = "";
  });
</script>
```

📌 Sekarang COBA:

- Tambah item
- Klik item → teks berubah

**➡️ Inilah UPDATE di frontend**

### Menghapus Elemen (DELETE)

Untuk menghapus elemen DOM, bisa gunakan:

```js
element.remove();
```

📌 Biasanya dipicu oleh:

- Tombol hapus
- Ikon delete
- Event tertentu

Contoh Kasus kita :

- Setiap item punya tombol **Hapus**
- Saat diklik → item **hilang dari halaman**

👉 GANTI `<script>` dengan versi lengkap berikut:

```html
<script>
  let input = document.getElementById("inputData");
  let tombol = document.getElementById("btnTambah");
  let list = document.getElementById("listData");

  tombol.addEventListener("click", function () {
    let nilai = input.value;

    if (nilai === "") {
      alert("Input tidak boleh kosong");
      return;
    }

    // =========================
    // CREATE
    // =========================
    let item = document.createElement("li");
    item.innerText = nilai;

    // =========================
    // UPDATE (klik item)
    // =========================
    item.addEventListener("click", function () {
      item.innerText = nilai + " (Selesai)";
    });

    // =========================
    // DELETE (tombol hapus)
    // =========================
    let btnHapus = document.createElement("button");
    btnHapus.innerText = "Hapus";

    btnHapus.addEventListener("click", function () {
      item.remove();
    });

    // Masukkan tombol hapus ke dalam item
    item.appendChild(btnHapus);

    // Masukkan item ke list
    list.appendChild(item);

    input.value = "";
  });
</script>
```

📌 COBA SEKARANG:

- Tambah data
- Klik item → status berubah
- Klik tombol hapus → item hilang

## 🧠 Latihan Mandiri

1️⃣ Tambahkan:

- Konfirmasi sebelum hapus (`confirm()`)

2️⃣ Jika item sudah “Selesai”:

- Tidak boleh diubah lagi

3️⃣ Tambahkan:

- Tombol “Reset Semua”
