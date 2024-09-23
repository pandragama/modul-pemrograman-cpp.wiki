Dalam pemrograman C++, file header adalah bagian penting dari modularitas kode. Header file digunakan untuk mendeklarasikan antarmuka (interface) dari suatu modul atau fungsi, sehingga memungkinkan pemisahan antara implementasi dan deklarasi. Dengan menggunakan file header, kita dapat mempermudah pemeliharaan kode, meningkatkan keterbacaan, dan memungkinkan penggunaan kembali kode di berbagai tempat tanpa harus menduplikasi kode yang sama.

Dalam konteks **ADT Mahasiswa** yang telah kita buat pada **Chapter 13**, kita dapat memisahkan deklarasi struct **Mahasiswa** dan fungsi-fungsi terkait ke dalam sebuah header file. Kemudian, kita akan memanfaatkan header file tersebut di program utama.

## 14.1. Apa Itu Header File?

Header file biasanya memiliki ekstensi `.h` atau `.hpp`. File ini berisi deklarasi dari:
* Fungsi
* Kelas atau struct
* Konstanta
* Variabel global (jika diperlukan, meski ini kurang disarankan)
* Templat

Deklarasi ini kemudian digunakan oleh file implementasi (.cpp) yang akan mendefinisikan logika dari fungsi atau kelas tersebut. File header memungkinkan kita untuk memisahkan definisi dari deklarasi, sehingga pemrograman menjadi lebih modular.

## 14.2. Implementasi Header File

Untuk contoh ini, kita akan memisahkan deklarasi struct **Mahasiswa** dan fungsinya ke dalam header file `mahasiswa.h`, dan kemudian mengimplementasikan fungsi-fungsi tersebut dalam file sumber `.cpp`.

### 14.2.1. Membuat Header File `mahasiswa.h`

Pertama, kita buat header file yang berisi deklarasi dari struct **Mahasiswa** serta fungsi-fungsi yang akan kita gunakan.

```cpp
// mahasiswa.h
#ifndef MAHASISWA_H
#define MAHASISWA_H

#include <string>
using namespace std;

// Deklarasi struct Mahasiswa
struct Mahasiswa {
    string nama;
    int usia;
    float nilai;
};

// Deklarasi fungsi-fungsi untuk operasi Mahasiswa
void setMahasiswa(Mahasiswa &mhs, string nama, int usia, float nilai);
void displayMahasiswa(const Mahasiswa &mhs);

#endif
```

> **Penjelasan:**
> - `#ifndef`, `#define`, dan `#endif` adalah **header guard** yang mencegah header file untuk disertakan lebih dari sekali di satu file sumber. Ini penting untuk menghindari error duplikasi.
> - Di dalam `mahasiswa.h`, kita mendeklarasikan struct **Mahasiswa** dan fungsi-fungsi `setMahasiswa` dan `displayMahasiswa`, tetapi tidak mengimplementasikannya.

### 14.2.2. Implementasi Fungsi di File `mahasiswa.cpp`

Setelah membuat deklarasi di header file, kita sekarang akan mengimplementasikan fungsi-fungsi tersebut dalam file `.cpp`.

```cpp
// mahasiswa.cpp
#include <iostream>
#include "mahasiswa.h"  // Menghubungkan dengan header file mahasiswa.h

// Implementasi fungsi untuk mengisi data mahasiswa
void setMahasiswa(Mahasiswa &mhs, string nama, int usia, float nilai) {
    mhs.nama = nama;
    mhs.usia = usia;
    mhs.nilai = nilai;
}

// Implementasi fungsi untuk menampilkan data mahasiswa
void displayMahasiswa(const Mahasiswa &mhs) {
    cout << "Nama: " << mhs.nama << endl;
    cout << "Usia: " << mhs.usia << " tahun" << endl;
    cout << "Nilai: " << mhs.nilai << endl;
}
```

> **Penjelasan:**
> - Di sini kita mengimplementasikan fungsi `setMahasiswa` dan `displayMahasiswa` yang sebelumnya hanya dideklarasikan di `mahasiswa.h`.
> - Fungsi ini akan mengakses dan memanipulasi data yang ada di struct **Mahasiswa**.

### 14.2.3. Menggunakan Header File di Program Utama

Sekarang, kita akan menggunakan header file `mahasiswa.h` di file program utama kita, yang akan menggunakan fungsi-fungsi dan struct dari header file tersebut.

```cpp
// main.cpp
#include <iostream>
#include "mahasiswa.h"  // Menghubungkan dengan header file mahasiswa.h

int main() {
    // Membuat objek Mahasiswa
    Mahasiswa mhs1;

    // Mengisi data mahasiswa
    setMahasiswa(mhs1, "Budi", 20, 85.5);

    // Menampilkan data mahasiswa
    displayMahasiswa(mhs1);

    return 0;
}
```

