# 🟦 Modul 7 DOM (Document Object Model)

**🎯 Tujuan Pembelajaran**

Setelah pertemuan ini, peserta mampu:

- Memahami konsep DOM
- Mengambil elemen HTML menggunakan JavaScript
- Mengubah teks dan style HTML
- Menggunakan event untuk interaksi user
- Membuat tombol interaktif

## 1️⃣ Apa itu DOM?

**DOM (Document Object Model)** adalah representasi **struktur HTML dalam bentuk objek** yang bisa diakses dan dimanipulasi oleh JavaScript.

📌 Dengan DOM, JavaScript bisa:

- Mengubah teks
- Mengubah warna
- Menambah / menghapus elemen
- Merespon event (klik, input)

**🧪 Praktik Awal: HTML Tanpa JavaScript**

```html
<!DOCTYPE html>
<html>
  <body>
    <h1 id="judul">Halo Dunia</h1>
  </body>
</html>
```

📌 Teks masih statis

## 2️⃣ document.getElementById()

Digunakan untuk mengambil **satu elemen berdasarkan** `id`.

```js
document.getElementById("id");
```

**🧪 Praktik 1: Ambil Elemen dengan ID**

```html
<!DOCTYPE html>
<html>
  <body>
    <h1 id="judul">Belajar DOM</h1>

    <script>
      let elemen = document.getElementById("judul");
      console.log(elemen);
    </script>
  </body>
</html>
```

## 3️⃣ querySelector()

Digunakan untuk mengambil elemen menggunakan **selector CSS** (`id`, `class`, `tag`).

```js
document.querySelector("selector");
```

**🧪 Praktik 2: querySelector**

```html
<!DOCTYPE html>
<html>
  <body>
    <p class="teks">Ini paragraf</p>

    <script>
      let paragraf = document.querySelector(".teks");
      console.log(paragraf);
    </script>
  </body>
</html>
```

## 4️⃣ Mengubah Text HTML

Beberapa properti penting:

- `innerText`
- `innerHTML`

**🧪 Praktik 3: Ubah Teks**

```html
<!DOCTYPE html>
<html>
  <body>
    <h2 id="judul">Teks Lama</h2>

    <script>
      let judul = document.getElementById("judul");
      judul.innerText = "Teks Baru dari JavaScript";
    </script>
  </body>
</html>
```

## 5️⃣ Mengubah Style HTML

JavaScript bisa mengubah CSS secara langsung melalui `.style`.

**🧪 Praktik 4: Ubah Warna & Ukuran**

```html
<!DOCTYPE html>
<html>
  <body>
    <h2 id="judul">Belajar Style DOM</h2>

    <script>
      let judul = document.getElementById("judul");

      judul.style.color = "blue";
      judul.style.fontSize = "30px";
    </script>
  </body>
</html>
```

## 6️⃣ Event: onclick

Event adalah **aksi yang dilakukan user** (klik, hover, input).
`onclick` dijalankan saat elemen diklik.

**🧪 Praktik 5: onclick**

```html
<!DOCTYPE html>
<html>
  <body>
    <button onclick="ubahTeks()">Klik Saya</button>
    <p id="teks">Teks Awal</p>

    <script>
      function ubahTeks() {
        document.getElementById("teks").innerText = "Teks Berubah!";
      }
    </script>
  </body>
</html>
```

## 7️⃣ Event: addEventListener()

Cara **lebih rapi dan profesional** untuk menangani event.

```js
element.addEventListener("event", function)
```

**🧪 Praktik 6: addEventListener**

```html
<!DOCTYPE html>
<html>
  <body>
    <button id="btn">Klik Saya</button>
    <p id="teks">Belum diklik</p>

    <script>
      let tombol = document.getElementById("btn");
      let teks = document.getElementById("teks");

      tombol.addEventListener("click", function () {
        teks.innerText = "Sudah diklik!";
      });
    </script>
  </body>
</html>
```

## 8️⃣ Studi Kasus 1: Tombol Ubah Teks

```html
<!DOCTYPE html>
<html>
  <body>
    <h3 id="judul">Teks Awal</h3>
    <button id="ubah">Ubah Teks</button>

    <script>
      let judul = document.getElementById("judul");
      let tombol = document.getElementById("ubah");

      tombol.addEventListener("click", function () {
        judul.innerText = "Teks Berhasil Diubah!";
      });
    </script>
  </body>
</html>
```

## 9️⃣ Studi Kasus 2: Tombol Ganti Warna

```html
<!DOCTYPE html>
<html>
  <body>
    <h3 id="judul">Ganti Warna Saya</h3>
    <button id="merah">Merah</button>
    <button id="biru">Biru</button>

    <script>
      let judul = document.getElementById("judul");

      document.getElementById("merah").addEventListener("click", function () {
        judul.style.color = "red";
      });

      document.getElementById("biru").addEventListener("click", function () {
        judul.style.color = "blue";
      });
    </script>
  </body>
</html>
```

## 🧠 Latihan Mandiri (Wajib)

1️⃣ Buat:

- Tombol ubah ukuran teks

2️⃣ Buat:

- Tombol sembunyikan & tampilkan teks

3️⃣ Gunakan:

- addEventListener (wajib)
