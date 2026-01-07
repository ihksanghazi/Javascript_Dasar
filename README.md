# 🟦 Modul 9 JavaScript & Web Storage (localStorage)

**🎯 Tujuan Pembelajaran**

Setelah pertemuan ini, peserta mampu:

- Memahami konsep penyimpanan data di browser
- Menggunakan `localStorage`
- Menggunakan `setItem`, `getItem`, `removeItem`
- Memahami dan menggunakan JSON
- Membuat fitur simpan data sederhana
- Membangun to-do list berbasis localStorage

## 1️⃣ Apa itu Web Storage?

**Web Storage** adalah fitur browser untuk **menyimpan data di sisi client (browser)**.

📌 Data akan:

- Tetap tersimpan meskipun browser direfresh
- Hilang jika dihapus manual atau lewat kode

Jenis Web Storage:

- `localStorage` → data **tersimpan permanen**
- `sessionStorage` → data hilang saat tab ditutup

➡️ Di pertemuan ini kita fokus ke **localStorage**

## 2️⃣ Mengenal localStorage

`localStorage` menyimpan data dalam bentuk **key – value** (string).

```js
localStorage.setItem("key", "value");
```

**🧪 Praktik 1: Simpan Data ke localStorage**

```html
<script>
  localStorage.setItem("nama", "Andi");
</script>
```

👉 Buka **Inspect → Application → Local Storage**

## 3️⃣ setItem() & getItem()

- `setItem(key, value)` → menyimpan data
- `getItem(key)` → mengambil data

**🧪 Praktik 2: Ambil Data dari localStorage**

```html
<script>
  localStorage.setItem("nama", "Siti");

  let nama = localStorage.getItem("nama");
  console.log(nama);
</script>
```

📌 Refresh halaman → data masih ada

## 4️⃣ removeItem()

Digunakan untuk **menghapus data tertentu**.

```js
localStorage.removeItem("key");
```

**🧪 Praktik 3: Hapus Data**

```html
<script>
  localStorage.removeItem("nama");
</script>
```

## 5️⃣ Mengapa Perlu JSON?

`localStorage` **hanya bisa menyimpan string**.

❌ Tidak bisa langsung simpan:

- Array
- Object

Solusinya → **JSON**

## 6️⃣ JSON.stringify() & JSON.parse()

| Fungsi             | Kegunaan        |
| ------------------ | --------------- |
| `JSON.stringify()` | Object → String |
| `JSON.parse()`     | String → Object |

**🧪 Praktik 4: JSON.stringify()**

```html
<script>
  let user = {
    nama: "Budi",
    umur: 22,
  };

  localStorage.setItem("user", JSON.stringify(user));
</script>
```

**🧪 Praktik 5: JSON.parse()**

```html
<script>
  let dataUser = JSON.parse(localStorage.getItem("user"));
  console.log(dataUser.nama);
  console.log(dataUser.umur);
</script>
```

## 7️⃣ Studi Kasus 1: Simpan Nama User

```html
<!DOCTYPE html>
<html>
  <body>
    <input type="text" id="nama" placeholder="Masukkan nama" />
    <button id="simpan">Simpan</button>
    <p id="hasil"></p>

    <script>
      let inputNama = document.getElementById("nama");
      let tombol = document.getElementById("simpan");
      let hasil = document.getElementById("hasil");

      // tampilkan data jika ada
      let namaTersimpan = localStorage.getItem("nama");
      if (namaTersimpan) {
        hasil.innerText = "Halo, " + namaTersimpan;
      }

      tombol.addEventListener("click", function () {
        localStorage.setItem("nama", inputNama.value);
        hasil.innerText = "Halo, " + inputNama.value;
      });
    </script>
  </body>
</html>
```

📌 Refresh halaman → nama tetap muncul

## 8️⃣ Studi Kasus 2: To-do List Sederhana

```html
<!DOCTYPE html>
<html>
  <body>
    <h3>To-do List</h3>

    <input type="text" id="todoInput" placeholder="Tambah tugas" />
    <button id="addBtn">Tambah</button>

    <ul id="todoList"></ul>

    <script>
      let input = document.getElementById("todoInput");
      let tombol = document.getElementById("addBtn");
      let list = document.getElementById("todoList");

      let todos = JSON.parse(localStorage.getItem("todos")) || [];

      function renderTodo() {
        list.innerHTML = "";
        todos.forEach(function (todo, index) {
          let li = document.createElement("li");
          li.innerText = todo;
          list.appendChild(li);
        });
      }

      renderTodo();

      tombol.addEventListener("click", function () {
        if (input.value !== "") {
          todos.push(input.value);
          localStorage.setItem("todos", JSON.stringify(todos));
          input.value = "";
          renderTodo();
        }
      });
    </script>
  </body>
</html>
```

📌 Tutup & buka ulang browser → data tetap ada

## 🧠 Latihan Mandiri

1️⃣ Simpan:

- Email user ke localStorage

2️⃣ Buat:

- Tombol hapus semua data (`localStorage.clear()`)

3️⃣ Kembangkan:

- To-do list dengan tombol hapus per item
