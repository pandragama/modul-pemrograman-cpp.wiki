## 2.1. Tipe Data di C++
Tipe data adalah jenis nilai yang dapat disimpan dalam sebuah variabel. Dalam C++, tipe data terbagi menjadi dua kategori utama: **tipe data dasar** dan **tipe data kompleks**.

### 2.1.1. Tipe Data Dasar (Primitive)
- **int**: Menyimpan bilangan bulat, baik positif maupun negatif.
  - Contoh: `int x = 10;`
- **float**: Menyimpan bilangan desimal dengan presisi tunggal.
  - Contoh: `float pi = 3.14f;`
- **double**: Menyimpan bilangan desimal dengan presisi ganda.
  - Contoh: `double pi = 3.14159;`
- **char**: Menyimpan satu karakter.
  - Contoh: `char letter = 'A';`
- **bool**: Menyimpan nilai logika `true` atau `false`.
  - Contoh: `bool isValid = true;`

### 2.1.2. Tipe Data Kompleks (Non-Primitive)
- **Array**: Menyimpan kumpulan nilai dengan tipe data yang sama.
  - Contoh: `int arr[5] = {1, 2, 3, 4, 5};`
- **String**: Sekumpulan karakter (menggunakan `std::string`).
  - Contoh: `std::string name = "John";`
