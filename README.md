# 🟦 Modul 5 Function (Fungsi) di JavaScript

**🎯 Tujuan Pembelajaran**
Setelah pertemuan ini, peserta mampu:

- Memahami konsep function
- Menulis function dengan berbagai cara
- Menggunakan parameter & `return`
- Membuat function reusable
- Menerapkan function pada studi kasus nyata

## 1️⃣ Apa itu Function?

**Function** adalah sekumpulan kode yang **dapat dipanggil berulang kali** untuk melakukan tugas tertentu.
📦 Analogi:

- Function = mesin
- Input = parameter
- Output = return

Tanpa function:

- Kode panjang
- Sulit dirawat
- Banyak pengulangan

**🧪 Praktik Awal (Tanpa Function)**

```html
<script>
  let panjang = 10;
  let lebar = 5;
  let luas = panjang * lebar;
  console.log(luas);

  panjang = 8;
  lebar = 4;
  luas = panjang * lebar;
  console.log(luas);
</script>
```

❌ Kode berulang

## 2️⃣ Function Declaration

**📘 Penjelasan**
Cara paling umum dan mudah dibaca.

```js
function namaFunction() {
  // kode
}
```

**🧪 Praktik 1: Function Declaration Dasar**

```html
<script>
  function sapa() {
    console.log("Halo, selamat belajar JavaScript!");
  }

  sapa();
  sapa();
</script>
```

📌 Function bisa dipanggil berkali-kali

## 3️⃣ Parameter & Return

**Parameter** → data masuk
**Return** → data keluar

```js
function hitung(a, b) {
  return a + b;
}
```

**🧪 Praktik 2: Function dengan Parameter**

```html
<script>
  function luasPersegiPanjang(panjang, lebar) {
    let luas = panjang * lebar;
    return luas;
  }

  console.log(luasPersegiPanjang(10, 5));
  console.log(luasPersegiPanjang(7, 3));
</script>
```

## 4️⃣ Function Expression

Function disimpan dalam variabel.

```js
const namaFunction = function () {
  // kode
};
```

📌 Biasanya digunakan untuk function dinamis.

**🧪 Praktik 3: Function Expression**

```html
<script>
  const sapa = function (nama) {
    console.log("Halo " + nama);
  };

  sapa("Andi");
  sapa("Siti");
</script>
```

## 5️⃣ Arrow Function

Versi singkat dari function expression (ES6).

```js
const fungsi = () => {
  // kode
};
```

**🧪 Praktik 4: Arrow Function Dasar**

```html
<script>
  const sapa = () => {
    console.log("Halo dari arrow function");
  };

  sapa();
</script>
```

**🧪 Praktik 5: Arrow Function dengan Parameter & Return**

```html
<script>
  const hitungLuas = (panjang, lebar) => {
    return panjang * lebar;
  };

  console.log(hitungLuas(6, 4));
</script>
```

**🧪 Praktik 6: Arrow Function Sederhana**

```html
<script>
  const tambah = (a, b) => a + b;

  console.log(tambah(3, 5));
</script>
```

## 6️⃣ Studi Kasus 1: Function Hitung Luas

Menggunakan function untuk menghitung berbagai bangun.

**🧪 Praktik 7: Hitung Luas Persegi & Persegi Panjang**

```html
<script>
  function luasPersegi(sisi) {
    return sisi * sisi;
  }

  function luasPersegiPanjang(panjang, lebar) {
    return panjang * lebar;
  }

  console.log("Luas Persegi:", luasPersegi(5));
  console.log("Luas Persegi Panjang:", luasPersegiPanjang(10, 4));
</script>
```

## 7️⃣ Studi Kasus 2: Function Kalkulator

Membuat kalkulator sederhana berbasis function.

**🧪 Praktik 8: Kalkulator Function**

```html
<script>
  function tambah(a, b) {
    return a + b;
  }

  function kurang(a, b) {
    return a - b;
  }

  function kali(a, b) {
    return a * b;
  }

  function bagi(a, b) {
    return a / b;
  }

  console.log("Tambah:", tambah(10, 5));
  console.log("Kurang:", kurang(10, 5));
  console.log("Kali:", kali(10, 5));
  console.log("Bagi:", bagi(10, 5));
</script>
```

## 🧠 Latihan Mandiri

1️⃣ Buat function:

- Hitung keliling persegi
- Hitung keliling persegi panjang

2️⃣ Buat kalkulator:

- Menggunakan arrow function

3️⃣ Panggil function minimal:

- 3 kali dengan nilai berbeda
