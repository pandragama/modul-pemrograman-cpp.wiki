Penanganan kesalahan atau **exception handling** adalah mekanisme dalam C++ untuk menangani error atau kondisi tidak normal yang mungkin terjadi saat eksekusi program. Dengan menggunakan exception handling, program bisa "menangkap" dan merespon error, daripada langsung berhenti secara mendadak. Ini memungkinkan program lebih stabil dan lebih mudah di-debug.

## 12.1. Konsep Dasar Exception Handling

Di C++, **exception** adalah objek yang mewakili kesalahan atau kondisi abnormal. Ketika exception dilemparkan (throw), program akan mencari handler yang sesuai untuk menangkapnya (catch) dan kemudian menanganinya.

Exception handling menggunakan tiga kata kunci utama:
1. `try`: Blok yang berisi kode yang mungkin menimbulkan exception.
2. `throw`: Digunakan untuk "melemparkan" exception dari blok `try`.
3. `catch`: Blok yang menangkap dan menangani exception yang dilemparkan.

## 12.2. Sintaks Exception Handling

Berikut adalah contoh sederhana dari blok `try`, `throw`, dan `catch`:

```cpp
#include <iostream>
using namespace std;

int main() {
    int pembilang, penyebut, hasil;

    cout << "Masukkan pembilang: ";
    cin >> pembilang;
    cout << "Masukkan penyebut: ";
    cin >> penyebut;

    try {
        if (penyebut == 0) {
            throw "Pembagian dengan nol tidak diperbolehkan.";
        }
        hasil = pembilang / penyebut;
        cout << "Hasil: " << hasil << endl;
    }
    catch (const char* errorMsg) {
        cout << "Error: " << errorMsg << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `try`: Blok kode yang mungkin menimbulkan error ditempatkan di dalam blok `try`.
> - `throw`: Jika penyebut bernilai 0, program melemparkan string exception dengan pesan error.
> - `catch`: Blok ini menangkap exception dan mencetak pesan error.

**Output:**
```
Masukkan pembilang: 10
Masukkan penyebut: 0
Error: Pembagian dengan nol tidak diperbolehkan.
```

## 12.3. Menggunakan Multiple Catch

C++ memungkinkan kita untuk memiliki beberapa blok `catch`, sehingga kita bisa menangani berbagai jenis exception yang mungkin terjadi. Setiap exception tipe yang berbeda harus ditangani oleh `catch` yang sesuai.

**Contoh Multiple Catch:**

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        throw 100;  // Exception tipe integer
    }
    catch (int e) {
        cout << "Exception tipe integer: " << e << endl;
    }
    catch (...) {  // Catch-all handler
        cout << "Exception tipe lain." << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Di sini, exception tipe `int` ditangkap oleh blok `catch` yang sesuai.
> - `catch (...)` adalah handler "catch-all" yang menangkap semua tipe exception jika tidak ada blok `catch` yang lebih spesifik.

**Output:**
```
Exception tipe integer: 100
```

## 12.4. Standard Exception Class

C++ menyediakan serangkaian kelas exception standar yang bisa digunakan untuk menangani error secara umum. Beberapa di antaranya adalah:
- `std::exception`: Kelas dasar untuk semua exception standar.
- `std::runtime_error`: Digunakan untuk error yang terjadi pada saat runtime.
- `std::out_of_range`: Terjadi saat akses ke luar batas array atau container.
- `std::invalid_argument`: Terjadi jika argumen yang tidak valid diberikan ke fungsi.

Contoh menggunakan `std::exception`:

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

int main() {
    try {
        throw runtime_error("Terjadi kesalahan runtime.");
    }
    catch (const runtime_error& e) {
        cout << "Error: " << e.what() << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `runtime_error` adalah kelas exception yang berasal dari kelas dasar `std::exception`.
> - Metode `what()` mengembalikan string yang menjelaskan error yang terjadi.

**Output:**
```
Error: Terjadi kesalahan runtime.
```

## 12.5. Exception yang Ditentukan Pengguna

Selain exception bawaan, kita juga bisa mendefinisikan exception kita sendiri dengan membuat kelas exception. Ini berguna ketika kita ingin menangani kondisi error yang lebih spesifik di aplikasi kita.

**Contoh Exception yang Ditentukan Pengguna:**

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

// Kelas exception khusus
class PembagianDenganNol : public exception {
public:
    const char* what() const noexcept override {
        return "Error: Pembagian dengan nol!";
    }
};

int main() {
    int pembilang, penyebut;
    
    cout << "Masukkan pembilang: ";
    cin >> pembilang;
    cout << "Masukkan penyebut: ";
    cin >> penyebut;

    try {
        if (penyebut == 0) {
            throw PembagianDenganNol();
        }
        cout << "Hasil: " << pembilang / penyebut << endl;
    }
    catch (const PembagianDenganNol& e) {
        cout << e.what() << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Kelas `PembagianDenganNol` adalah exception yang ditentukan pengguna dan diturunkan dari kelas `std::exception`.
> - Ketika `penyebut` adalah 0, exception `PembagianDenganNol` dilemparkan.

**Output:**
```
Masukkan pembilang: 10
Masukkan penyebut: 0
Error: Pembagian dengan nol!
```

## 12.6. Menangkap Semua Exception

C++ juga memungkinkan penggunaan handler "catch-all" yang akan menangkap semua jenis exception yang mungkin tidak ditangani oleh blok `catch` yang lebih spesifik. Ini bisa dilakukan dengan menggunakan `catch (...)`.

**Contoh Handler Catch-All:**

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        throw 3.14;  // Melempar exception tipe double
    }
    catch (int e) {
        cout << "Exception tipe integer: " << e << endl;
    }
    catch (...) {
        cout << "Exception tidak diketahui." << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Blok `catch (...)` menangkap exception tipe apapun, termasuk yang tidak ditangani oleh blok `catch` lainnya.

**Output:**
```
Exception tidak diketahui.
```

## 12.7. Kesimpulan

Penanganan kesalahan (**exception handling**) adalah aspek penting dalam pembuatan program yang lebih aman dan stabil. Dengan menggunakan mekanisme `try`, `throw`, dan `catch`, kita bisa mengelola kesalahan dengan lebih baik tanpa menghentikan program secara tiba-tiba. C++ menyediakan kelas exception bawaan serta mendukung pembuatan exception yang ditentukan oleh pengguna, yang memberikan fleksibilitas dalam menangani berbagai kondisi error. Pada bab selanjutnya, kita akan membahas **Abstract Data Type (ADT)**, salah satu konsep penting dalam struktur data.