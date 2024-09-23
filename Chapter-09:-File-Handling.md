File handling adalah teknik yang digunakan untuk bekerja dengan file dalam pemrograman. Di C++, kita dapat membaca data dari file dan menulis data ke file menggunakan beberapa fungsi bawaan dalam pustaka standar. Pengolahan file penting karena memungkinkan program untuk menyimpan data secara permanen di luar memori (RAM) dan digunakan kembali setelah program dijalankan kembali.

Dalam C++, file handling dilakukan melalui pustaka `<fstream>`, yang menyediakan tiga kelas utama:
- `ifstream`: untuk membaca file (input file stream),
- `ofstream`: untuk menulis ke file (output file stream),
- `fstream`: untuk membaca dan menulis ke file.

## 9.1. Membuka dan Menutup File

Untuk bekerja dengan file, langkah pertama adalah membuka file dengan memberikan nama file dan mode akses. Setelah selesai bekerja dengan file, sangat penting untuk menutup file agar tidak terjadi kehilangan data atau korupsi file.

### 9.1.1. Membuka File untuk Membaca

**Contoh:**
```cpp
#include <iostream>
#include <fstream>  // Menggunakan pustaka file stream

using namespace std;

int main() {
    ifstream inputFile("data.txt");  // Membuka file untuk membaca
    string data;

    if (inputFile.is_open()) {
        while (getline(inputFile, data)) {  // Membaca setiap baris dari file
            cout << data << endl;  // Menampilkan isi file ke layar
        }
        inputFile.close();  // Menutup file setelah selesai
    } else {
        cout << "File tidak ditemukan!" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `ifstream inputFile("data.txt");` membuka file `data.txt` untuk dibaca.
> - Fungsi `getline(inputFile, data)` membaca file baris demi baris dan menyimpan setiap baris ke variabel `data`.
> - Setelah selesai membaca, file ditutup menggunakan `inputFile.close()`.

### 9.1.2. Membuka File untuk Menulis

**Contoh:**
```cpp
#include <iostream>
#include <fstream>

using namespace std;