- **Struct** dan **Class**: Digunakan untuk mengelompokkan tipe data yang berbeda dalam satu unit.
> Kunjungi chapter khusus untuk [mengenal `std` dan apa hubungannya dengan `namespace`](https://github.com/pandragama/modul-pemrograman-cpp/wiki/Chapter-02A:-Namespace).

### 2.1.3. Konstanta
Selain variabel, kita juga dapat menggunakan **konstanta** yang nilainya tidak dapat diubah setelah didefinisikan, menggunakan kata kunci `const`.
- Contoh: `const int MAX = 100;`

## 2.2. Variabel di C++
Variabel adalah nama yang digunakan untuk menyimpan dan mengakses data dalam program. Variabel dideklarasikan dengan tipe data diikuti nama variabel, dan dapat diinisialisasi dengan nilai tertentu.

### 2.2.1. Deklarasi dan Inisialisasi Variabel
```cpp
int age = 25;  // Deklarasi sekaligus inisialisasi
char grade = 'A';
float weight = 56.7f;
```

> **Penjelasan:**
> - **age:** Variabel bertipe `int` yang menyimpan bilangan bulat.
> - **grade:** Variabel bertipe `char` yang menyimpan satu karakter.
> - **weight:** Variabel bertipe `float` yang menyimpan nilai desimal.

### 2.2.2. Aturan Penamaan Variabel
- Harus dimulai dengan huruf atau garis bawah `(_)`.
- Tidak boleh menggunakan kata kunci C++ seperti `int`, `return`, dll.
- Case-sensitive (huruf besar dan kecil dibedakan).

### 2.2.3. Scoping Variabel
C++ memiliki aturan scope yang menentukan di mana sebuah variabel bisa diakses dalam program. Scope yang paling umum adalah:
- **Local scope:** Variabel didefinisikan di dalam fungsi atau blok kode.
- **Global scope:** Variabel didefinisikan di luar semua fungsi, bisa diakses dari mana saja dalam program.

## 2.3. Operator di C++
Operator adalah simbol yang digunakan untuk melakukan operasi pada variabel dan nilai. C++ mendukung berbagai jenis operator.

### 2.3.1. Operator Aritmatika
Operator aritmatika digunakan untuk operasi matematika.
| Operator          | Fungsi                  | Contoh                     |
|-------------------|-------------------------|----------------------------|
| `+`               | Penjumlahan             | `a + b`                    |
| `-`               | Pengurangan             | `a - b`                    |
| `*`               | Perkalian               | `a * b`                    |
| `/`               | Pembagian               | `a / b`                    |
| `%`               | Modulus (Sisa Bagi)     | `a % b`                    |

### 2.3.2. Operator Penugasan
Operator penugasan digunakan untuk memberikan nilai kepada variabel.
| Operator          | Fungsi                   | Contoh                     |
|-------------------|--------------------------|----------------------------|
| `=`               | Penugasan (Memberi Nilai)| `a = 10`                   |
| `+=`              | Penambahan dan Penugasan | `a += b`                   |
| `-=`              | Pengurangan dan Penugasan| `a -= b`                   |
| `*=`              | Perkalian dan Penugasan  | `a *= b`                   |
| `/=`              | Pembagian dan Penugasan  | `a /= b`                   |

### 2.3.3. Operator Perbandingan
Operator perbandingan digunakan untuk membandingkan dua nilai.
| Operator          | Fungsi                  | Contoh                     |
|-------------------|-------------------------|----------------------------|
| `==`              | Sama Dengan             | `a == b`                   |
| `!=`              | Tidak Sama Dengan       | `a != b`                   |
| `<`               | Lebih Kecil             | `a < b`                    |
| `>`               | Lebih Besar             | `a > b`                    |
| `<=`              | Lebih Kecil Sama Dengan | `a <= b`                   |
| `>=`              | Lebih Besar Sama Dengan | `a >= b`                   |

### 2.3.4. Operator Logika
Operator logika digunakan untuk operasi logika, sering kali digunakan dalam kondisi `if`.
| Operator          | Fungsi                  | Contoh                     |
|-------------------|-------------------------|----------------------------|
| `&&`              | AND                     | `a && b`                   |
| `\|\|`            | OR                      | `a \|\| b`                   |
| `!`               | NOT                     | `!a`                       |

### 2.3.5. Operator Increment dan Decrement
**Increment (`++`):** Operator `++` digunakan untuk menambah nilai variabel dengan 1. Terdapat dua bentuk penggunaan:
- **Pre-increment (`++a`):** Menambah nilai variabel sebelum nilai variabel digunakan dalam ekspresi.
- **Post-increment (`a++`):** Menambah nilai variabel setelah nilai variabel digunakan dalam ekspresi.

**Decrement (`--`):** Operator `--` digunakan untuk mengurangi nilai variabel dengan 1. Sama seperti `++`, operator `--` juga memiliki dua bentuk:
- **Pre-decrement (`--a`):** Mengurangi nilai variabel sebelum nilai variabel digunakan dalam ekspresi.
- **Post-decrement (`a--`):** Mengurangi nilai variabel setelah nilai variabel digunakan dalam ekspresi.

**Perbedaan antara `++a` dan `a++`**
- **Pre-increment (`++a`):** Nilai variabel ditambah terlebih dahulu, kemudian nilai baru tersebut digunakan dalam operasi.
- **Post-increment (`a++`):** Nilai variabel digunakan terlebih dahulu dalam operasi, kemudian setelah operasi selesai, nilai variabel akan bertambah.

**Contoh Program Pre-increment vs Post-increment** <br>
Berikut adalah contoh perbedaan antara pre-increment dan post-increment:
```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 5;
    int y = 5;

    // Pre-increment: nilai x ditambah dulu, baru digunakan
    int a = ++x;
    cout << "Nilai a (pre-increment): " << a << endl; // Output: 6
    cout << "Nilai x setelah pre-increment: " << x << endl; // Output: 6

    // Post-increment: nilai y digunakan dulu, baru ditambah
    int b = y++;
    cout << "Nilai b (post-increment): " << b << endl; // Output: 5
    cout << "Nilai y setelah post-increment: " << y << endl; // Output: 6

    return 0;
}
```
> **Penjelasan:**
> - **Pre-increment (`++x`):**
>   - Pada baris `int a = ++x;`, nilai `x` dinaikkan dari 5 menjadi 6 sebelum digunakan untuk inisialisasi variabel `a`.
>   - Oleh karena itu, variabel `a` akan bernilai 6, dan `x` setelah operasi akan tetap 6.
> - **Post-increment (`y++`):**
>   - Pada baris `int b = y++;`, nilai `y` yang masih 5 digunakan untuk inisialisasi variabel `b`, dan baru kemudian `y` dinaikkan menjadi 6 setelah operasi selesai.
>   - Akibatnya, `b` akan bernilai 5, dan setelah operasi `y` akan menjadi 6.

## 2.4. Contoh Program: Operasi Aritmatika dan Logika
Berikut adalah contoh penggunaan operator dalam program sederhana:
```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 5;
    int sum = a + b;
    int diff = a - b;
    int product = a * b;
    int quotient = a / b;
    bool isEqual = (a == b);
    bool isGreater = (a > b);

    cout << "Penjumlahan: " << sum << endl;
    cout << "Pengurangan: " << diff << endl;
    cout << "Perkalian: " << product << endl;
    cout << "Pembagian: " << quotient << endl;
    cout << "Apakah a sama dengan b? " << isEqual << endl;
    cout << "Apakah a lebih besar dari b? " << isGreater << endl;

    return 0;
}
```
### Output
```
Penjumlahan: 15
Pengurangan: 5
Perkalian: 50
Pembagian: 2
Apakah a sama dengan b? 0
Apakah a lebih besar dari b? 1
```
> **Penjelasan:**
> * Penjumlahan (`sum = a + b`): 10 + 5 = 15.
> * Pengurangan (`diff = a - b`): 10 - 5 = 5.
> * Perkalian (`product = a * b`): 10 * 5 = 50.
> * Pembagian (`quotient = a / b`): 10 / 5 = 2.
> * Perbandingan (`isEqual = a == b`): Karena `a` tidak sama dengan `b`, hasilnya adalah `false` yang direpresentasikan sebagai `0`.
> * Perbandingan (`isGreater = a > b`): Karena `a` lebih besar dari `b`, hasilnya adalah `true` yang direpresentasikan sebagai `1`.

## 2.5. Kesimpulan
Tipe data, variabel, dan operator adalah fondasi dari pemrograman C++. Operator aritmatika, perbandingan, dan logika adalah elemen penting yang sering digunakan dalam kontrol alur dan perhitungan. Pemahaman yang kuat tentang cara kerja operator memungkinkan kita menulis kode yang lebih efisien dan efektif.
