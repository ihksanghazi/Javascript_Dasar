# 🟦 Modul 10 Mini Project JavaScript (Ujian Akhir)

**🎯 Tujuan Pembelajaran**

Pada akhir pertemuan ini, peserta mampu:

- Menggabungkan **DOM, Function, dan Event**
- Menyelesaikan mini project mandiri
- Menulis kode JavaScript sendiri tanpa menyalin

## ✅ PROJECT 1 — TO-DO LIST

**🎯 Fitur Wajib**

- Input tugas
- Tombol tambah
- Menampilkan daftar tugas

```html
<!DOCTYPE html>
<html>
  <head>
    <title>To-do List</title>
  </head>
  <body>
    <h2>To-do List</h2>

    <input type="text" id="todoInput" placeholder="Tulis tugas" />
    <button id="addBtn">Tambah</button>

    <ul id="todoList"></ul>

    <script>
      // 1. Ambil semua elemen DOM yang dibutuhkan

      // 2. Buat function untuk:
      //    - mengambil value input
      //    - membuat elemen <li>
      //    - menambahkan <li> ke <ul>

      // 3. Tambahkan event click pada tombol
      //    - panggil function yang sudah dibuat

      // 4. Reset input setelah tugas ditambahkan
    </script>
  </body>
</html>
```

## ✅ PROJECT 2 — KALKULATOR

**🎯 Fitur Wajib**

- Input angka 1 dan angka 2
- Operasi + − × ÷
- Tampilkan hasil

```html
<!DOCTYPE html>
<html>
  <body>
    <h2>Kalkulator</h2>

    <input type="number" id="angka1" />
    <input type="number" id="angka2" />

    <button id="btnTambah">+</button>
    <button id="btnKurang">-</button>
    <button id="btnKali">×</button>
    <button id="btnBagi">÷</button>

    <p id="hasil"></p>

    <script>
      // 1. Ambil semua elemen input, tombol, dan hasil

      // 2. Buat function untuk:
      //    - tambah
      //    - kurang
      //    - kali
      //    - bagi

      // 3. Pastikan input diubah ke Number

      // 4. Tambahkan event click ke masing-masing tombol
      //    - panggil function sesuai operasi
    </script>
  </body>
</html>
```

## ✅ PROJECT 3 — GAME TEBAK ANGKA

**🎯 Fitur Wajib**

- Angka random 1–10
- Input tebakan
- Feedback benar / salah

```html
<!DOCTYPE html>
<html>
  <body>
    <h2>Game Tebak Angka</h2>

    <input type="number" id="tebakan" />
    <button id="cekBtn">Cek</button>

    <p id="hasil"></p>

    <script>
      // 1. Buat angka random antara 1 sampai 10

      // 2. Ambil input, tombol, dan elemen hasil

      // 3. Tambahkan event click pada tombol

      // 4. Di dalam event:
      //    - ambil nilai input
      //    - bandingkan dengan angka random
      //    - tampilkan hasil BENAR atau SALAH
    </script>
  </body>
</html>
```

## ✅ PROJECT 4 — FORM LOGIN DENGAN VALIDASI

**🎯 Fitur Wajib**

- Input username & password
- Validasi input kosong
- Pesan error / sukses

```html
<!DOCTYPE html>
<html>
  <body>
    <h2>Login</h2>

    <form id="loginForm">
      <input type="text" id="username" placeholder="Username" /><br /><br />
      <input type="password" id="password" placeholder="Password" /><br /><br />
      <button type="submit">Login</button>
    </form>

    <p id="info"></p>

    <script>
      // 1. Ambil form dan semua input

      // 2. Tambahkan event submit ke form

      // 3. Gunakan preventDefault agar halaman tidak reload

      // 4. Lakukan validasi:
      //    - jika ada input kosong → tampilkan pesan error
      //    - jika semua terisi → tampilkan pesan sukses
    </script>
  </body>
</html>
```

## 🧠 BONUS (Opsional)

- ⭐ Tambahkan localStorage
- ⭐ Tambahkan tombol reset
- ⭐ Tambahkan CSS
- ⭐ Pisahkan file script.js
