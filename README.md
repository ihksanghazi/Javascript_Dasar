# 🟦 Modul 6 Array & Object di JavaScript

**🎯 Tujuan Pembelajaran**

Setelah pertemuan ini, peserta mampu:

- Mengelola banyak data menggunakan array
- Mengakses dan memanipulasi data array
- Menggunakan method array umum
- Menyimpan data kompleks menggunakan object
- Menerapkan array & object pada studi kasus nyata

## 1️⃣ Apa itu Array?

**Array** adalah tipe data untuk **menyimpan banyak nilai dalam satu variabel**.

```js
let nama = ["Andi", "Budi", "Siti"];
```

📌 Cocok untuk:

- Daftar siswa
- List produk
- Kumpulan nilai

**🧪 Praktik 1: Membuat Array**

```html
<script>
  let siswa = ["Andi", "Budi", "Siti"];

  console.log(siswa);
</script>
```

## 2️⃣ Index Array

Array menggunakan **index** (dimulai dari 0).

```txt
["Andi", "Budi", "Siti"]
   0       1        2
```

**🧪 Praktik 2: Mengakses Index Array**

```html
<script>
  let siswa = ["Andi", "Budi", "Siti"];

  console.log(siswa[0]);
  console.log(siswa[1]);
  console.log(siswa[2]);
</script>
```

**🧪 Praktik 3: Mengubah Data Array**

```html
<script>
  let siswa = ["Andi", "Budi", "Siti"];

  siswa[1] = "Rina";

  console.log(siswa);
</script>
```

## 3️⃣ Method Array Dasar

### 🔹 A. push()

Menambahkan data ke **akhir array**.

**🧪 Praktik 4: push()**

```html
<script>
  let siswa = ["Andi", "Budi"];

  siswa.push("Siti");

  console.log(siswa);
</script>
```

### 🔹 B. pop()

Menghapus data **terakhir** dari array.

**🧪 Praktik 5: pop()**

```html
<script>
  let siswa = ["Andi", "Budi", "Siti"];

  siswa.pop();

  console.log(siswa);
</script>
```

### 🔹 C. length

Mengetahui **jumlah data** dalam array.

**🧪 Praktik 6: length**

```html
<script>
  let siswa = ["Andi", "Budi", "Siti"];

  console.log("Jumlah siswa:", siswa.length);
</script>
```

## 4️⃣ Looping Array: forEach & map

### 🔹 A. forEach()

Digunakan untuk **menampilkan atau memproses setiap data**.

**🧪 Praktik 7: forEach()**

```html
<script>
  let siswa = ["Andi", "Budi", "Siti"];

  siswa.forEach(function (nama, index) {
    console.log(index + 1 + ". " + nama);
  });
</script>
```

### 🔹 B. map()

Digunakan untuk **membuat array baru** dari array lama.

**🧪 Praktik 8: map()**

```html
<script>
  let angka = [1, 2, 3, 4];

  let kuadrat = angka.map(function (nilai) {
    return nilai * nilai;
  });

  console.log(kuadrat);
</script>
```

## 5️⃣ Studi Kasus 1: Daftar Nama Siswa

Mengelola dan menampilkan data siswa.

**🧪 Praktik 9: Daftar Siswa**

```html
<script>
  let siswa = ["Andi", "Budi", "Siti"];

  siswa.push("Rina");

  siswa.forEach(function (nama, index) {
    console.log(index + 1 + ". " + nama);
  });

  console.log("Total siswa:", siswa.length);
</script>
```

## 6️⃣ Apa itu Object?

**Object** digunakan untuk menyimpan data dengan **key dan value**.

```js
let produk = {
  nama: "Laptop",
  harga: 8000000,
};
```

📌 Cocok untuk data nyata:

- Produk
- User
- Profil

**🧪 Praktik 10: Object Dasar**

```html
<script>
  let produk = {
    nama: "Laptop",
    harga: 8000000,
    stok: 5,
  };

  console.log(produk);
</script>
```

## 7️⃣ Mengakses & Mengubah Object

**🧪 Praktik 11: Akses Object**

```html
<script>
  let produk = {
    nama: "Laptop",
    harga: 8000000,
    stok: 5,
  };

  console.log(produk.nama);
  console.log(produk.harga);
</script>
```

**🧪 Praktik 12: Ubah Object**

```html
<script>
  let produk = {
    nama: "Laptop",
    harga: 8000000,
    stok: 5,
  };

  produk.stok = 10;

  console.log(produk);
</script>
```

## 8️⃣ Studi Kasus 2: Data Produk (Object)

Menyimpan dan menampilkan data produk.

**🧪 Praktik 13: Data Produk**

```html
<script>
  let produk = {
    nama: "Smartphone",
    harga: 3000000,
    stok: 20,
    tersedia: true,
  };

  console.log("Nama Produk:", produk.nama);
  console.log("Harga:", produk.harga);
  console.log("Stok:", produk.stok);
  console.log("Tersedia:", produk.tersedia);
</script>
```

## 🧠 Latihan Mandiri (Wajib)

1️⃣ Buat array:

- Daftar 5 hobi

2️⃣ Tambahkan & hapus data array

3️⃣ Buat object:

- Data diri (nama, umur, pekerjaan)

4️⃣ Tampilkan semua data ke console
