JAWABAN KONSEP MODUL P11–P12

1. Mengapa card perlu menggunakan h-100 dan apa fungsi mt-auto pada tombol card?

* h-100 digunakan agar tinggi setiap card sama rata.
* mt-auto digunakan untuk mendorong tombol ke bagian bawah card sehingga posisi tombol sejajar.

2. Sebutkan empat cara menutup modal Bootstrap dan bagaimana cara mencegah dua di antaranya?

Empat cara menutup modal:

1. Menekan tombol X.
2. Menekan tombol Tutup.
3. Mengklik area di luar modal.
4. Menekan tombol Escape pada keyboard.

Cara mencegah:

* data-bs-backdrop="static" untuk mencegah modal tertutup saat area luar diklik.
* data-bs-keyboard="false" untuk menonaktifkan tombol Escape.

3. Apa manfaat event.relatedTarget pada event show.bs.modal?

event.relatedTarget digunakan untuk mengetahui tombol yang membuka modal, sehingga data seperti NIM dan nama mahasiswa dapat diambil dari atribut data-* dan ditampilkan secara otomatis.

4. Apa perbedaan offcanvas dan offcanvas-lg pada layar 375 px dan 1280 px?

* offcanvas: sidebar tetap menggunakan tampilan panel yang muncul dan menutupi sebagian layar.
* offcanvas-lg: pada layar 375 px sidebar menjadi panel yang bisa dibuka dan ditutup, sedangkan pada layar 1280 px sidebar tampil sebagai bagian dari layout halaman.

5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?

Agar sidebar tetap sederhana, mudah digunakan, dan tidak terlalu penuh. Informasi utama sebaiknya ditampilkan pada bagian konten dashboard.

6. Apa perbedaan event input dan change pada kotak pencarian?

* input: berjalan setiap kali pengguna mengetik atau mengubah isi kotak pencarian.
* change: berjalan setelah nilai berubah dan perubahan tersebut dikonfirmasi, biasanya ketika pengguna selesai mengedit atau berpindah dari kotak input.

7. Kapan memakai toast, alert, dan modal? Berikan contoh SIAKAD masing-masing.

* Toast: untuk pemberitahuan singkat, contohnya notifikasi data mahasiswa berhasil ditambahkan.
* Alert: untuk informasi penting atau kesalahan, contohnya peringatan NIM sudah terdaftar.
* Modal: untuk menampilkan informasi atau meminta tindakan pengguna, contohnya menampilkan detail mahasiswa atau konfirmasi penghapusan data.

⸻

Modul Praktikum P11–P12

Universitas Islam Kalimantan Muhammad Arsyad Al Banjari