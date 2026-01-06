# 🟦 Modul 3 Operator & Percabangan (Logika Keputusan)

**🎯 Tujuan Pembelajaran**
Setelah pertemuan ini, peserta mampu:

- Menggunakan operator perbandingan & logika
- Membuat keputusan menggunakan percabangan
- Menerapkan logika pada studi kasus nyata
- Membuat program cek nilai dan cek usia

## 1️⃣ Operator Perbandingan

Operator perbandingan digunakan untuk **membandingkan dua nilai** dan menghasilkan **Boolean** (`true` / `false`).
| Operator | Arti | Contoh |
| -------- | ----------------- | ------------------- |
| `==` | Sama nilai | `"5" == 5` → true |
| `===` | Sama nilai & tipe | `"5" === 5` → false |
| `!=` | Tidak sama | `5 != 3` |
| `<` | Lebih kecil | `3 < 5` |
| `>` | Lebih besar | `7 > 2` |

**📌 Best Practice**: Gunakan `===` agar hasil lebih aman.

### 🧪 Praktik 1: Operator Perbandingan

```html
<script>
  console.log(5 == "5"); // true
  console.log(5 === "5"); // false
  console.log(10 != 8); // true
  console.log(3 < 7); // true
  console.log(9 > 12); // false
</script>
```

## 2️⃣ Operator Logika

Digunakan untuk **menggabungkan beberapa kondisi**.
| Operator | Arti | Contoh | | | | |
| -------- | ---- | --------------------- | ---- | ---- | - | ------------ |
| `&&` | DAN | true && false → false | | | | |
| `       |      |` | ATAU | true | | false → true |
| `!` | NOT | !true → false | | | | |

### 🧪 Praktik 2: Operator Logika

```html
<script>
  let nilai = 80;
  let kehadiran = 90;

  console.log(nilai >= 75 && kehadiran >= 80);
  console.log(nilai >= 75 || kehadiran >= 80);
  console.log(!(nilai < 75));
</script>
```

## 3️⃣ Percabangan if

`if` digunakan untuk menjalankan kode **jika kondisi bernilai true**.

```js
if (kondisi) {
  // dijalankan jika true
}
```

### 🧪 Praktik 3: if

```html
<script>
  let nilai = 85;

  if (nilai >= 75) {
    console.log("Lulus");
  }
</script>
```

## 4️⃣ Percabangan else

`else` dijalankan jika kondisi `if` bernilai false.

### 🧪 Praktik 4: if – else

```html
<script>
  let nilai = 60;

  if (nilai >= 75) {
    console.log("Lulus");
  } else {
    console.log("Tidak Lulus");
  }
</script>
```

## 5️⃣ Percabangan else if

Digunakan untuk **lebih dari dua kondisi**.

### 🧪 Praktik 5: else if

```html
<script>
  let nilai = 82;

  if (nilai >= 85) {
    console.log("Grade A");
  } else if (nilai >= 75) {
    console.log("Grade B");
  } else {
    console.log("Grade C");
  }
</script>
```

## 6️⃣ Percabangan switch

`switch` digunakan jika `banyak kondisi berdasarkan satu nilai`.

```js
switch (nilai) {
  case 1:
    break;
}
```

### 🧪 Praktik 6: switch

```html
<script>
  let hari = 3;

  switch (hari) {
    case 1:
      console.log("Senin");
      break;
    case 2:
      console.log("Selasa");
      break;
    case 3:
      console.log("Rabu");
      break;
    default:
      console.log("Hari tidak valid");
  }
</script>
```

## 7️⃣ Studi Kasus 1: Cek Nilai Lulus / Tidak Lulus

**🎯 Aturan:**

- Nilai ≥ 75 → Lulus
- Nilai < 75 → Tidak Lulus

### 🧪 Praktik 7: Program Kelulusan

```html
<script>
  let nilai = 78;

  if (nilai >= 75) {
    console.log("Status: Lulus");
  } else {
    console.log("Status: Tidak Lulus");
  }
</script>
```

## 8️⃣ Studi Kasus 2: Program Cek Usia

**🎯 Aturan:**

- Usia < 13 → Anak-anak
- Usia 13–17 → Remaja
- Usia ≥ 18 → Dewasa

### 🧪 Praktik 8: Program Cek Usia

```html
<script>
  let usia = 22;

  if (usia < 13) {
    console.log("Kategori: Anak-anak");
  } else if (usia < 18) {
    console.log("Kategori: Remaja");
  } else {
    console.log("Kategori: Dewasa");
  }
</script>
```

## 🧠 Latihan Mandiri

1️⃣ Buat program:

- Cek bilangan ganjil / genap

2️⃣ Program:

- Cek nilai huruf (A, B, C, D)

3️⃣ Program:

- Cek usia boleh membuat SIM atau tidak
