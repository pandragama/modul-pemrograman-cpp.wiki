## 1.1. Perkenalan
Bahasa pemrograman C dan CPP (C++) memiliki sejarah dan penggunaan yang luas dalam dunia komputasi. Meskipun C++ dikembangkan dari C, keduanya memiliki perbedaan mendasar yang membuat C++ lebih cocok untuk pemrograman yang lebih kompleks dan modern.

## 1.2. Sejarah Singkat
- **C**: Dikembangkan oleh Dennis Ritchie pada tahun 1972 di Bell Labs untuk sistem operasi Unix.
- **C++**: Dikembangkan oleh Bjarne Stroustrup pada tahun 1983, dengan tujuan menambahkan konsep pemrograman berorientasi objek (OOP) ke dalam C.

## 1.3. Perbedaan Utama antara C dan C++
| Aspek          | C                              | C++                               |
|----------------|--------------------------------|-----------------------------------|
| **Paradigma**  | Pemrograman terstruktur        | Pemrograman berorientasi objek    |
| **Tipe Data**  | Tidak mendukung kelas dan objek| Mendukung kelas, objek, dan OOP   |
| **Fungsi**     | Tidak mendukung overloading    | Mendukung fungsi dan operator overloading |
| **Memori**     | Alokasi manual menggunakan `malloc()` dan `free()` | Mendukung alokasi dinamis dengan `new` dan `delete` |
| **Keamanan**   | Tidak ada enkapsulasi          | Mendukung enkapsulasi melalui aksesibilitas private/public |
| **Namespace**  | Tidak ada namespace            | Mendukung namespace untuk menghindari konflik nama |
| **Exception Handling** | Tidak mendukung penanganan error yang terstruktur | Mendukung exception handling (`try`, `catch`, `throw`) |

## 1.4. Alasan Menggunakan C++
### 1.4.1. Pemrograman Berorientasi Objek (OOP)
C++ memungkinkan penggunaan OOP, yang memungkinkan kode menjadi lebih modular, fleksibel, dan dapat digunakan kembali. Konsep seperti enkapsulasi, pewarisan (inheritance), dan polimorfisme membantu dalam mengatur kompleksitas program yang besar.

### 1.4.2. Manajemen Memori yang Lebih Baik
C++ menawarkan kontrol yang lebih baik atas manajemen memori melalui penggunaan `new` dan `delete`, serta mendukung konstruksi seperti destructor yang secara otomatis membersihkan memori ketika objek tidak lagi digunakan.

### 1.4.3. Fungsi dan Operator Overloading
Dalam C++, kita dapat mendefinisikan kembali cara kerja operator atau fungsi untuk tipe data yang berbeda, memungkinkan fleksibilitas yang lebih besar dalam penanganan data.

### 1.4.4. Kinerja yang Tinggi
C++ memiliki kemampuan untuk menghasilkan kode yang sangat efisien secara waktu dan penggunaan memori, yang sering kali sangat penting dalam aplikasi dengan performa tinggi, seperti game atau perangkat lunak yang berhubungan dengan sistem.

## 1.5. Contoh Kode

Berikut adalah contoh sederhana perbandingan antara C dan C++ dalam membuat struktur data `Point`:

### Contoh dalam Bahasa C

```c
#include <stdio.h>

struct Point {
    int x;
    int y;
};

void printPoint(struct Point p) {
    printf("Point(%d, %d)\n", p.x, p.y);
}

int main() {
    struct Point p1 = {1, 2};
    printPoint(p1);
    return 0;
}
```

> **Penjelasan Kode:**
> 1. **Struct Point:** Membuat tipe data `struct` di C yang merepresentasikan sebuah point dengan koordinat `x` dan `y`.
> 2. **Fungsi printPoint:** Fungsi ini menerima sebuah struct `Point` dan mencetak koordinatnya.
> 3. **Inisialisasi:** Membuat instance dari struct `Point` dan memanggil fungsi untuk mencetaknya.

### Contoh dalam Bahasa C++

```cpp

#include <iostream>
using namespace std;

class Point {
public:
    int x, y;

    Point(int xVal, int yVal) : x(xVal), y(yVal) {}

    void print() {
        cout << "Point(" << x << ", " << y << ")" << endl;
    }
};

int main() {
    Point p1(1, 2);
    p1.print();
    return 0;
}

```

> **Penjelasan Kode:**
> 1. **Class Point:** Sebuah class yang mendefinisikan `Point` dengan dua atribut `x` dan `y`. Constructor digunakan untuk inisialisasi.
> 2. **Method print:** Sebuah method dalam class untuk mencetak nilai `x` dan `y`.
> 3. **Inisialisasi:** Membuat objek dari class `Point` dan memanggil method `print` untuk mencetak koordinat.

### Perbandingan:
- **C:** Menggunakan struct dan tidak mendukung fungsi anggota (member functions).
- **C++:** Memiliki class yang mendukung enkapsulasi dan metode anggota (member functions) untuk lebih baik memodelkan data.

## 1.6. Kesimpulan
C++ memperluas kemampuan C dengan menambahkan fitur OOP, manajemen memori yang lebih baik, dan berbagai fitur lainnya yang membuatnya lebih cocok untuk pengembangan perangkat lunak yang kompleks. Sementara C sering kali masih digunakan untuk pemrograman sistem yang rendah tingkatnya, C++ memberikan fleksibilitas yang lebih besar untuk aplikasi yang lebih modern.
