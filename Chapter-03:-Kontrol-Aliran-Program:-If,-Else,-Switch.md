Kontrol aliran program adalah fitur penting dalam bahasa pemrograman C++ yang memungkinkan kita mengatur jalannya eksekusi berdasarkan kondisi tertentu. Dalam chapter ini, kita akan membahas penggunaan pernyataan **if**, **else**, dan **switch** yang digunakan untuk membuat keputusan di dalam program.

## 3.1. Pernyataan If

Pernyataan `if` digunakan untuk mengeksekusi blok kode hanya jika kondisi tertentu terpenuhi (bernilai **true**).

**Sintaks:**
```cpp
if (kondisi) {
    // Blok kode yang dieksekusi jika kondisi bernilai true
}
```

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka = 10;

    if (angka > 5) {
        cout << "Angka lebih besar dari 5" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Jika nilai `angka` lebih besar dari 5, pernyataan di dalam blok `if` akan dieksekusi dan mencetak "Angka lebih besar dari 5".
> - Jika kondisi tidak terpenuhi, kode di dalam blok `if` tidak dijalankan.

## 3.2. Pernyataan If-Else

Pernyataan **if-else** digunakan ketika kita ingin mengeksekusi satu blok kode jika kondisi terpenuhi dan blok kode lain jika kondisi tersebut tidak terpenuhi.

**Sintaks:**
```cpp
if (kondisi) {
    // Blok kode yang dieksekusi jika kondisi bernilai true
} else {
    // Blok kode yang dieksekusi jika kondisi bernilai false
}
```

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka = 3;

    if (angka > 5) {
        cout << "Angka lebih besar dari 5" << endl;
    } else {
        cout << "Angka kurang dari atau sama dengan 5" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Jika nilai `angka` lebih besar dari 5, maka pesan "Angka lebih besar dari 5" akan dicetak.
> - Jika tidak, maka pesan "Angka kurang dari atau sama dengan 5" yang dicetak.

## 3.3. Pernyataan If-Else If-Else

Dalam situasi di mana lebih dari dua kemungkinan kondisi, kita dapat menggunakan kombinasi **if-else if-else** untuk mengevaluasi beberapa kondisi secara berurutan.

**Sintaks:**
```cpp
if (kondisi1) {
    // Blok kode dieksekusi jika kondisi1 true
} else if (kondisi2) {
    // Blok kode dieksekusi jika kondisi1 false dan kondisi2 true
} else {
    // Blok kode dieksekusi jika semua kondisi false
}
```

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int nilai = 75;

    if (nilai >= 90) {
        cout << "Nilai A" << endl;
    } else if (nilai >= 75) {
        cout << "Nilai B" << endl;
    } else {
        cout << "Nilai C" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Jika nilai >= 90, maka "Nilai A" akan dicetak.
> - Jika nilai >= 75 tetapi kurang dari 90, "Nilai B" akan dicetak.
> - Jika tidak ada kondisi yang terpenuhi, "Nilai C" akan dicetak.

## 3.4. Pernyataan Switch

Pernyataan **switch** digunakan ketika kita ingin memeriksa nilai sebuah variabel terhadap beberapa kemungkinan nilai tetap. Ini memberikan alternatif yang lebih sederhana daripada menulis banyak pernyataan **if-else if**.

**Sintaks:**
```cpp
switch (ekspresi) {
    case nilai1:
        // Blok kode dieksekusi jika ekspresi == nilai1
        break;
    case nilai2:
        // Blok kode dieksekusi jika ekspresi == nilai2
        break;
    default:
        // Blok kode dieksekusi jika tidak ada nilai yang cocok
}
```

**Contoh:**
```cpp
#include <iostream>
using namespace std;

int main() {
    int hari = 3;

    switch (hari) {
        case 1:
            cout << "Senin" << endl;
            break;
        case 2:
            cout << "Selasa" << endl;
            break;
        case 3:
            cout << "Rabu" << endl;
            break;
        case 4:
            cout << "Kamis" << endl;
            break;
        case 5:
            cout << "Jumat" << endl;
            break;
        default:
            cout << "Hari tidak valid" << endl;
    }

    return 0;
}
```

> **Penjelasan:**
> - Dalam contoh ini, variabel `hari` diperiksa dengan menggunakan pernyataan `switch`.
> - Jika `hari` sama dengan 3, maka "Rabu" akan dicetak.
> - Jika tidak ada nilai yang cocok dengan `case`, maka blok `default` akan dieksekusi.

## 3.5. Kesimpulan

Pernyataan **if**, **else**, dan **switch** adalah alat penting dalam kontrol aliran program. Dengan menggunakan pernyataan ini, kita dapat membuat program yang fleksibel dan dinamis, yang dapat menyesuaikan perilaku berdasarkan berbagai kondisi.

- **If-else** cocok digunakan untuk kondisi logika kompleks dan multi-kondisi.
- **Switch** berguna untuk kondisi yang lebih sederhana dan lebih jelas jika berurusan dengan nilai tetap.

Dengan memahami bagaimana dan kapan menggunakan kontrol aliran program, Anda dapat membuat keputusan logis dalam kode yang memungkinkan program berjalan sesuai dengan skenario yang diinginkan.