# Latihan Polymorphism & OOP Java

Repositori ini berisi empat latihan utama untuk memahami konsep Object-Oriented Programming (OOP) dalam Java, mencakup polymorphism, abstract class, interface, serta contoh kesalahan umum dalam melakukan overriding.



## Daftar Latihan

### 1. Latihan 1 — Animal (Polymorphism Dasar)
**File:** `Latihan1Animal.java`

Latihan ini menunjukkan penggunaan polymorphism melalui inheritance.

Struktur kelas:
- `Animal` (superclass)
- `Dog` dan `Cat` (subclass)

Setiap subclass mengimplementasikan method `sound()` dengan cara berbeda.

**Konsep yang digunakan:**
- Upcasting: `Animal animal = new Dog();`
- Polymorphic call: `animal.sound();`
- Pemeriksaan tipe objek (`instanceof`)
- Downcasting aman: `(Dog) animal`

**Tujuan:**  
Memahami bagaimana objek subclass tetap dapat dipanggil melalui referensi superclass.



### 2. Latihan 2 — Shape (Abstract Class & Polymorphism)
**File:** `Latihan2Shape.java`

Latihan ini memperkenalkan penggunaan abstract class dalam Java.

Struktur kelas:
- `Shape` (abstract class)
- `Circle` dan `Rectangle` (subclass)

`Shape` mendefinisikan method abstract `getArea()`, yang wajib diimplementasikan oleh subclass.

**Konsep yang ditekankan:**
- Abstract class sebagai kerangka dasar
- Implementasi method abstract pada subclass
- Penggunaan array `Shape[]` berisi berbagai objek untuk menghitung total luas menggunakan runtime polymorphism



### 3. Latihan 3 — Payable (Interface)
**File:** `Latihan3Payable.java`

Latihan ini menjelaskan konsep interface dalam Java.

Interface `Payable` mendefinisikan:
- Method `getPayment()`

Diimplementasikan oleh:
- `Employee`
- `Invoice`

Program mengelola array objek yang semuanya bertipe `Payable`, kemudian menghitung total pembayarannya.

**Konsep utama:**
- Interface sebagai kontrak perilaku
- Polymorphism berbasis interface
- Implementasi method sesuai kontrak interface



### 4. Latihan 4 — Override Pitfall
**File:** `Latihan4OverridePitfall.java`

Latihan ini menunjukkan kesalahan umum saat melakukan overriding method.

Contoh kesalahan:
```java
class Base {
    public void f(int x) { }
}

class Sub extends Base {
    public void f(double x) { } // overload, bukan override
}
