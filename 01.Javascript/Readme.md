Markdown

## 🧭 Kelompok 1: Fondasi Utama (Dasar Pengambilan Keputusan & Data)

Ini adalah blok kode paling awal untuk mengatur bagaimana data disimpan, diolah, dan bagaimana komputer mengambil keputusan.

### 1. Variabel (`const` & `let`)
Tempat menyimpan data di memori.
* `const`: Nilainya tetap (tidak bisa diubah setelah dideklarasikan).
* `let`: Nilainya bisa diubah-ubah di tengah jalan.
```javascript
const namaNegara = "Japan"; // Tetap
let tabungan = 5000000;    // Bisa berubah

2. Pengambil Keputusan (if-else & switch)

Menentukan arah jalannya kode berdasarkan kondisi tertentu.
JavaScript

// if-else klasik
if (tabungan >= 10000000) {
  console.log("Berangkat liburan!");
} else {
  console.log("Menabung lagi.");
}

// switch case (mencocokkan nilai spesifik)
let role = "creator";
switch(role) {
  case "admin": console.log("Akses penuh"); break;
  case "creator": console.log("Akses membuat konten"); break;
  default: console.log("Akses tamu");
}

3. Operator Ternary (? :)

Versi ringkas if-else satu baris, sangat populer di React.
JavaScript

let statusAkun = verified ? "Centang Biru" : "Biasa";

4. Perulangan (for & while)

Mengeksekusi tugas repetitif secara otomatis agar tidak menulis kode berulang kali.
JavaScript

// for loop (angka pasti)
for (let i = 1; i <= 3; i++) {
  console.log("Proses ke-" + i);
}

// while loop (selama kondisi true)
while (tabungan < 10000000) {
  tabungan += 1000000;
}

5. Fungsi / Wrapper Kode (function & Arrow =>)

Membungkus logika agar bisa dipanggil berulang kali di mana saja.
JavaScript

// Fungsi biasa
function hitungHutang(tidur, target) {
  return target - tidur;
}

// Arrow function modern (ES6)
const sapaUser = (nama) => `Halo ${nama}, selamat belajar!`;

📦 Kelompok 2: Struktur Data & Olah Data Modern

Cara menyusun data yang kompleks dan memanipulasinya tanpa merusak struktur aslinya.
6. Array [] & Object {}

    Array: Keranjang list data terurut.

    Object: Data yang memiliki pasangan nama kunci (key) dan nilai (value).

JavaScript

const listProyek = ["CV", "Tooltip", "Inventory"];
const profil = {
  username: "f_hajid",
  posts: 12,
  isVerified: true
};

7. Iterasi Array Modern (.map, .filter, .reduce)

Cara cepat mengolah isi array tanpa perlu menulis loop for konvensional.
JavaScript

const angka = [1, 2, 3, 4];

// .map() -> Mengubah semua elemen
const dikaliDua = angka.map(n => n * 2); // [2, 4, 6, 8]

// .filter() -> Menyaring elemen
const lebihDariDua = angka.filter(n => n > 2); // [3, 4]

// .reduce() -> Mengakumulasi nilai menjadi satu
const totalMalam = angka.reduce((total, n) => total + n, 0); // 10

8. Sintaksis Pintar (Destructuring & Spread ...)
JavaScript

// Destructuring (Membongkar isi object langsung ke variabel)
const { username, posts } = profil; 

// Spread Operator (Menyalin atau menggabungkan data)
const menuBaru = [...listProyek, "Portfolio-3D"];

🌐 Kelompok 3: Penghubung ke Tampilan Visual & Browser (Web APIs)

Bagian ini yang bertugas menghidupkan HTML dan CSS statis menjadi halaman web yang interaktif.
9. DOM Manipulation & Event Listener

Mencari elemen HTML, mendengarkan aksi user, lalu mengubah strukturnya secara langsung.
JavaScript

// Mengambil element berdasarkan id atau class
const buttonTema = document.querySelector("#btn-dark");
const teksJudul = document.getElementById("judul");

// Menunggu aksi klik dari user (Event Listener)
buttonTema.addEventListener("click", () => {
  document.body.classList.toggle("dark-mode"); // Mengubah CSS class di body
  teksJudul.innerText = "Tema Berhasil Diubah!"; // Mengubah teks HTML
});

10. Penyimpanan Browser (localStorage)

Menyimpan data di browser user agar tidak hilang saat halaman di-refresh atau di-tutup.
JavaScript

// Menyimpan data
localStorage.setItem("temaDipilih", "dark");

// Mengambil data kembali saat web dibuka lagi
const temaTerakhir = localStorage.getItem("temaDipilih");

11. Pengatur Waktu (setTimeout & setInterval)
JavaScript

// setTimeout: Jalankan tugas SEKALI setelah menunggu beberapa milidetik
setTimeout(() => {
  console.log("Munculkan pop-up setelah 3 detik");
}, 3000);

// setInterval: Jalankan tugas BERULANG-ULANG setiap interval waktu tertentu
setInterval(() => {
  console.log("Update jam digital tiap 1 detik");
}, 1000);

⚡ Kelompok 4: Fitur Tingkat Lanjut (Asynchronous & Arsitektur)

Digunakan saat aplikasi kita perlu berkomunikasi dengan dunia luar (seperti mengambil data internet, serverless cloudflare, dsb) tanpa membuat halaman web macet.
12. Async / Await & Fetch API

Mengambil data dari server eksternal (API) secara tidak sinkron (asynchronous).
JavaScript

async function sinkronisasiData() {
  try {
    // Menunggu (await) respons dari alamat API internet
    let respon = await fetch("[https://api.github.com/users/FHajid/repos](https://api.github.com/users/FHajid/repos)");
    let hasilJson = await respon.json();
    
    console.log("Data repo berhasil diambil:", hasilJson);
  } catch (error) {
    console.log("Koneksi gagal atau error:", error);
  }
}

13. Object-Oriented Programming (class)

Membuat cetakan (blueprint) objek terstruktur untuk sistem skala besar.
JavaScript

class MaterialBangunan {
  constructor(nama, stok) {
    this.nama = nama;
    this.stok = stok;
  }
  
  kurangiStok(jumlah) {
    this.stok -= jumlah;
  }
}

const semen = new MaterialBangunan("Semen Tiga Roda", 100);
semen.kurangiStok(5); // Stok sekarang 95