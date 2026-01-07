# 🟦 Modul 8 Form & Event Handling di JavaScript

**🎯 Tujuan Pembelajaran**

Setelah pertemuan ini, peserta mampu:

- Mengambil nilai input dari form
- Menggunakan event `submit` dan `keyup`
- Mencegah reload halaman dengan JavaScript
- Membuat validasi form sederhana
- Membangun form login dasar

## 1️⃣ Apa itu Form & Event Handling?

**📘 Penjelasan**
**Form** digunakan untuk menerima input dari user, seperti:

- Username
- Password
- Email

**Event handling** adalah cara JavaScript merespons aksi user:

- Mengetik
- Klik
- Submit form

📌 Tanpa event handling, form hanya mengirim data tanpa kontrol logika.

## 2️⃣ Mengambil Value Input

Untuk mengambil nilai dari input, gunakan properti `.value`.

```js
input.value;
```

**🧪 Praktik 1: Ambil Value Input**

```html
<!DOCTYPE html>
<html>
  <body>
    <input type="text" id="nama" placeholder="Masukkan nama" />
    <button id="btn">Tampilkan</button>

    <script>
      let inputNama = document.getElementById("nama");
      let tombol = document.getElementById("btn");

      tombol.addEventListener("click", function () {
        console.log(inputNama.value);
      });
    </script>
  </body>
</html>
```

👉 Ketik nama → klik tombol → lihat di console

## 3️⃣ Event submit

**📘 Penjelasan**

Event `submit` terjadi saat form dikirim.

📌 Secara default:

- Form akan **reload halaman**

Untuk mencegah reload:

```js
event.preventDefault();
```

**🧪 Praktik 2: Event submit Dasar**

```html
<!DOCTYPE html>
<html>
  <body>
    <form id="formLogin">
      <input type="text" id="username" placeholder="Username" />
      <button type="submit">Login</button>
    </form>

    <script>
      let form = document.getElementById("formLogin");

      form.addEventListener("submit", function (event) {
        event.preventDefault();
        console.log("Form disubmit");
      });
    </script>
  </body>
</html>
```

## 4️⃣ Event keyup

**📘 Penjelasan**

Event `keyup` dijalankan setiap kali user **melepas tombol keyboard**.

📌 Cocok untuk:

- Validasi real-time
- Menampilkan teks langsung

**🧪 Praktik 3: keyup**

```html
<!DOCTYPE html>
<html>
  <body>
    <input type="text" id="nama" placeholder="Ketik sesuatu..." />
    <p id="hasil"></p>

    <script>
      let input = document.getElementById("nama");
      let hasil = document.getElementById("hasil");

      input.addEventListener("keyup", function () {
        hasil.innerText = input.value;
      });
    </script>
  </body>
</html>
```

📌 Teks akan muncul secara realtime

## 5️⃣ Validasi Form Sederhana

**📘 Penjelasan**

Validasi digunakan untuk memastikan:

- Input tidak kosong
- Data sesuai aturan

📌 Contoh validasi dasar:

- Username tidak boleh kosong
- Password minimal 6 karakter

**🧪 Praktik 4: Validasi Input Kosong**

```html
<!DOCTYPE html>
<html>
  <body>
    <form id="form">
      <input type="text" id="username" placeholder="Username" />
      <button type="submit">Submit</button>
    </form>

    <script>
      let form = document.getElementById("form");
      let username = document.getElementById("username");

      form.addEventListener("submit", function (event) {
        event.preventDefault();

        if (username.value === "") {
          alert("Username tidak boleh kosong!");
        } else {
          alert("Form berhasil dikirim");
        }
      });
    </script>
  </body>
</html>
```

## 6️⃣ Studi Kasus 1: Form Login Sederhana

```html
<!DOCTYPE html>
<html>
  <body>
    <h3>Login</h3>

    <form id="loginForm">
      <input type="text" id="username" placeholder="Username" /><br /><br />
      <input type="password" id="password" placeholder="Password" /><br /><br />
      <button type="submit">Login</button>
    </form>

    <script>
      let form = document.getElementById("loginForm");
      let username = document.getElementById("username");
      let password = document.getElementById("password");

      form.addEventListener("submit", function (event) {
        event.preventDefault();

        if (username.value === "" || password.value === "") {
          alert("Username dan Password wajib diisi!");
        } else {
          alert("Login berhasil!");
          console.log("Username:", username.value);
          console.log("Password:", password.value);
        }
      });
    </script>
  </body>
</html>
```

## 7️⃣ Studi Kasus 2: Validasi Realtime (keyup)

```html
<!DOCTYPE html>
<html>
  <body>
    <input type="text" id="username" placeholder="Username" />
    <p id="info"></p>

    <script>
      let username = document.getElementById("username");
      let info = document.getElementById("info");

      username.addEventListener("keyup", function () {
        if (username.value === "") {
          info.innerText = "Username tidak boleh kosong";
          info.style.color = "red";
        } else {
          info.innerText = "Username valid";
          info.style.color = "green";
        }
      });
    </script>
  </body>
</html>
```

## 🧠 Latihan Mandiri

1️⃣ Buat form:

- Input email
- Validasi tidak boleh kosong

2️⃣ Tambahkan:

- Validasi password minimal 6 karakter

3️⃣ Gunakan:

- submit
- keyup
- addEventListener
