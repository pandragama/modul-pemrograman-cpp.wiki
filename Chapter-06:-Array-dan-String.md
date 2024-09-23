Dalam pemrograman, **array** dan **string** adalah tipe data yang sering digunakan untuk menyimpan dan memanipulasi kumpulan data yang sejenis. Pada bab ini, kita akan membahas secara mendalam tentang array dan string di C++, serta bagaimana kita dapat memanfaatkan keduanya secara efektif dalam pemrograman.

## 6.1. Array

**Array** adalah sekumpulan elemen yang memiliki tipe data yang sama dan disimpan dalam lokasi memori yang berurutan. Array memungkinkan kita menyimpan banyak data dalam satu variabel, sehingga mempermudah pengelolaan data yang besar.

### 6.1.1. Deklarasi dan Inisialisasi Array

Untuk mendeklarasikan array, kita harus menentukan tipe data elemen yang akan disimpan, diikuti oleh nama array, dan ukuran array.

**Sintaks dasar:**
```cpp
tipe_data nama_array[ukuran];
```

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    // Deklarasi array dengan ukuran 5
    int angka[5] = {10, 20, 30, 40, 50};

    // Akses elemen array menggunakan indeks
    cout << "Elemen pertama: " << angka[0] << endl;
    cout << "Elemen terakhir: " << angka[4] << endl;

    return 0;
}
```

> **Penjelasan:**
> - `int angka[5]` mendeklarasikan array `angka` dengan 5 elemen bertipe `int`.
> - Elemen array diakses menggunakan indeks, di mana indeks pertama dimulai dari 0.
  
**Output:**
```
Elemen pertama: 10
Elemen terakhir: 50
```

### 6.1.2. Akses dan Modifikasi Elemen Array

Kita dapat mengakses elemen array menggunakan indeks, dan juga memodifikasi elemen tersebut.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka[3];

    // Mengisi nilai array
    angka[0] = 5;
    angka[1] = 10;
    angka[2] = 15;

    // Menampilkan semua elemen array
    for (int i = 0; i < 3; i++) {
        cout << "angka[" << i << "] = " << angka[i] << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Nilai pada array dapat diubah atau dimodifikasi menggunakan indeks.
> - Dalam contoh ini, kita menggunakan perulangan untuk menampilkan semua elemen array.

**Output:**
```
angka[0] = 5
angka[1] = 10
angka[2] = 15
```

### 6.1.3. Array Multidimensi

Array multidimensi adalah array yang memiliki lebih dari satu indeks. Array 2D adalah array dengan dua dimensi yang sering digunakan untuk merepresentasikan matriks atau tabel.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    // Deklarasi array 2D
    int matriks[2][3] = {{1, 2, 3}, {4, 5, 6}};

    // Menampilkan elemen array 2D
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 3; j++) {
            cout << matriks[i][j] << " ";
        }
        cout << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `int matriks[2][3]` mendeklarasikan array 2D dengan 2 baris dan 3 kolom.
> - Nested loop digunakan untuk mengakses setiap elemen dari array 2D.

**Output:**
```
1 2 3 
4 5 6
```

## 6.2. String

**String** adalah kumpulan karakter yang diakhiri dengan karakter null (`\0`). String di C++ dapat dikelola baik menggunakan array karakter atau menggunakan kelas `string` yang disediakan oleh pustaka standar C++.

### 6.2.1. String sebagai Array Karakter

String dapat dideklarasikan menggunakan array karakter dengan tanda kutip ganda (`""`).

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    // Deklarasi string sebagai array karakter
    char nama[] = "John";

    // Menampilkan string
    cout << "Nama: " << nama << endl;

    return 0;
}
```

> **Penjelasan:**
> - `char nama[] = "John"` mendeklarasikan string sebagai array karakter.
> - Karakter terakhir dari string adalah `\0` yang menandakan akhir dari string.

**Output:**
```
Nama: John
```

### 6.2.2. String Menggunakan Kelas `string`

C++ menyediakan tipe data `string` yang lebih mudah digunakan dan memiliki berbagai fungsi untuk memanipulasi string.

**Contoh:**
```cpp
#include <iostream>
#include <string>  // Pustaka string
using namespace std;

int main() {
    // Deklarasi string menggunakan kelas string
    string nama = "John Doe";

    // Menampilkan string
    cout << "Nama: " << nama << endl;

    // Mengakses elemen string
    cout << "Karakter pertama: " << nama[0] << endl;

    // Mengubah string
    nama = "Jane Doe";
    cout << "Nama baru: " << nama << endl;

    return 0;
}
```

> **Penjelasan:**
> - `string nama = "John Doe"` mendeklarasikan variabel `nama` bertipe `string`.
> - String diakses seperti array, dan kita dapat memodifikasi string tersebut dengan operasi penugasan.

**Output:**
```
Nama: John Doe
Karakter pertama: J
Nama baru: Jane Doe
```

### 6.2.3. Fungsi-fungsi Manipulasi String

Kelas `string` di C++ menyediakan berbagai fungsi untuk memanipulasi string seperti mencari panjang string, menambahkan string, membandingkan, dan menemukan substring.

**Contoh Penggunaan Fungsi `string`:**
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string nama = "John Doe";

    // Mendapatkan panjang string
    cout << "Panjang nama: " << nama.length() << endl;

    // Menggabungkan string
    string fullName = nama + " Jr.";
    cout << "Nama lengkap: " << fullName << endl;

    // Membandingkan string
    if (nama == "John Doe") {
        cout << "Nama sama" << endl;
    } else {
        cout << "Nama berbeda" << endl;
    }

    // Mencari substring
    size_t pos = nama.find("Doe");
    if (pos != string::npos) {
        cout << "'Doe' ditemukan di posisi: " << pos << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `length()` digunakan untuk mendapatkan panjang string.
> - Operator `+` digunakan untuk menggabungkan dua string.
> - Fungsi `find()` digunakan untuk mencari substring dalam string dan mengembalikan posisi substring.

**Output:**
```
Panjang nama: 8
Nama lengkap: John Doe Jr.
Nama sama
'Doe' ditemukan di posisi: 5
```

## 6.3. Perbedaan Utama Antara Array dan String

| Fitur          | Array                            | String                              |
|----------------|----------------------------------|-------------------------------------|
| Tipe Data      | Sekumpulan elemen dengan tipe data yang sama | Sekumpulan karakter atau kelas `string` |
| Akses Elemen   | Melalui indeks                   | Melalui indeks atau fungsi         |
| Ukuran         | Tetap setelah deklarasi          | Dapat dinamis dengan kelas `string`|
| Manipulasi     | Terbatas, manipulasi manual      | Dapat menggunakan fungsi bawaan    |

## 6.4. Kesimpulan

- **Array** adalah kumpulan elemen dengan tipe data yang sama, yang dapat diakses melalui indeks. Array juga bisa multidimensi untuk menyimpan data lebih kompleks seperti matriks.
- **String** dalam C++ bisa dikelola menggunakan array karakter atau kelas `string`. Kelas `string` lebih fleksibel dan menyediakan fungsi-fungsi bawaan untuk memudahkan manipulasi string.

Array dan string adalah elemen penting dalam pemrograman yang membantu kita mengelola data yang besar dan kompleks dengan lebih efisien.