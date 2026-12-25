# Panduan Lengkap Menjalankan Halaman Web

Halo! File ini dibuat supaya kamu bisa membuka, mencoba, bahkan mengedit halaman web ini di komputer atau laptop sendiri tanpa bingung.

**Kabar baiknya:** Karena semuanya cuma pakai file `.html`, kamu **nggak perlu** instal bahasa pemrograman, server, database, atau aplikasi ribet lainnya. Cukup pakai apa yang sudah ada di komputermu sekarang!

---

## 1. Persiapan (Apa yang Dibutuhkan?)

Sebelum mulai, pastikan kamu punya dua hal ini:

1. **Browser (Wajib):** Pasti sudah ada di komputermu. Bisa pakai **Google Chrome**, **Mozilla Firefox**, **Microsoft Edge**, atau **Safari** (kalau pakai Mac).
2. **Text Editor (Opsional, buat kalau mau edit kode):**
   * Kalau baru pertama kali coba, pakai **Notepad** (Windows) atau **TextEdit** (Mac) juga sudah cukup.
   * Kalau mau lebih nyaman karena ada warna-warni kodenya, direkomendasikan download [Visual Studio Code (VS Code)](https://code.visualstudio.com/) — gratis dan ringan.

---

## 2. Cara Download File dari GitHub

Kalau kamu melihat halaman ini di GitHub, ikuti langkah ini untuk menyimpan filenya ke komputermu:

1. Gulir (scroll) ke bagian paling atas halaman ini.
2. Cari dan klik tombol berwarna hijau bertuliskan **`<> Code`**.
3. Di menu kecil yang muncul, klik **`Download ZIP`**.
4. Tunggu beberapa detik sampai file selesai terdownload. Biasanya file akan otomatis masuk ke folder **`Downloads`** di komputermu.

---

## 3. Cara Ekstrak (Unzip) File

**Penting banget:** Jangan langsung membuka file dari dalam ZIP ya! Kita harus mengeluarkannya dulu (ekstrak) supaya semua file berfungsi normal.

* **Kalau pakai Windows:**
  1. Buka **File Explorer** (ikon folder warna kuning) dan masuk ke folder **`Downloads`**.
  2. Cari file `.zip` yang baru saja didownload.
  3. **Klik kanan** file tersebut, lalu pilih **`Extract All...`**.
  4. Klik tombol **`Extract`** di jendela yang muncul. Folder baru yang sudah terbuka akan otomatis muncul.

* **Kalau pakai Mac (macOS):**
  1. Buka **Finder** dan masuk ke folder **`Downloads`**.
  2. **Klik dua kali** file `.zip` tersebut. Mac akan otomatis mengekstraknya menjadi folder baru di sebelahnya.

---

## 4. Cara Membuka Halaman Web

Sekarang folder sudah siap! Ada dua cara gampang buat membukanya:

### Cara A: Klik Dua Kali (Paling Gampang)
1. Buka folder hasil ekstrak tadi.
2. Cari file yang berakhiran **`.html`** (biasanya bernama **`index.html`** dan ikonnya mirip ikon browser kamu).
3. **Klik dua kali** file tersebut.
4. Selesai! Halaman web akan langsung terbuka di browser kamu.

### Cara B: Tarik dan Lepas (Drag & Drop)
1. Buka browser kamu (misalnya Chrome) sampai muncul tab baru yang kosong.
2. Buka folder hasil ekstrak secara berdampingan.
3. Klik dan tahan file **`.html`**, lalu seret (tarik) ke tengah-tengah jendela browser, kemudian lepas.

---

## 5. Cara Edit Kode (Kalau Mau Coba Ubah-ubah)

Penasaran dan mau coba ganti tulisan atau warna? Ikuti langkah ini:

1. **Klik kanan** file `.html` yang tadi.
2. Pilih **`Open with`** -> lalu pilih **`Visual Studio Code`** (atau **`Notepad`**).
   * *Catatan di Windows:* Kalau Notepad/VS Code nggak kelihatan, klik **`Choose another app`**, cari aplikasinya, lalu klik **`Just once`** (supaya pas diklik dua kali nanti tetap kebuka di browser).
3. Ubah teks atau kode yang kamu mau.
4. **Jangan lupa di-Save!** Tekan **`Ctrl + S`** (Windows) atau **`Cmd + S`** (Mac).
5. Kembali ke jendela browser yang tadi terbuka.
6. Tekan tombol **`F5`** atau **`Ctrl + R`** (`Cmd + R` di Mac) untuk me-refresh halaman dan melihat hasil perubahanmu.

---

## 6. Kalau Ada Kendala (Troubleshooting)

* **Tampilan malah jadi teks kode panjang, bukan halaman web:**
  Berarti file `.html`-nya terbuka pakai Text Editor, bukan Browser.
  **Solusinya:** Klik kanan file `.html` -> pilih **`Open with`** -> pilih **`Google Chrome`** (atau browser lain yang kamu pakai).

* **Gambar nggak muncul atau tampilannya berantakan:**
  Biasanya ini terjadi karena kamu membuka file langsung dari dalam `.zip`, atau memindahkan file `.html` keluar dari foldernya.
  **Solusinya:** Pastikan file `.zip` sudah diekstrak dengan benar, dan biarkan semua file (seperti folder gambar atau CSS jika ada) tetap berada satu tempat di dalam folder yang sama.

* **Sudah diedit tapi pas di-refresh nggak berubah:**
  1. Cek di Text Editor, apakah filenya sudah disimpan? (Di VS Code, kalau masih ada **titik putih/bulat** di samping nama file di tab atas, berarti belum ke-save. Tekan `Ctrl + S`).
  2. Pastikan file yang kamu buka di browser sama dengan file yang sedang kamu edit di Text Editor (jangan sampai ada dua folder berbeda).

* **Ekstensi `.html` nggak kelihatan di belakang nama file:**
  Itu wajar karena pengaturan bawaan komputer kadang menyembunyikannya. Cari saja file yang ada tulisan tipenya **`HTML Document`** atau ikonnya berupa logo browser kamu.

---

Kalau masih ada langkah yang bikin bingung atau ketemu error lain, jangan ragu buat tanya langsung di bagian **Issues** ya!