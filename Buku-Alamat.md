Langkah - langkah : 
**1. Memulai Angular**
Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs. Tulislah perintah berikut untuk menghasilkan folder baru bernama buku-alamat:
_ng new buku-alamat_
Perintah tersebut akan menghasilkan output 
**Would you like to add Angular routing? (y/N).** 
Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Selanjutnya akan muncul pertanyaan 
**Which stylesheet format would you like to use?.** 
Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.
Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:

![Screenshot_1](https://user-images.githubusercontent.com/62321033/79343566-bb08ff00-7f58-11ea-8c95-2cb35952deee.png)

Pastikan perangkat Anda terhubung internet saat membuat proyek Angular baru. Ada beberapa paket yang mengharuskan perangkat terhubung dengan internet.

Arahkan terminal kedalam folder yang baru saja dibuat. Jika menggunakan Windows dapat dilakukan dengan cara menuliskan perintah _cd nama folder_ pada cmd.
Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah _ng serve_ seperti pada gambar berikut:

![Screenshot_2](https://user-images.githubusercontent.com/62321033/79344551-30290400-7f5a-11ea-8d1a-ed68efeecbba.png)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

**2. Memasang Template**
Pada poject kali ini akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi. Material desain dapat diakses melalui _http://material.angular.io_. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini: _ng add @angular/material_
Pastikan terminal Anda sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan **Ctrl+C** untuk menghentikan server Angular yang berjalan.

![Screenshot_1](https://user-images.githubusercontent.com/62321033/79345172-f7d5f580-7f5a-11ea-8a5e-09b5e981f70a.png)

**3. Menerapkan Template dalam Aplikasi**
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
1. Memasukkan modul komponen Material Desain kedalam modul **app.module.ts**
Buka file **app.module.ts** dan import modul maerial desain seperti pada kode program berikut:

![Screenshot_3](https://user-images.githubusercontent.com/62321033/79345962-fc4ede00-7f5b-11ea-85b4-7038aa0ea210.png)

![Screenshot_4](https://user-images.githubusercontent.com/62321033/79345985-0375ec00-7f5c-11ea-9de8-996fbff11ca9.png)

2. Memasukkan komponen desain pada **app.component.html**
Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file **app.component.html**. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![Screenshot_6](https://user-images.githubusercontent.com/62321033/79346011-096bcd00-7f5c-11ea-816b-6258f98c2ac3.png)

**4. Membuat Toolbar**
Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:
1. Tambahkan CSS pada file **app.component.css** dengan kode berikut ini:
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79347793-4a64e100-7f5e-11ea-8c06-ac832727da47.png)

2. Tambahkan modul komponen Button pada **app.module.ts**
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79347906-708a8100-7f5e-11ea-94e1-9611e3f7dc77.png)
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79348057-a891c400-7f5e-11ea-8432-3d6a2bb94c5c.png)

3. Tambahkan button pada **app.component.html** didalam Toolbar
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79348061-ac254b00-7f5e-11ea-84cf-3e86bad0f2a1.png)