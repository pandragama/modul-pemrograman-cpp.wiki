Perulangan adalah salah satu konsep dasar dalam pemrograman yang memungkinkan kita mengeksekusi blok kode berulang kali selama kondisi tertentu terpenuhi. Dalam C++, terdapat tiga jenis perulangan utama yang akan kita bahas: **for**, **while**, dan **do-while**. Ketiganya memiliki fungsi yang mirip tetapi memiliki perbedaan dalam cara penggunaannya.

## 4.1. Perulangan `for`

Perulangan `for` digunakan ketika kita sudah mengetahui berapa kali perulangan harus dilakukan. Ini adalah bentuk perulangan yang paling umum digunakan ketika jumlah iterasi diketahui sebelum perulangan dimulai.

**Sintaks:**
```cpp
for (inisialisasi; kondisi; perubahan) {
    // Blok kode yang akan diulang
}
```

> **Penjelasan:**
> - **Inisialisasi**: Bagian ini dieksekusi satu kali di awal perulangan. Biasanya digunakan untuk menginisialisasi variabel penghitung.
> - **Kondisi**: Kondisi ini diperiksa setiap kali sebelum blok kode dieksekusi. Jika kondisi bernilai **true**, blok kode di dalam perulangan akan dieksekusi. Jika bernilai **false**, perulangan berhenti.
> - **Perubahan**: Bagian ini dieksekusi di akhir setiap iterasi untuk memperbarui variabel penghitung.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    for (int i = 0; i < 5; i++) {
        cout << "Iterasi ke-" << i + 1 << endl;
    }
    return 0;
}
```

> **Penjelasan:**
> - Perulangan ini akan dijalankan sebanyak 5 kali, dimulai dari nilai `i = 0` hingga `i = 4`.
> - Setiap kali iterasi dilakukan, nilai `i` akan bertambah 1 dan program akan mencetak "Iterasi ke-" beserta nilai `i`.

**Output:**
```
Iterasi ke-1
Iterasi ke-2
Iterasi ke-3
Iterasi ke-4
Iterasi ke-5
```

## 4.2. Perulangan `while`

Perulangan `while` digunakan ketika kita tidak mengetahui secara pasti berapa kali perulangan harus dijalankan. Perulangan ini akan terus berjalan selama kondisi tertentu bernilai **true**.

**Sintaks:**
```cpp
while (kondisi) {
    // Blok kode yang akan diulang
}
```

> **Penjelasan:**
> - Kondisi diperiksa sebelum setiap iterasi. Jika bernilai **true**, blok kode dieksekusi. Jika bernilai **false**, perulangan berhenti.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka = 0;

    while (angka < 3) {
        cout << "Angka: " << angka << endl;
        angka++;
    }

    return 0;
}
```

> **Penjelasan:**
> - Pada setiap iterasi, nilai `angka` akan dicek. Jika `angka` kurang dari 3, perulangan akan terus berjalan, dan nilai `angka` akan bertambah setiap kali iterasi.

**Output:**
```
Angka: 0
Angka: 1
Angka: 2
```

## 4.3. Perulangan `do-while`

Perulangan `do-while` mirip dengan `while`, tetapi perbedaan utamanya adalah blok kode pada `do-while` **pasti akan dijalankan setidaknya satu kali** meskipun kondisi awal bernilai **false**.

**Sintaks:**
```cpp
do {
    // Blok kode yang akan diulang
} while (kondisi);
```

> **Penjelasan:**
> - Blok kode akan dieksekusi terlebih dahulu sebelum kondisi diperiksa. Setelah itu, selama kondisi bernilai **true**, perulangan akan terus berlanjut.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka = 5;

    do {
        cout << "Angka: " << angka << endl;
        angka++;
    } while (angka < 3);

    return 0;
}
```

> **Penjelasan:**
> - Meskipun kondisi `angka < 3` sudah bernilai **false** di awal, blok kode tetap dijalankan setidaknya satu kali. Setelah iterasi pertama, perulangan berhenti karena kondisi `angka < 3` bernilai **false**.

**Output:**
```
Angka: 5
```

## 4.4. Penggunaan Perintah `break` dan `continue`

Ada dua perintah penting yang sering digunakan dalam perulangan: **break** dan **continue**.

1. **Break**: Digunakan untuk menghentikan perulangan secara paksa sebelum kondisi perulangan terpenuhi.
   
   **Contoh:**
   ```cpp
   for (int i = 0; i < 10; i++) {
       if (i == 5) {
           break;  // Perulangan dihentikan jika i == 5
       }
       cout << "i = " << i << endl;
   }
   ```

   **Output:**
   ```
   i = 0
   i = 1
   i = 2
   i = 3
   i = 4
   ```

2. **Continue**: Digunakan untuk melewati satu iterasi saat kondisi tertentu terpenuhi, tetapi perulangan tetap berlanjut pada iterasi berikutnya.
   
   **Contoh:**
   ```cpp
   for (int i = 0; i < 5; i++) {
       if (i == 2) {
           continue;  // Iterasi dilewati jika i == 2
       }
       cout << "i = " << i << endl;
   }
   ```

   **Output:**
   ```
   i = 0
   i = 1
   i = 3
   i = 4
   ```

## 4.5. Kesimpulan

C++ menyediakan tiga jenis perulangan utama: **for**, **while**, dan **do-while**. Masing-masing memiliki kegunaan yang spesifik:
- **For**: Cocok digunakan ketika jumlah iterasi sudah diketahui sebelum perulangan dimulai.
- **While**: Digunakan ketika perulangan harus terus berjalan selama kondisi tertentu terpenuhi, tanpa batas iterasi yang jelas.
- **Do-While**: Digunakan ketika blok kode perlu dijalankan setidaknya sekali sebelum kondisi diperiksa.

Perintah **break** dan **continue** adalah kontrol tambahan yang dapat digunakan untuk mengatur jalannya perulangan secara lebih spesifik.

Dengan memahami cara kerja perulangan ini, Anda dapat membuat program yang lebih fleksibel dan efisien.