Pemrograman Berorientasi Objek (Object-Oriented Programming atau OOP) adalah paradigma pemrograman yang menggunakan "objek" untuk mendesain aplikasi dan program. Objek ini bisa berupa benda nyata seperti mobil atau manusia, atau konsep abstrak seperti sistem bank atau inventori produk. OOP mendasarkan struktur program pada kelas-kelas yang digunakan untuk membuat objek.

C++ mendukung OOP dengan menawarkan fitur seperti **kelas**, **pewarisan**, **polimorfisme**, dan **enkapsulasi**. Dalam bab ini, kita akan membahas konsep **kelas** dan **objek**, yang merupakan dasar dari OOP.

## 10.1. Konsep Dasar OOP

OOP memiliki empat pilar utama:
1. **Enkapsulasi (Encapsulation)**: Proses menyembunyikan detail implementasi suatu objek dari pengguna objek.
2. **Abstraksi (Abstraction)**: Menggunakan objek untuk mewakili konsep dunia nyata.
3. **Pewarisan (Inheritance)**: Mekanisme untuk membuat kelas baru berdasarkan kelas yang sudah ada.
4. **Polimorfisme (Polymorphism)**: Kemampuan suatu fungsi atau objek untuk memiliki bentuk yang berbeda.

## 10.2. Kelas dan Objek

**Kelas** adalah cetak biru atau template untuk membuat objek. Kelas mendefinisikan atribut (variabel) dan metode (fungsi) yang dimiliki oleh objek. Sedangkan **objek** adalah instansi nyata dari sebuah kelas. Setiap objek dari kelas yang sama memiliki atribut dan perilaku yang sama.

## 10.3. Membuat Kelas dan Objek

Untuk membuat kelas di C++, kita menggunakan kata kunci `class`, diikuti dengan nama kelas dan blok kode yang mendefinisikan atribut dan metodenya.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

class Mobil {
public:
    string merk;
    string model;
    int tahun;

    void perkenalkan() {
        cout << "Ini adalah " << merk << " " << model << " keluaran tahun " << tahun << endl;
    }
};

int main() {
    // Membuat objek dari kelas Mobil
    Mobil mobil1;
    mobil1.merk = "Toyota";
    mobil1.model = "Fortuner";
    mobil1.tahun = 2020;

    // Mengakses metode objek
    mobil1.perkenalkan();

    return 0;
}
```

> **Penjelasan:**
> - `class Mobil {}`: Mendefinisikan sebuah kelas bernama `Mobil` dengan atribut `merk`, `model`, dan `tahun`.
> - `void perkenalkan()` adalah metode yang dapat dipanggil oleh objek kelas `Mobil`.
> - `Mobil mobil1;` mendeklarasikan objek bernama `mobil1` dari kelas `Mobil`.
> - `mobil1.merk = "Toyota";` adalah cara kita mengakses dan menetapkan nilai pada atribut objek.

**Output:**
```
Ini adalah Toyota Fortuner keluaran tahun 2020
```

## 10.4. Konstruktor (Constructor)

Konstruktor adalah metode khusus yang dipanggil secara otomatis ketika objek dari kelas dibuat. Konstruktor berguna untuk menginisialisasi objek dengan nilai awal.

**Contoh dengan Konstruktor:**
```cpp
#include <iostream>
using namespace std;

class Mobil {
public:
    string merk;
    string model;
    int tahun;

    // Konstruktor
    Mobil(string m, string mod, int t) {
        merk = m;
        model = mod;
        tahun = t;
    }

    void perkenalkan() {
        cout << "Ini adalah " << merk << " " << model << " keluaran tahun " << tahun << endl;
    }
};

