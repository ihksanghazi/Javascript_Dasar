# 🟦 Modul 4 Perulangan (Looping) di JavaScript

🎯 **Tujuan Pembelajaran**

Setelah pertemuan ini, peserta mampu:

- Memahami konsep perulangan
- Menggunakan `for`, `while`, dan `do while`
- Mengontrol perulangan dengan `break` dan `continue`
- Menerapkan looping pada studi kasus nyata

## 1️⃣ Apa itu Looping?

**Looping (perulangan)** adalah cara untuk **menjalankan kode berulang kali** tanpa menulis kode yang sama berkali-kali.

📌 Contoh kebutuhan looping:

- Menampilkan angka 1–100
- Mengolah data banyak (nilai mahasiswa, daftar produk)
- Membuat tabel perkalian

### 🧪 Praktik Awal (Tanpa Looping)

```html
<script>
  console.log(1);
  console.log(2);
  console.log(3);
</script>
```

❌ Tidak efisien jika sampai 100

## 2️⃣ Perulangan for

`for` digunakan saat **jumlah perulangan sudah diketahui**.

```js
for (inisialisasi; kondisi; increment) {
  // kode diulang
}
```

- Inisialisasi → nilai awal
- Kondisi → syarat berhenti
- Increment → perubahan nilai

### 🧪 Praktik 1: for Loop Dasar

```html
<script>
  for (let i = 1; i <= 5; i++) {
    console.log("Angka ke-", i);
  }
</script>
```

### 🧪 Praktik 2: Menampilkan Angka 1–100

```html
<script>
  for (let i = 1; i <= 100; i++) {
    console.log(i);
  }
</script>
```

## 3️⃣ Perulangan while

`while` digunakan jika **jumlah perulangan belum pasti**, bergantung kondisi.

```js
while (kondisi) {
  // kode diulang
}
```

📌 Hati-hati infinite loop (loop tidak berhenti)

### 🧪 Praktik 3: while Loop

```html
<script>
  let i = 1;

  while (i <= 5) {
    console.log(i);
    i++;
  }
</script>
```

### 🧪 Praktik 4: Angka 1–100 dengan while

```html
<script>
  let i = 1;

  while (i <= 100) {
    console.log(i);
    i++;
  }
</script>
```

## 4️⃣ Perulangan do while

`do while` **pasti dijalankan minimal satu kali**, meskipun kondisi salah.

```js
do {
  // kode
} while (kondisi);
```

### 🧪 Praktik 5: do while

```html
<script>
  let i = 1;

  do {
    console.log(i);
    i++;
  } while (i <= 5);
</script>
```

### 🧪 Praktik 6: do while (Minimal 1 Kali)

```html
<script>
  let i = 10;

  do {
    console.log("Dijalankan");
  } while (i < 5);
</script>
```

📌 Walaupun kondisi salah, kode tetap jalan **1 kali**

## 5️⃣ break & continue

| Keyword    | Fungsi                |
| ---------- | --------------------- |
| `break`    | Menghentikan loop     |
| `continue` | Melewati satu iterasi |

### 🧪 Praktik 7: break

```html
<script>
  for (let i = 1; i <= 10; i++) {
    if (i === 5) {
      break;
    }
    console.log(i);
  }
</script>
```

📌 Loop berhenti di angka 4

### 🧪 Praktik 8: continue

```html
<script>
  for (let i = 1; i <= 10; i++) {
    if (i === 5) {
      continue;
    }
    console.log(i);
  }
</script>
```

📌 Angka 5 dilewati

## 6️⃣ Studi Kasus 1: Loop Tabel Perkalian

Menampilkan tabel perkalian menggunakan loop

```html
<script>
  let angka = 5;

  for (let i = 1; i <= 10; i++) {
    console.log(angka + " x " + i + " = " + angka * i);
  }
</script>
```

## 7️⃣ Studi Kasus 2

```html
<script>
  let angka = 7;

  for (let i = 1; i <= 10; i++) {
    console.log(`${angka} x ${i} = ${angka * i}`);
  }
</script>
```

## 🧠 Latihan Mandiri

1️⃣ Tampilkan angka:

- 1–50
- 50–1 (terbalik)

2️⃣ Tampilkan:

- Angka genap 1–100

3️⃣ Buat:

- Tabel perkalian 1–10
