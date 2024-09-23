Dalam C++, `struct` dan `enum` adalah dua fitur yang berguna untuk mengelompokkan data dan mengelola informasi dengan lebih baik. `struct` memungkinkan kita untuk mengelompokkan berbagai tipe data menjadi satu kesatuan, sementara `enum` menyediakan cara untuk membuat kumpulan konstanta dengan nama yang lebih deskriptif. Kedua fitur ini sangat penting untuk membuat struktur data yang lebih kompleks dan membantu dalam memodelkan objek dunia nyata.

## 8.1. `struct` (Struktur)

`struct` (struktur) adalah kumpulan data yang dapat terdiri dari berbagai tipe data, seperti integer, string, dan sebagainya. Ini adalah cara untuk mengelompokkan data yang berhubungan menjadi satu kesatuan.

### 8.1.1. Deklarasi dan Inisialisasi `struct`

Untuk mendeklarasikan `struct`, kita menggunakan kata kunci `struct` diikuti dengan nama struktur dan deklarasi elemen-elemennya (disebut juga "anggota").

**Contoh Deklarasi:**
```cpp
struct Mahasiswa {
    string nama;
    int umur;
    float IPK;
};
```

Di sini, `Mahasiswa` adalah sebuah struktur yang memiliki tiga anggota: `nama` (tipe `string`), `umur` (tipe `int`), dan `IPK` (tipe `float`).

### 8.1.2. Inisialisasi dan Penggunaan `struct`

Setelah kita mendeklarasikan struktur, kita bisa membuat objek dari struktur tersebut dan mengakses anggotanya.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

struct Mahasiswa {
    string nama;
    int umur;
    float IPK;
};

int main() {
    Mahasiswa mhs1;  // Membuat objek dari struct Mahasiswa

    // Menginisialisasi anggota struct
    mhs1.nama = "Andi";
    mhs1.umur = 20;
    mhs1.IPK = 3.75;

    // Menampilkan nilai anggota
    cout << "Nama: " << mhs1.nama << endl;
    cout << "Umur: " << mhs1.umur << endl;
    cout << "IPK: " << mhs1.IPK << endl;

    return 0;
}
```

**Output:**
```
Nama: Andi
Umur: 20
IPK: 3.75
```

> **Penjelasan:**
> - `mhs1` adalah objek dari struktur `Mahasiswa`.
> - Anggota dari `struct` diakses menggunakan tanda titik (`.`) seperti `mhs1.nama`, `mhs1.umur`, dan `mhs1.IPK`.

### 8.1.3. Menggunakan `struct` sebagai Parameter Fungsi

Kita juga dapat menggunakan `struct` sebagai parameter fungsi. Ini sangat berguna jika kita ingin memproses kumpulan data yang terstruktur.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

struct Mahasiswa {
    string nama;
    int umur;
    float IPK;
};

void tampilkanData(Mahasiswa mhs) {
    cout << "Nama: " << mhs.nama << endl;
    cout << "Umur: " << mhs.umur << endl;
    cout << "IPK: " << mhs.IPK << endl;
}

int main() {
    Mahasiswa mhs1 = {"Budi", 21, 3.9};

    tampilkanData(mhs1);

    return 0;
}
```

> **Penjelasan:**
> - Di sini, fungsi `tampilkanData` menerima parameter berupa objek `Mahasiswa` dan menampilkan datanya.

### 8.1.4. Struct dalam Array

Kita juga bisa menyimpan objek `struct` dalam array, yang berguna saat kita memiliki kumpulan objek yang serupa.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

struct Mahasiswa {
    string nama;
    int umur;
    float IPK;
};

