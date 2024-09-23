## Apa itu namespace?
<u>**Namespace** adalah fitur di C++ yang digunakan untuk mengorganisir kode dan mencegah terjadinya konflik penamaan.</u> Namespace memungkinkan kita mengelompokkan fungsi, kelas, dan variabel dalam suatu ruang lingkup tertentu, sehingga jika ada nama yang sama di namespace yang berbeda, mereka tidak akan bertabrakan.

### Mengapa menggunakan namespace?
Dalam proyek besar, terutama yang menggunakan banyak pustaka eksternal, sering kali ada kemungkinan beberapa fungsi atau kelas memiliki nama yang sama. Untuk menghindari konflik ini, namespace digunakan untuk membedakan satu elemen dengan elemen lain yang memiliki nama sama tetapi berasal dari ruang lingkup yang berbeda.

### Contoh penggunaan namespace:
```cpp
namespace myNamespace {
    int value = 10;
}

int value = 20;

int main() {
    std::cout << "Global value: " << value << std::endl;          // Output: 20
    std::cout << "myNamespace value: " << myNamespace::value << std::endl;  // Output: 10
    return 0;
}
```

Dalam contoh ini, ada dua variabel bernama `value`, satu di dalam namespace `myNamespace` dan satu lagi di luar namespace tersebut. Dengan adanya namespace, kita dapat membedakan variabel yang ingin diakses.

### Hubungan dengan `std::`
`std` adalah namespace yang digunakan untuk menampung semua elemen dari **C++ Standard Library**, seperti kelas `std::string`, fungsi `std::cout`, dan lainnya. Ketika kita menulis kode seperti `std::string`, kita mengakses `string` dari dalam namespace `std`.

### Best Practice:
- Sebaiknya **hindari** penggunaan `using namespace std;` secara global karena dapat menyebabkan konflik nama, terutama dalam proyek besar atau kolaboratif.
  
   **Kurang baik:**
   ```cpp
   using namespace std;
   string name = "John";  // Tidak direkomendasikan untuk proyek besar
   ```

- Gunakan `std::` secara eksplisit atau buat *namespace alias* yang jelas untuk menjaga kode tetap bersih dan aman dari konflik nama.

   **Lebih baik:**
   ```cpp
   std::string name = "John";  // Lebih aman dan terstruktur
   ```

Dengan pemahaman ini, namespace membantu menghindari kebingungan saat ada banyak fungsi atau kelas dengan nama yang sama di proyek yang berbeda atau menggunakan pustaka eksternal yang berbeda.