> **Penjelasan:**
> - Di file `main.cpp`, kita menyertakan header file `mahasiswa.h` agar dapat menggunakan struct **Mahasiswa** dan fungsi-fungsi yang telah kita deklarasikan.
> - Kode ini mengimplementasikan ADT **Mahasiswa** dengan menggunakan fungsi `setMahasiswa` untuk mengisi data dan `displayMahasiswa` untuk menampilkan data.

### 14.2.4. Kompilasi dan Eksekusi

Untuk menjalankan program ini, kita perlu mengompilasi semua file yang terkait (`main.cpp`, `mahasiswa.cpp`, dan `mahasiswa.h`). Jika menggunakan terminal, kita bisa menjalankan perintah berikut:

```bash
g++ main.cpp mahasiswa.cpp -o program
./program
```

Hasil keluaran dari program akan seperti berikut:

```
Nama: Budi
Usia: 20 tahun
Nilai: 85.5
```

## 14.3. Manfaat Header File

1. **Modularitas:**
   Dengan memisahkan deklarasi dan implementasi, program bisa dipecah menjadi beberapa bagian yang lebih kecil dan lebih mudah dikelola.
2. **Penggunaan Ulang Kode:**
   Header file memungkinkan kita untuk menggunakan kembali deklarasi di berbagai file implementasi tanpa harus menuliskannya kembali.
3. **Meningkatkan Kejelasan Kode:**
   Kode menjadi lebih terstruktur dan mudah dipahami, karena pemisahan antara logika dan antarmuka program.
4. **Kolaborasi dalam Tim:**
   Saat bekerja dalam tim, satu orang bisa fokus pada implementasi fungsi sementara yang lain mengerjakan bagian lain dari program, seperti integrasi antar modul melalui header file.

## 14.4. Praktik Terbaik (Best Practices) dalam Menggunakan Header File

1. **Gunakan Include Guard:**
   Setiap header file harus menggunakan include guard untuk mencegah terjadinya duplikasi peng-_include_-an file.

2. **Jangan Menyimpan Implementasi dalam Header File:**
   Header file hanya digunakan untuk deklarasi, bukan implementasi. Implementasi harus ada di file `.cpp`. Jika kita menyertakan implementasi di header, maka setiap kali header di-_include_, implementasi tersebut akan disalin dan ini bisa menyebabkan masalah, terutama dalam proyek besar.

3. **Pisahkan Logika dari Antarmuka:**
   Usahakan untuk memisahkan deklarasi (di file header) dan definisi (di file implementasi `.cpp`). Ini membuat program lebih modular dan mudah diatur.

4. **Gunakan Forward Declaration Jika Diperlukan:**
   Forward declaration adalah teknik mendeklarasikan tipe data atau kelas sebelum definisi sebenarnya ada, yang bisa berguna untuk mengurangi dependensi silang antar header file.

   Contoh forward declaration:

   ```cpp
   class MyClass;  // Forward declaration
   ```

5. **Hindari Penggunaan Variabel Global di Header File:**
   Menggunakan variabel global di header file dapat menyebabkan konflik jika header tersebut di-_include_ di berbagai file implementasi. Jika memang diperlukan, gunakan `extern` untuk deklarasi variabel global.

6. **Gunakan Namespace Secara Konsisten:**
   Jika ada fungsi atau kelas dalam header file yang merupakan bagian dari namespace tertentu, pastikan namespace tersebut didefinisikan dengan benar dalam file header.

---

## 14.5. Header File Standar di C++

Selain header file yang kita buat sendiri, C++ juga menyediakan berbagai header file standar yang berisi fungsi-fungsi dan kelas-kelas bawaan. Contoh header file standar meliputi:

- `<iostream>`: Digunakan untuk operasi input/output standar.
- `<vector>`: Digunakan untuk struktur data `vector`.
- `<string>`: Digunakan untuk manipulasi string.
- `<cmath>`: Berisi fungsi-fungsi matematika seperti `sqrt()`, `pow()`, dll.

Contoh penggunaan header file standar:

```cpp
#include <iostream>
#include <vector>

using namespace std;

int main() {
    vector<int> numbers = {1, 2, 3, 4, 5};

    for (int num : numbers) {
        cout << num << " ";
    }

    return 0;
}
```

## 14.6. Kesimpulan

Header file memainkan peran penting dalam pemrograman C++ dengan membantu memisahkan deklarasi dan implementasi. Pada contoh ini, kita telah melihat bagaimana kita dapat menggunakan header file untuk mengorganisir kode program, khususnya dalam konteks ADT **Mahasiswa** yang telah kita buat pada **Chapter 13**. Pemisahan ni membuat program lebih modular, lebih mudah dibaca, lebih mudah untuk dikembangkan dan dipelihara. Dengan mematuhi praktik terbaik dalam penggunaan header file, kita bisa menghindari masalah seperti konflik definisi atau duplikasi kode.