int main() {
    Mahasiswa daftarMhs[2] = {
        {"Citra", 22, 3.8},
        {"Dedi", 23, 3.7}
    };

    for (int i = 0; i < 2; i++) {
        cout << "Nama: " << daftarMhs[i].nama << endl;
        cout << "Umur: " << daftarMhs[i].umur << endl;
        cout << "IPK: " << daftarMhs[i].IPK << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `daftarMhs` adalah array yang berisi dua objek `Mahasiswa`.
> - Kita menggunakan loop untuk menampilkan informasi setiap mahasiswa.

## 8.2. `enum` (Enumerasi)

`enum` (enumerasi) adalah tipe data yang digunakan untuk membuat sekumpulan nilai konstan yang diberi nama. Enumerasi memberikan cara yang lebih mudah dan deskriptif untuk mendefinisikan variabel yang hanya dapat memiliki beberapa nilai tetap.

### 8.2.1. Deklarasi `enum`

`enum` mendefinisikan kumpulan nilai integer konstan dengan nama yang lebih deskriptif.

**Contoh:**
```cpp
enum Hari {Senin, Selasa, Rabu, Kamis, Jumat, Sabtu, Minggu};
```

Di sini, `Hari` adalah tipe enumerasi, dan nilai-nilai `Senin`, `Selasa`, ..., `Minggu` secara otomatis diberi nilai integer mulai dari 0.

### 8.2.2. Penggunaan `enum`

Kita dapat menggunakan `enum` untuk mendeklarasikan variabel yang hanya bisa memiliki nilai dari sekumpulan konstanta yang telah didefinisikan.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

enum Hari {Senin, Selasa, Rabu, Kamis, Jumat, Sabtu, Minggu};

int main() {
    Hari hariIni = Rabu;

    if (hariIni == Rabu) {
        cout << "Hari ini adalah Rabu" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `Hari hariIni = Rabu;` mendeklarasikan variabel `hariIni` dengan tipe `Hari` dan memberikan nilai `Rabu`.
> - Kondisi `if` memeriksa apakah `hariIni` adalah `Rabu`.

**Output:**
```
Hari ini adalah Rabu
```

### 8.2.3. Mengubah Nilai `enum`

Secara default, nilai dari enumerasi dimulai dari 0, namun kita dapat menetapkan nilai tertentu pada anggota `enum`.

**Contoh:**
```cpp
enum Level {Rendah = 1, Sedang = 5, Tinggi = 10};
```

Di sini, `Rendah` memiliki nilai 1, `Sedang` memiliki nilai 5, dan `Tinggi` memiliki nilai 10.

## 8.3. Perbandingan `struct` dan `enum`

- **`struct`** digunakan untuk mengelompokkan berbagai tipe data menjadi satu kesatuan yang logis. Misalnya, sebuah objek `Mahasiswa` mungkin memiliki `nama`, `umur`, dan `IPK` yang semuanya memiliki tipe data berbeda.
- **`enum`** digunakan untuk mendefinisikan sekumpulan nilai konstan yang sering kali digunakan untuk merepresentasikan status atau kategori tertentu, seperti hari dalam seminggu atau level prioritas.

## 8.4. Contoh Kombinasi `struct` dan `enum`

Kita bisa mengkombinasikan penggunaan `struct` dan `enum` untuk membuat struktur data yang lebih kompleks dan kaya.

**Contoh:**
```cpp
#include <iostream>
using namespace std;

enum Status {Aktif, TidakAktif};

struct Mahasiswa {
    string nama;
    int umur;
    float IPK;
    Status status;
};

int main() {
    Mahasiswa mhs1 = {"Eka", 24, 3.6, Aktif};

    cout << "Nama: " << mhs1.nama << endl;
    cout << "Umur: " << mhs1.umur << endl;
    cout << "IPK: " << mhs1.IPK << endl;
    cout << "Status: " << (mhs1.status == Aktif ? "Aktif" : "Tidak Aktif") << endl;

    return 0;
}
```

> **Penjelasan:**
> - Di sini, `Mahasiswa` memiliki anggota tambahan `status` yang bertipe `Status`.
> - Nilai `status` ditentukan dari enumerasi `Status` yang bisa bernilai `Aktif` atau `TidakAktif`.

**Output:**
```
Nama: Eka
Umur: 24
IPK: 3.6
Status: Aktif
```

## 8.5. Kesimpulan

- `struct` adalah kumpulan variabel yang bisa memiliki berbagai tipe data. Ini berguna untuk memodelkan objek yang memiliki banyak atribut.
- `enum` adalah tipe data yang mendefinisikan kumpulan nilai konstan yang sering digunakan untuk status atau kategori tertentu.
- Dengan menggunakan `struct` dan `enum`, kita dapat membangun struktur data yang lebih kompleks dan mudah dipahami, serta memungkinkan pengelolaan data yang lebih terorganisir dan efisien.

`struct` dan `enum` adalah dasar untuk membangun struktur data yang lebih kompleks seperti linked list, tree, dan graph, yang akan dijelaskan pada pembahasan lanjutan mengenai struktur data di modul lainnya.