**Abstract Data Type** atau ADT adalah konsep dasar dalam ilmu komputer yang berfokus pada bagaimana data dan operasi terkait dapat diakses tanpa mengungkapkan detail implementasinya. ADT memungkinkan kita untuk memisahkan logika bisnis dari implementasi teknis, yang membantu dalam pengelolaan dan pemeliharaan kode.

Sebagai contoh, ADT dapat diimplementasikan dalam berbagai bentuk, seperti struktur data (array, linked list, dll.), atau tipe data kompleks seperti struct dalam C++. Pada dasarnya, ADT hanya mendeskripsikan "apa" yang dapat dilakukan, bukan "bagaimana" caranya.

## 13.1. Apa Itu Abstract Data Type?

ADT adalah tipe data di mana hanya operasi yang dapat dilakukan pada data yang ditentukan, bukan cara bagaimana operasi itu diimplementasikan. Dalam hal ini, pengguna ADT hanya peduli tentang bagaimana mereka bisa memanipulasi data melalui fungsi-fungsi yang disediakan, tanpa mengetahui detail bagaimana data tersebut disimpan.

## 13.2. Struct Sebagai Implementasi ADT

Salah satu cara untuk mengimplementasikan ADT di C++ adalah dengan menggunakan **struct**. Struct adalah tipe data pengguna yang memungkinkan kita untuk mengelompokkan beberapa variabel di bawah satu nama.

Misalkan kita akan membuat sebuah ADT untuk menyimpan data **Mahasiswa**, di mana ADT ini memiliki beberapa properti seperti nama, usia, dan nilai. Selain itu, kita juga akan menyediakan beberapa operasi yang dapat dilakukan pada data ini.

### 13.2.1. Deklarasi Struct Mahasiswa

Pertama, kita buat struct `Mahasiswa` yang berisi atribut-atribut dasar mahasiswa seperti `nama`, `usia`, dan `nilai`. Ini adalah bentuk sederhana dari ADT yang hanya mendeklarasikan tipe data dan atribut yang bisa dimiliki.

```cpp
#include <iostream>
#include <string>
using namespace std;

// Definisi struct Mahasiswa sebagai ADT
struct Mahasiswa {
    string nama;
    int usia;
    float nilai;
};
```

Pada contoh ini, kita mendefinisikan ADT **Mahasiswa** dengan tiga atribut:
- `nama`: untuk menyimpan nama mahasiswa,
- `usia`: untuk menyimpan usia mahasiswa,
- `nilai`: untuk menyimpan nilai mahasiswa.

### 13.2.2. Fungsi Operasi untuk ADT Mahasiswa

Selanjutnya, kita akan membuat beberapa fungsi operasi yang memungkinkan kita untuk berinteraksi dengan data dalam ADT **Mahasiswa**. Ini merupakan bagian penting dari ADT, karena fungsi ini yang akan digunakan untuk berinteraksi dengan data tanpa perlu mengetahui bagaimana data diimplementasikan.

1. **Fungsi untuk mengisi data mahasiswa:**

```cpp
void setMahasiswa(Mahasiswa &mhs, string nama, int usia, float nilai) {
    mhs.nama = nama;
    mhs.usia = usia;
    mhs.nilai = nilai;
}
```

- Fungsi `setMahasiswa` digunakan untuk mengisi atribut-atribut dari struct **Mahasiswa**. Fungsi ini menerima parameter berupa referensi ke struct **Mahasiswa** serta nilai untuk diisikan ke dalam atribut-atributnya.

2. **Fungsi untuk menampilkan data mahasiswa:**

```cpp
void displayMahasiswa(const Mahasiswa &mhs) {
    cout << "Nama: " << mhs.nama << endl;
    cout << "Usia: " << mhs.usia << " tahun" << endl;
    cout << "Nilai: " << mhs.nilai << endl;
}
```

- Fungsi `displayMahasiswa` digunakan untuk menampilkan data mahasiswa. Ia mengambil parameter berupa referensi const ke struct **Mahasiswa** agar data tersebut tidak diubah selama proses menampilkan.

### 13.2.3. Implementasi Lengkap

Berikut ini adalah contoh implementasi lengkap dari ADT **Mahasiswa**:

```cpp
#include <iostream>
#include <string>
using namespace std;

// Definisi struct Mahasiswa sebagai ADT
struct Mahasiswa {
    string nama;
    int usia;
    float nilai;
};

// Fungsi untuk mengisi data mahasiswa
void setMahasiswa(Mahasiswa &mhs, string nama, int usia, float nilai) {
    mhs.nama = nama;
    mhs.usia = usia;
    mhs.nilai = nilai;
}

// Fungsi untuk menampilkan data mahasiswa
void displayMahasiswa(const Mahasiswa &mhs) {
    cout << "Nama: " << mhs.nama << endl;
    cout << "Usia: " << mhs.usia << " tahun" << endl;
    cout << "Nilai: " << mhs.nilai << endl;
}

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
> - Pada kode di atas, kita mendefinisikan ADT **Mahasiswa** menggunakan `struct` yang memiliki tiga atribut: `nama`, `usia`, dan `nilai`.
> - Fungsi `setMahasiswa` digunakan untuk mengisi data ke dalam atribut-atribut tersebut.
> - Fungsi `displayMahasiswa` digunakan untuk menampilkan data mahasiswa.

**Output Program:**

```
Nama: Budi
Usia: 20 tahun
Nilai: 85.5
```

## 13.3. Manfaat Penggunaan ADT

1. **Modularitas:**
   Dengan menggunakan ADT, kode dapat dipecah menjadi beberapa modul yang lebih kecil dan lebih mudah dikelola. Misalnya, kita dapat memiliki ADT **Mahasiswa** di satu file terpisah dan menggunakan operasi yang didefinisikan di seluruh program.

2. **Abstraksi:**
   Penggunaan ADT memungkinkan kita untuk menyembunyikan detail implementasi dari pengguna ADT tersebut. Pengguna hanya perlu tahu bagaimana cara menggunakan ADT (melalui fungsi-fungsi yang tersedia), tanpa perlu tahu bagaimana detail data disimpan atau diolah.

3. **Penggunaan Ulang:**
   ADT dapat digunakan kembali dalam berbagai konteks tanpa perlu mengubah implementasi di setiap tempat. Kita hanya perlu mendeklarasikan dan menggunakan operasi yang tersedia pada ADT.

## 13.4. Kesimpulan

ADT memungkinkan kita untuk mengabstraksikan data dan operasi yang dilakukan pada data tersebut. Dalam C++, struct adalah salah satu cara yang efektif untuk mengimplementasikan ADT, karena ia memungkinkan kita untuk mengelompokkan beberapa variabel di bawah satu nama dan mengoperasikan data tersebut melalui fungsi-fungsi yang disediakan. Dengan menggunakan ADT, kita dapat menciptakan kode yang lebih modular, dapat digunakan ulang, dan lebih mudah dipelihara.