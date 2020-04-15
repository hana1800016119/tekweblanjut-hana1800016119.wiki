Langkah - langkah : 

**1. Memulai Angular**
Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs. Tulis perintah berikut untuk menghasilkan folder baru bernama buku-alamat:
_ng new buku-alamat_
Perintah tersebut akan menghasilkan output 
**Would you like to add Angular routing? (y/N).** 
Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Selanjutnya akan muncul pertanyaan 
**Which stylesheet format would you like to use?.** 
Pilih CSS untuk membuat pengaturan style desain menggunakan CSS.
Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:

![Screenshot_1](https://user-images.githubusercontent.com/62321033/79343566-bb08ff00-7f58-11ea-8c95-2cb35952deee.png)

Pastikan perangkat terhubung internet saat membuat proyek Angular baru. Ada beberapa paket yang mengharuskan perangkat terhubung dengan internet.

Arahkan terminal kedalam folder yang baru saja dibuat. Jika menggunakan Windows dapat dilakukan dengan cara menuliskan perintah _cd nama folder_ pada cmd.
Setelah terminal masuk kedalam folder aplikasi Angular tulis perintah _ng serve_ seperti pada gambar berikut:

![Screenshot_2](https://user-images.githubusercontent.com/62321033/79344551-30290400-7f5a-11ea-8d1a-ed68efeecbba.png)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

**2. Memasang Template**
Pada poject kali ini akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat dipilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi. Material desain dapat diakses melalui _http://material.angular.io_. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini: _ng add @angular/material_
Pastikan terminal sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan **Ctrl+C** untuk menghentikan server Angular yang berjalan.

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
Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan menambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:
1. Menambahkan CSS pada file **app.component.css** dengan kode berikut ini:
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79347793-4a64e100-7f5e-11ea-8c06-ac832727da47.png)

2. Menambahkan modul komponen Button pada **app.module.ts**
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79347906-708a8100-7f5e-11ea-94e1-9611e3f7dc77.png)
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79348057-a891c400-7f5e-11ea-8432-3d6a2bb94c5c.png)

3. Menambahkan button pada **app.component.html** didalam Toolbar
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79348061-ac254b00-7f5e-11ea-84cf-3e86bad0f2a1.png)

**5. Membuat Card Daftar Alamat**
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.
1. Memasukkan komponen Card, List, dan Icon kedalam **app.module.ts**
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79348406-2ce44700-7f5f-11ea-9990-6b97941e805d.png)
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79348411-2e157400-7f5f-11ea-93ed-3b66f4e1fac3.png)

2. Membuat desain card pada **app.component.html**. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79348414-2eae0a80-7f5f-11ea-806e-789c7fdc3041.png)

3. Menambahkan CSS pada **app.component.css**. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79348417-2f46a100-7f5f-11ea-9245-cddc28bbd251.png)

**6. Membuat List Menu** 
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan di tampilkan adalah DETAIL, EDIT, dan DELETE. Tahap sebelumnya sudah memasukkan MatListModule kedalam **app.module.ts**. Maka untuk menambahkan menu pada list, tambahkan kode HTML pada file **app.component.html** yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini :
1. Pada **app.module.ts**
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79349572-90bb3f80-7f60-11ea-9d20-1fae753f9dcb.png)
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79349579-931d9980-7f60-11ea-85db-205291884a94.png)

2. Pada **app.component.html** 
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79349587-957ff380-7f60-11ea-8bf2-6a7f8089c5b4.png)

**7. Dialog Penambahan Alamat**
Untuk menambahkan dialog ikuti langkah berikut:
1. Menambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79350451-aa10bb80-7f61-11ea-9b21-0e1d2999238d.png)
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79350456-ab41e880-7f61-11ea-9d9f-10d270901980.png)

2. Membuat Component baru untuk membuat desain dialog. Melalui terminal,dengan menuliskan perintah berikut : _ng generate component tambah-alamat_
Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79350586-d9bfc380-7f61-11ea-95e3-6d0f260c2e38.png)

3. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**. Kode baru tersebut adalah:
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79350589-daf0f080-7f61-11ea-8c69-f9ec9ba51bcf.png)
Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada **app.module.ts**.
![Screenshot_5](https://user-images.githubusercontent.com/62321033/79350592-db898700-7f61-11ea-95c4-385b58af9f02.png)