int main() {
    // Membuat objek menggunakan konstruktor
    Mobil mobil1("Toyota", "Fortuner", 2020);
    mobil1.perkenalkan();

    return 0;
}
```

> **Penjelasan:**
> - Konstruktor `Mobil(string m, string mod, int t)` dipanggil saat objek `mobil1` dibuat, sehingga kita dapat langsung menginisialisasi nilai `merk`, `model`, dan `tahun`.
> - Konstruktor tidak memiliki tipe kembalian dan namanya selalu sama dengan nama kelas.

## 10.5. Akses Modifier: `public`, `private`, dan `protected`

Di C++, atribut dan metode dalam kelas dapat memiliki tiga akses modifier:
1. **Public**: Dapat diakses dari mana saja (di dalam atau di luar kelas).
2. **Private**: Hanya dapat diakses dari dalam kelas itu sendiri.
3. **Protected**: Dapat diakses dari kelas itu sendiri dan kelas turunan (akan dibahas lebih lanjut dalam pewarisan).

**Contoh Penggunaan `private`:**
```cpp
#include <iostream>
using namespace std;

class Mobil {
private:
    string merk;  // Atribut ini tidak bisa diakses dari luar kelas

public:
    void setMerk(string m) {
        merk = m;
    }

    string getMerk() {
        return merk;
    }
};

int main() {
    Mobil mobil1;
    mobil1.setMerk("Toyota");
    cout << "Merk mobil: " << mobil1.getMerk() << endl;

    return 0;
}
```

> **Penjelasan:**
> - Atribut `merk` di dalam kelas `Mobil` adalah `private`, sehingga tidak dapat diakses langsung dari luar kelas.
> - Metode `setMerk` dan `getMerk` digunakan untuk mengatur dan mendapatkan nilai `merk`. Ini adalah contoh **enkapsulasi**, di mana detail implementasi disembunyikan dari pengguna objek.

**Output:**
```
Merk mobil: Toyota
```

## 10.6. Contoh Program Lengkap Kelas dan Objek

Berikut ini contoh program yang lebih kompleks, yang menunjukkan penggunaan kelas, konstruktor, dan akses modifier.

```cpp
#include <iostream>
using namespace std;

// Mendefinisikan kelas Buku
class Buku {
private:
    string judul;
    string pengarang;
    int tahunTerbit;

public:
    // Konstruktor
    Buku(string j, string p, int t) {
        judul = j;
        pengarang = p;
        tahunTerbit = t;
    }

    // Fungsi untuk menampilkan informasi buku
    void tampilkanInfo() {
        cout << "Judul: " << judul << endl;
        cout << "Pengarang: " << pengarang << endl;
        cout << "Tahun Terbit: " << tahunTerbit << endl;
    }
};

int main() {
    // Membuat objek buku
    Buku buku1("Belajar C++", "John Doe", 2021);
    Buku buku2("Pemrograman Berorientasi Objek", "Jane Doe", 2020);

    // Menampilkan informasi buku
    buku1.tampilkanInfo();
    buku2.tampilkanInfo();

    return 0;
}
```

> **Penjelasan:**
> - Kelas `Buku` memiliki atribut `judul`, `pengarang`, dan `tahunTerbit`, yang diinisialisasi melalui konstruktor.
> - Objek `buku1` dan `buku2` dari kelas `Buku` masing-masing memiliki informasi yang berbeda, dan kita menggunakan metode `tampilkanInfo()` untuk menampilkan informasi tersebut.

**Output:**
```
Judul: Belajar C++
Pengarang: John Doe
Tahun Terbit: 2021
Judul: Pemrograman Berorientasi Objek
Pengarang: Jane Doe
Tahun Terbit: 2020
```

## 10.7. Kesimpulan

Pemrograman berorientasi objek (OOP) adalah pendekatan pemrograman yang efektif dalam C++ untuk membuat program yang modular, mudah dipelihara, dan dapat di-reuse. Kelas dan objek adalah komponen fundamental dari OOP, dan dengan memanfaatkan akses modifier seperti `public` dan `private`, kita dapat mengontrol akses ke data dalam kelas. Selain itu, menggunakan konstruktor membuat inisialisasi objek menjadi lebih efisien.

Chapter ini mengajarkan dasar-dasar OOP, dan pada chapter berikutnya, kita akan membahas fitur-fitur OOP yang lebih kompleks seperti pewarisan dan polimorfisme.