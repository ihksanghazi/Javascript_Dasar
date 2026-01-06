# 🟦 Pertemuan 2 Variabel & Tipe Data JavaScript

**🎯 Tujuan Pembelajaran**

Setelah pertemuan ini, peserta mampu:

- Memahami konsep penyimpanan data di JavaScript
- Menggunakan `var`, `let`, dan `const` dengan benar
- Mengenali tipe data dasar
- Melakukan operasi matematika
- Menampilkan data ke console

## 1️⃣ Apa itu Variabel?

**Variabel** adalah tempat untuk menyimpan data agar bisa digunakan kembali.
📦 Analogi:
Variabel = kotak
Nilai = isi kotak

```js
let nama = "Budi";
```

- `nama` → nama variabel
- `"Budi"` → nilai yang disimpan

### 🧪 Praktik 1: Variabel Pertama

```html
<script>
  let nama = "Andi";
  let umur = 22;

  console.log(nama);
  console.log(umur);
</script>
```

👉 Buka **Inspect → Console**

## 2️⃣ var, let, dan const

**📘 Perbedaan Utama**
| Keyword | Bisa diubah | Scope | Direkomendasikan |
| ------- | ----------- | -------- | ---------------- |
| `var` | ✅ | function | ❌ |
| `let` | ✅ | block | ✅ |
| `const` | ❌ | block | ✅ |

**📌 Best Practice:**

- Gunakan `let` jika nilai bisa berubah
- Gunakan `const` jika nilai tetap

### 🧪 Praktik 2: let vs const

```html
<script>
  let umur = 22;
  umur = 23; // boleh

  const tahunLahir = 2003;
  // tahunLahir = 2004; ❌ error

  console.log(umur);
  console.log(tahunLahir);
</script>
```

👉 Coba uncomment baris error dan lihat hasilnya

## 3️⃣ Tipe Data di JavaScript

### 🔹 A. String

String digunakan untuk **teks** dan ditulis dengan:

- `" "`
- `' '`

```js
let nama = "Siti";
```

#### 🧪 Praktik 3: String

```html
<script>
  let nama = "Siti";
  let jurusan = "Informatika";

  console.log("Nama:", nama);
  console.log("Jurusan:", jurusan);
</script>
```

### 🔹 B. Number

Number digunakan untuk:

- Bilangan bulat
- Bilangan desimal

```js
let nilai = 90;
let ipk = 3.75;
```

#### 🧪 Praktik 4: Number

```html
<script>
  let a = 10;
  let b = 5;

  console.log(a + b);
  console.log(a - b);
  console.log(a * b);
  console.log(a / b);
</script>
```

### 🔹 C. Boolean

Boolean hanya punya **dua nilai**:

- `true`
- `false`

Biasanya digunakan untuk `logika & kondisi`

#### 🧪 Praktik 5: Boolean

```html
<script>
  let sudahLogin = true;
  let punyaAkses = false;

  console.log(sudahLogin);
  console.log(punyaAkses);
</script>
```

### 🔹 D. Null & Undefined

| Tipe        | Arti                          |
| ----------- | ----------------------------- |
| `undefined` | Variabel ada tapi belum diisi |
| `null`      | Sengaja dikosongkan           |

#### 🧪 Praktik 6: Null & Undefined

```html
<script>
  let alamat;
  let pekerjaan = null;

  console.log(alamat); // undefined
  console.log(pekerjaan); // null
</script>
```

## 4️⃣ Operator Dasar

Operator digunakan untuk **mengolah data**
| Operator | Fungsi |
| -------- | ------ |
| `+` | Tambah |
| `-` | Kurang |
| `*` | Kali |
| `/` | Bagi |

### 🧪 Praktik 7: Operator

```html
<script>
  let x = 20;
  let y = 4;

  console.log("Tambah:", x + y);
  console.log("Kurang:", x - y);
  console.log("Kali:", x * y);
  console.log("Bagi:", x / y);
</script>
```

## 5️⃣ Mini Project: Kalkulator Sederhana

- Menggunakan variabel
- Menggunakan operator
- Menampilkan hasil ke console

### 🧪 Praktik 8: Kalkulator Dasar

```html
<script>
  let angka1 = 10;
  let angka2 = 5;

  let tambah = angka1 + angka2;
  let kurang = angka1 - angka2;
  let kali = angka1 * angka2;
  let bagi = angka1 / angka2;

  console.log("Angka 1:", angka1);
  console.log("Angka 2:", angka2);
  console.log("Hasil Tambah:", tambah);
  console.log("Hasil Kurang:", kurang);
  console.log("Hasil Kali:", kali);
  console.log("Hasil Bagi:", bagi);
</script>
```

## 🧠 Latihan Mandiri

1️⃣ Buat variabel:

- Nama
- Umur
- Status (true / false)

2️⃣ Hitung:

- Luas persegi panjang
- Keliling persegi panjang

3️⃣ Tampilkan semua hasil ke **console**