int main() {
    ofstream outputFile("output.txt");  // Membuka file untuk menulis

    if (outputFile.is_open()) {
        outputFile << "Halo, dunia!" << endl;  // Menulis data ke file
        outputFile << "Ini adalah contoh menulis ke file." << endl;
        outputFile.close();  // Menutup file setelah selesai
    } else {
        cout << "Gagal membuka file!" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `ofstream outputFile("output.txt");` membuka (atau membuat) file `output.txt` untuk menulis.
> - `outputFile << "data"` menulis teks ke dalam file.
> - Setelah menulis selesai, file ditutup menggunakan `outputFile.close()`.

## 9.2. Mode Akses File

C++ menyediakan berbagai mode untuk membuka file. Beberapa mode yang paling umum digunakan adalah:
- `ios::in`: membuka file untuk dibaca.
- `ios::out`: membuka file untuk ditulis (jika file sudah ada, isinya akan dihapus).
- `ios::app`: membuka file untuk menulis pada akhir file (menambah data tanpa menghapus konten sebelumnya).
- `ios::binary`: membuka file dalam mode biner, yang berguna untuk file non-teks seperti gambar atau dokumen yang terkompresi.

**Contoh Menambah Data ke File:**
```cpp
#include <iostream>
#include <fstream>

using namespace std;

int main() {
    ofstream outputFile("output.txt", ios::app);  // Membuka file dengan mode append

    if (outputFile.is_open()) {
        outputFile << "Data tambahan di akhir file." << endl;
        outputFile.close();  // Menutup file setelah selesai
    } else {
        cout << "Gagal membuka file!" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - `ios::app` memastikan data baru akan ditambahkan di akhir file tanpa menghapus isi file yang sudah ada.

## 9.3. Membaca dan Menulis File Biner

Selain file teks, kita juga dapat bekerja dengan file biner. File biner berisi data dalam format yang tidak dapat dibaca langsung oleh manusia (misalnya file gambar atau dokumen biner).

### 9.3.1. Menulis ke File Biner

**Contoh:**
```cpp
#include <iostream>
#include <fstream>

using namespace std;

int main() {
    ofstream outputFile("data.bin", ios::binary);  // Membuka file biner untuk menulis

    int angka = 1234;
    outputFile.write(reinterpret_cast<char*>(&angka), sizeof(angka));  // Menulis data biner
    outputFile.close();

    return 0;
}
```

> **Penjelasan:**
> - `ofstream outputFile("data.bin", ios::binary);` membuka file biner untuk menulis.
> - `outputFile.write(reinterpret_cast<char*>(&angka), sizeof(angka));` menulis data integer ke file dalam format biner.

### 9.3.2. Membaca dari File Biner

**Contoh:**
```cpp
#include <iostream>
#include <fstream>

using namespace std;

int main() {
    ifstream inputFile("data.bin", ios::binary);  // Membuka file biner untuk membaca

    int angka;
    inputFile.read(reinterpret_cast<char*>(&angka), sizeof(angka));  // Membaca data biner
    inputFile.close();

    cout << "Angka yang dibaca: " << angka << endl;

    return 0;
}
```

> **Penjelasan:**
> - `inputFile.read(reinterpret_cast<char*>(&angka), sizeof(angka));` membaca data dari file biner ke variabel `angka`.

## 9.4. Kesalahan yang Mungkin Terjadi dalam File Handling

Ada beberapa kesalahan umum yang bisa terjadi saat bekerja dengan file:
1. **File Tidak Ada**: Jika file yang akan dibuka untuk membaca tidak ditemukan, maka operasi akan gagal.
   - Solusi: Periksa apakah file sudah ada dan jalur file sudah benar.
   
2. **Gagal Menulis ke File**: Jika kita tidak memiliki izin untuk menulis ke file, atau perangkat penyimpanan penuh, operasi menulis akan gagal.
   - Solusi: Pastikan memiliki izin yang cukup dan ruang penyimpanan tersedia.

3. **Memory Leak**: Lupa menutup file setelah selesai bekerja dapat menyebabkan penggunaan memori yang tidak efisien dan memperlambat sistem.
   - Solusi: Selalu panggil metode `close()` setelah selesai bekerja dengan file.

## 9.5. Contoh Program File Handling Lengkap

Berikut adalah contoh program yang menggabungkan pembacaan dan penulisan file:

```cpp
#include <iostream>
#include <fstream>

using namespace std;

int main() {
    // Menulis ke file
    ofstream outputFile("data.txt");

    if (outputFile.is_open()) {
        outputFile << "Ini adalah baris pertama." << endl;
        outputFile << "Ini adalah baris kedua." << endl;
        outputFile.close();
    } else {
        cout << "Gagal membuka file untuk menulis!" << endl;
    }

    // Membaca dari file
    ifstream inputFile("data.txt");
    string data;

    if (inputFile.is_open()) {
        while (getline(inputFile, data)) {
            cout << data << endl;
        }
        inputFile.close();
    } else {
        cout << "Gagal membuka file untuk membaca!" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Program ini pertama-tama menulis dua baris teks ke file `data.txt`, kemudian membacanya kembali dan menampilkan isinya ke layar.

**Output:**
```
Ini adalah baris pertama.
Ini adalah baris kedua.
```

## 9.6. Kesimpulan

File handling adalah konsep penting dalam pemrograman yang memungkinkan kita untuk menyimpan dan mengelola data secara permanen. Dengan menggunakan pustaka `<fstream>`, kita dapat membaca dari dan menulis ke file dengan mudah. Menguasai teknik file handling, termasuk cara kerja dengan file teks dan file biner, akan sangat berguna dalam membuat aplikasi yang lebih kompleks dan mampu berinteraksi dengan data secara efektif.