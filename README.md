# 🟦 Modul 11 DOM Lanjutan: Create Element

**🎯 Tujuan Pembelajaran**

Setelah pertemuan ini, siswa mampu:

- Membuat elemen HTML **langsung dari JavaScript**
- Melihat bagaimana **data muncul secara dinamis**
- Memahami cara kerja website modern (sebelum backend & Laravel)

⚠️ **JANGAN SKIP PRAKTIK**
Kalau kamu cuma baca tanpa mengetik, **kamu akan bingung di materi selanjutnya**.

## 1️⃣ Konsep Penting Sebelum Mulai

Sebelum JavaScript bisa bekerja, **HTML HARUS ADA TERLEBIH DAHULU**.

👉 JavaScript **tidak menciptakan halaman dari nol**
👉 JavaScript **mengambil HTML, lalu memodifikasinya**

Kalau elemen HTML tidak ada → JavaScript **tidak bisa apa-apa**

## 🧪 Praktik

👉 **Buat file baru bernama** `index.html`
👉 **Ketik kode di bawah ini PERSIS seperti ini**
👉 **Jangan di-copy–paste, ketik manual**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>DOM Lanjutan - Create Element</title>
  </head>
  <body>
    <h3>Daftar Data</h3>

    <!-- Input untuk memasukkan data -->
    <input type="text" id="inputData" placeholder="Masukkan data" />

    <!-- Tombol untuk menambahkan data -->
    <button id="btnTambah">Tambah Data</button>

    <!-- UL ini akan diisi <li> lewat JavaScript -->
    <ul id="listData"></ul>
  </body>
</html>
```

📌 **PENTING – PAHAMI INI**:

- `<ul id="listData">` adalah **TARGET**
- Semua data dari JavaScript **akan masuk ke sini**

Kalau ID ini salah → **JavaScript tidak akan jalan**

### `document.createElement()`

Sekarang kita mulai masuk ke JavaScript.
`document.createElement()` digunakan untuk:

- Membuat elemen HTML baru
- Elemen ini **BELUM tampil**
- Elemen masih **di memori JavaScript**

👉 Sekarang Tambahkan `<script>` **DI BAWAH HTML TADI**
👉 Ketik kode berikut:

```html
<script>
  // Membuat elemen <li> baru menggunakan JavaScript
  let itemBaru = document.createElement("li");

  // Cek di console: elemen sudah ada, tapi belum tampil
  console.log(itemBaru);
</script>
```

📌 SEKARANG:

1. Simpan file
2. Buka di browser
3. Tekan F12 → Console

Kalau muncul <li></li> → **BERHASIL**

### `innerText`

Elemen sudah ada, tapi masih kosong.
Sekarang kita isi **teks ke dalam elemen tersebut**.

innerText biasanya diisi dari:

- Input user
- Data hasil proses

👉 Sekarang Tambahkan kode di dalam <script> yang sama:

```html
<script>
  // Mengisi teks ke dalam elemen <li>
  itemBaru.innerText = "Contoh data dari JavaScript";

  // Cek isi elemen setelah diberi teks
  console.log(itemBaru);
</script>
```

📌 Sekarang `<li>` sudah punya isi,
❗ tapi **BELUM tampil di halaman**

### `appendChild()`

Agar elemen muncul di halaman, kita **HARUS memasukkannya ke HTML**.

Di sinilah `appendChild()` digunakan.

📌 Tanpa `appendChild()`:

- Elemen tidak akan pernah terlihat

👉 Sekarang Lanjutkan script yang sama:

```html
<script>
  // Mengambil elemen <ul> dari HTML
  let list = document.getElementById("listData");

  // Memasukkan <li> ke dalam <ul>
  list.appendChild(itemBaru);
</script>
```

📌 **SEKARANG**:

- Refresh halaman
- Lihat list muncul di layar

Kalau muncul → **SELAMAT, kamu baru membuat DOM dinamis**

## Alur Berpikir yang WAJIB DIPAHAMI

1. HTML menyediakan tempat (<ul>)
2. JavaScript membuat elemen (<li>)
3. JavaScript mengisi data
4. JavaScript menampilkan ke HTML

## Praktik Utama: Tambah Data dari Input (FINAL)

🎯 **Tujuan**

Sekarang kita gabungkan semuanya:

- Input
- Tombol
- createElement
- innerText
- appendChild

👉 Ganti seluruh `<script>` dengan kode berikut:

```html
<script>
  // Ambil elemen dari HTML
  let input = document.getElementById("inputData");
  let tombol = document.getElementById("btnTambah");
  let list = document.getElementById("listData");

  // Event ketika tombol diklik
  tombol.addEventListener("click", function () {
    // Ambil nilai dari input
    let nilai = input.value;

    // Validasi: input tidak boleh kosong
    if (nilai === "") {
      alert("Input tidak boleh kosong");
      return;
    }

    // Buat elemen <li> baru
    let item = document.createElement("li");

    // Isi <li> dengan data input
    item.innerText = nilai;

    // Masukkan <li> ke dalam <ul>
    list.appendChild(item);

    // Kosongkan kembali input
    input.value = "";
  });
</script>
```

## 🧠 Tantangan

1️⃣ Tambahkan:

- Nomor urut otomatis

2️⃣ Klik item:

- Ubah teks menjadi `(Dipilih)`

3️⃣ Tambahkan:

- Tombol reset semua data
