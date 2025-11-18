# Dokumentasi Arsitektur: ChillFinance (Modular OOP)

## Gambaran Umum

Proyek ini telah direfaktor dari satu file `app.js` prosedural menjadi arsitektur **Modular Object-Oriented Programming (OOP)**.

Tujuannya adalah **Separation of Concerns (Pemisahan Tugas)**:

- Setiap file (modul) kini berisi satu `Class` (Kelas).
- Setiap `Class` memiliki satu tanggung jawab utama (misalnya: hanya mengurus UI, hanya mengurus Auth, atau hanya mengurus Target).
- **Konsistensi Logika:** Versi Web ini kini memiliki aturan bisnis yang **sama ketatnya** dengan versi Python/Tkinter (GUI).

---

## Fitur & Aturan Bisnis (Logika Penting)

Aplikasi ini menerapkan beberapa aturan keuangan "Chill" namun disiplin:

### 1. Aturan Nabung ke Target (Strict Mode)

- **Tidak Boleh Berlebih:** Anda tidak bisa menabung melebihi nominal target yang ditetapkan.
- **Validasi:** Jika Anda mencoba menabung jumlah yang membuat saldo melebihi target, transaksi akan **DITOLAK** (bukan masuk ke saldo utama). Sistem akan memberitahu sisa nominal yang pas untuk mencapai target tersebut.

### 2. Aturan Penarikan Saldo Target (Smart Withdraw)

- **Batas Maksimal 30%:** Anda hanya diperbolehkan menarik maksimal **30%** dari saldo target saat ini dalam satu kali transaksi.
- **Cooldown 1 Tahun:** Setelah berhasil melakukan penarikan dari sebuah target, target tersebut akan **TERKUNCI** untuk penarikan selama **365 hari** (1 tahun). Anda tidak bisa menarik lagi dari target yang sama sampai periode ini berakhir.

### 3. Manajemen Target

- **Rename Target:** Nama target bisa diubah (edit) jika terjadi kesalahan penulisan (_typo_), tanpa menghilangkan riwayat transaksi.
- **Hapus Target:** Menghapus target yang masih memiliki saldo akan memicu **pemindahan otomatis** sisa saldo tersebut kembali ke Saldo Utama.

### 4. Navigasi & UX

- **Interaktif:** Baris target di Dashboard bisa diklik untuk langsung menuju halaman detail target tersebut.
- **Animasi:** Transisi halaman detail target menggunakan animasi _slide-in_ yang halus.
- **Auto-Scroll:** Aplikasi otomatis kembali ke bagian atas halaman (_scroll-to-top_) saat berpindah menu untuk kenyamanan pengguna.

---

---

## Struktur Direktori

```
chillfinance-gemini/
├── js/
│   ├── main.js              <-- Pintu Masuk Aplikasi
│   ├── App.js               <-- Otak / Koordinator Utama
│   ├── Utils.js             <-- Kumpulan fungsi (formatRupiah, dll)
│   ├── StorageManager.js    <-- Mengelola Local/Session Storage
│   ├── UIManager.js         <-- Mengelola DOM, Navigasi, Toast, Modal
│   ├── AuthManager.js       <-- Mengelola Login, Register, Logout
│   ├── DashboardManager.js  <-- Mengelola render halaman Dashboard
│   ├── TargetManager.js     <-- Mengelola logika & render halaman Target
│   ├── TransactionManager.js<-- Mengelola logika & form Nabung & Keluar
│   └── HistoryManager.js    <-- Mengelola logika & render halaman Riwayat
├── index.html               <-- Kerangka HTML (View)
└── README.md                <-- File ini
```

---

## Penjelasan File (Peran Masing-Masing)

### `index.html`

- **Peran:** Kerangka (Skeleton) / Tampilan (View).
- Berisi elemen HTML dan CSS tambahan untuk animasi (`slideInFromRight`) dan _styling_ tooltip.
- Memuat `js/main.js` sebagai modul utama.

### `js/main.js`

- **Peran:** Pintu Masuk (Entry Point).
- Menginisialisasi kelas `App` saat dokumen siap (`DOMContentLoaded`).

### `js/App.js`

- **Peran:** Otak / Koordinator Utama.
- Menyimpan _state_ global (`currentUser`).
- Membuat _instance_ dari semua Manajer (`UIManager`, `TargetManager`, dll) dan menghubungkan mereka.

### `js/TransactionManager.js` (Logika Inti)

- **Peran:** Penjaga Gawang Transaksi.
- **Logika Kunci:**
  - `handleNabung()`: Memastikan tabungan ke target tidak _overflow_ (melebihi batas).
  - `handlePengeluaranSubmit()`: Memastikan penarikan target mematuhi aturan "Max 30%" dan "Cooldown 1 Tahun".

### `js/TargetManager.js`

- **Peran:** Manajer Fitur Target.
- **Tanggung Jawab:**
  - Membuat target baru (`handleAddTarget`).
  - Menampilkan daftar dan detail target (`renderTargets`, `showTargetDetail`).
  - **Fitur Baru:** Mengelola perubahan nama target (`handleRenameTarget`) dan memastikan UI (judul & progress bar) ter-update secara _real-time_.
  - Menghapus target dengan aman (`deleteTarget`).

### `js/DashboardManager.js`

- **Peran:** Manajer Halaman Dashboard.
- Me-render ringkasan saldo, analisis keuangan, dan daftar target teratas.
- Menangani interaksi klik pada kartu target di dashboard untuk navigasi cepat ke detail.

### `js/UIManager.js`

- **Peran:** Manajer Interaksi Pengguna.
- Mengatur navigasi antar halaman (`switchNavPage`) dan memastikan posisi _scroll_ kembali ke atas.
- Menangani notifikasi (_Toast_) dan dialog konfirmasi (_Modal_).

### `js/StorageManager.js`

- **Peran:** Penjaga Database.
- Menyimpan dan mengambil data pengguna dari `localStorage` (Database Persisten) dan `sessionStorage` (Sesi Login).

### `js/Utils.js`

- **Peran:** Fungsi Bantuan (Helper).
- Berisi fungsi statis untuk format Rupiah, validasi input, dan format tanggal.

---

### Cara Menjalankan (Development)

Gunakan ekstensi **Live Server** di VS Code untuk menjalankan `index.html` agar fitur ES6 Modules (`import`/`export`) berjalan dengan baik di browser.
