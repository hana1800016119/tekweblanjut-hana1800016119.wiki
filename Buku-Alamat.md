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

**7. Membuat Dialog Penambahan Alamat**

Untuk menambahkan dialog ikuti langkah berikut:
1. Menambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79350451-aa10bb80-7f61-11ea-9b21-0e1d2999238d.png)
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79350456-ab41e880-7f61-11ea-9d9f-10d270901980.png)

2. Membuat Component baru untuk membuat desain dialog. Melalui terminal,dengan menuliskan perintah berikut : _ng generate component tambah-alamat_
Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79350586-d9bfc380-7f61-11ea-95e3-6d0f260c2e38.png)

3. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**. Kode baru tersebut adalah:
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79350589-daf0f080-7f61-11ea-8c69-f9ec9ba51bcf.png)

4. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada **app.module.ts**.
![Screenshot_5](https://user-images.githubusercontent.com/62321033/79350592-db898700-7f61-11ea-95c4-385b58af9f02.png)

5. Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/**tambah-alamat.component.html** buatlah kode HTML berikut:
![Screenshot_6](https://user-images.githubusercontent.com/62321033/79352416-04ab1700-7f64-11ea-9b44-68825ceaff59.png)

6. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**.
![Screenshot_7](https://user-images.githubusercontent.com/62321033/79352424-07a60780-7f64-11ea-81da-77c172ec9549.png)
Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

7. Menambahkan _trigger_ pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambah perintah **(click)="tambahAlamat()"** pada file **app.component.html**.
![Screenshot_8](https://user-images.githubusercontent.com/62321033/79352426-083e9e00-7f64-11ea-916c-ba26a7d45db0.png)
Perintah **(click)="tambahAlamat()"** adalah _trigger_ untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

**8. Membuat Dialog Detail Alamat**

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:
1. Membuat komponen baru dengan menuliskan perintah berikut ini pada terminal.
_ng generate component detail-alamat_
Perintah diatas akan menampilkan hasil seperti ini :  
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79353399-3375bd00-7f65-11ea-8d01-1e9e10b4ae48.png)

2. Menambahkan kode HTML berikut ini pada **detail-alamat.component.html**:
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79353402-34a6ea00-7f65-11ea-9124-aedf0f6a69f3.png)

3. Menambahkan komponen DetailAlamatComponent pada EntryComponents dalam file **app.module.ts**. (Lihat langkah serupa pada bagian sebelum ini). Tambah juga komponen DetailAlamatComponent pada **app.component.ts** dan buat juga fungsi untuk membuka dialog.
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79353404-35d81700-7f65-11ea-801b-86ea6a069f2d.png)

4. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79353407-37094400-7f65-11ea-8639-394b66cdef30.png)

**9. Membuat Dialog Konfirmasi Hapus Data**

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini : 
1. Membuat komponen dialog-konfirmasi menggunakan perintah berikut. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
_ng g c dialog-konfirmasi_
Perintah diatas akan menampilkan hasil seperti ini :  
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79354477-a7649500-7f66-11ea-97c9-81f1dd51376a.png)

2. Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file **app.module.ts**. Import komponen DialogKonfirmasiComponent pada **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog.
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79354482-a9c6ef00-7f66-11ea-9cd8-44d090d98641.png)

3. Menambahkan kode HTML pada file dialog-konfirmasi/**dialog-konfirmasi.html**.
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79354520-b64b4780-7f66-11ea-9f6a-b0124c4101c9.png)

4. Menambahkan fungsi konfirmasi() pada dialog-konfirmasi/**dialog-konfirmasi.ts** untuk memberikan nilai true saat pengguna menekan tombol > Ya, Hapus!<.
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79354489-ab90b280-7f66-11ea-9cda-167e94b72dfd.png)

**10. Membuat API menggunakan Codeigniter**

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

1. Instalasi Codeigniter
Gunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github _https://github.com/faridsurya/restapi_codeigniter3_. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi _rest-api_.

2. Mengatur Koneksi HTTP Angular
membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

* 1. Memasang modul HTTP pada **app.module.ts** seperti tampak pada kode berikut:
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79525031-22739b80-808c-11ea-9029-4adc0e921fff.png)

![Screenshot_2](https://user-images.githubusercontent.com/62321033/79525036-24d5f580-808c-11ea-84ee-b07a48003175.png)

* 2. Membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79525039-256e8c00-808c-11ea-9f91-125e7e8a77c6.png)
Perintah _ng g service_ api akan menciptakan dua file yaitu **api.service.spec.ts** dan **api.service.ts**. Tuliskan kode berikut ini pada file **api.service.ts**.
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79525040-26072280-808c-11ea-88e0-847fa02e074d.png)

* 3. Membuat fungsi pada **api.service.ts**. Perhatikan kode berikut:
![Screenshot_5](https://user-images.githubusercontent.com/62321033/79525041-26072280-808c-11ea-8bbb-e28924fe74fe.png)

* 4. Memanggil data pada server melalui komponen **app.component.ts**. Tambahkan kode berikut ini pada file **app.component.ts**.
![Screenshot_6](https://user-images.githubusercontent.com/62321033/79525043-269fb900-808c-11ea-8bbb-8ad7b25f7765.png)
![Screenshot_7](https://user-images.githubusercontent.com/62321033/79525044-27d0e600-808c-11ea-8015-9b071bb67613.png)
Terdapat tiga bagian kode yang harus ditambahkan pada file **app.component.ts**. Kode _this.getData()_ akan dieksekusi ketika halaman tersebut ditampilkan. Kode _this.getData()_ akan mengeksekusi fungsi _getData()_. Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server _http://localhost/rest-api/index.php/api/status._

* 5. Menjalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
![Screenshot_8](https://user-images.githubusercontent.com/62321033/79525045-27d0e600-808c-11ea-9a42-9832e6957f6d.png)
Gambar diatas menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.

**11. Menampilkan Data Server**
Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.

1. Menyediakan Data pada API
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

* 1. Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat _localhost/phpmyadmin_. Buatlah database baru dengan nama `buku_alamat`.
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79526152-d8d88000-808e-11ea-9dff-ac214b8c9a6e.png)
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79526157-daa24380-808e-11ea-9b04-3c159ee306e0.png)
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79526162-dbd37080-808e-11ea-8bf8-a2799155114b.png)
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79526166-dc6c0700-808e-11ea-9903-d0973a024cd8.png)
![Screenshot_5](https://user-images.githubusercontent.com/62321033/79526167-dd9d3400-808e-11ea-8082-e9b7e05b8b93.png)


* 2. Membuat data sample dengan mengeksekusi kode sql berikut ini:
![Screenshot_6](https://user-images.githubusercontent.com/62321033/79526169-de35ca80-808e-11ea-815c-5a9addc6f7ba.png)

* 3. Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada _application/config/database.php_ dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![Screenshot_7](https://user-images.githubusercontent.com/62321033/79526172-dfff8e00-808e-11ea-910f-c6742c3f6b3b.png)
![Screenshot_8](https://user-images.githubusercontent.com/62321033/79526174-e0982480-808e-11ea-98f8-17c2f761bbd9.png)

* 4. Berikutnya membuka file _application/controllers/Api.php_ yang ada pada aplikasi API Codeigniter.
![Screenshot_9](https://user-images.githubusercontent.com/62321033/79526175-e1c95180-808e-11ea-94d2-0cf0d189b990.png)
![Screenshot_10](https://user-images.githubusercontent.com/62321033/79526178-e261e800-808e-11ea-9e34-5f5b41aafe43.png)

**12. Menampilkan Data pada Aplikasi Angular**

Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

1. Mengupdate file **api.service.ts** sehingga menjadi seperti kode berikut:
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79527397-b3994100-8091-11ea-9db1-d28f17e44257.png)

2. Mengupdate file **app.component.ts**.
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79527398-b5630480-8091-11ea-8f48-c0bc94cfe496.png)

3. Mengupdate file **app.component.html** sehingga seperti pada kode berikut:
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79527399-b5fb9b00-8091-11ea-8252-1c42c2c1cab3.png)

**13. Menambahkan Data Baru**

Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:

1. Membuka kembali file **api.service.ts** dan sesuaikan kode sehingga menjadi seperti dibawah ini:
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79531062-68842b80-809b-11ea-9fb5-abe0b3511a4e.png)
Fungsi `simpan(data)` akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi `data_post()` pada Class _Api.php_.

2. Membuka file **tambah-alamat.component.ts**. Sesuaikan kode terhadap penambahan kode berikut:
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79531064-6a4def00-809b-11ea-9286-fda0b81d7cef.png)
Parameter data pada fungsi `simpan()` diperoleh dari trigger tombol yang terdapat pada **tambah-alamat.component.html**. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

3. Membuka file **tambah-alamat.component.html** dan sesuaikan sehigga kode menjadi seperti berikut ini:
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79531068-6b7f1c00-809b-11ea-96ee-dd08cf5875d3.png)

4. Menambahkan modul Form pada **app.module.ts**. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79531071-6c17b280-809b-11ea-9ef7-0eea243becff.png)

**14. Membuat List Daftar Alamat Otomatis Diperbarui**

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah _this.dialogRef.close(true);_ yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file **app.component.ts** dan sesuaikan kode menjadi seperti dibawah ini:
![Screenshot_5](https://user-images.githubusercontent.com/62321033/79531072-6cb04900-809b-11ea-90a3-931c9e61e3f5.png)

**15. Menampilkan Data**

Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

1. Menyesuaiakan trigger pada tombol yang membuka dialog detail data pada file **app.component.html**.
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79531776-86529000-809d-11ea-877d-550bc7d9ca2a.png)
Membuka detail alamat dieksekusi oleh perintah `(click)="detailAlamat(item)"`. Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

2. Membuka file **app.component.ts** dan sesuaikan kode dengan kode berikut:
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79531783-881c5380-809d-11ea-934a-f887a7687a09.png)
Atribut `data:item` pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.

3. Membuka file **detail-alamat.component.ts** dan sesuaikan kode menjadi seperti berikut:
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79531785-88b4ea00-809d-11ea-9b02-68c1792ade48.png)
Object `data : any` merupakan variabel yang dapat dibaca pada komponen HTML.

4. Membuka file **detail-alamat.component.html** dan sesuaikan kode menjadi seperti berikut ini:
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79531793-8d799e00-809d-11ea-9d62-9213d7901cfe.png)
`{{data.nama}}` akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

**16. Memperbarui Data**

Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

1. Membuka file **app.component.html** dan pastikan tombol `Edit Data` sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item _(editAlamat(item))_.
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79532275-d1b96e00-809e-11ea-8d47-df1a0db096d2.png)

2.  Menyesuaikan kode pada **app.component.ts** sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79532281-d2ea9b00-809e-11ea-977c-cd84d2d7bb62.png)
Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.

3. Menyesuaikan file **tambah-alamat.component.ts** menjadi seperti di bawah ini:
![Screenshot_3](https://user-images.githubusercontent.com/62321033/79532283-d3833180-809e-11ea-88ec-507228471564.png)
Variabel `data` akan diisi oleh data detail alamat jika nilai variabel itemData bernilai `null`. Kita juga perlu melakukan modifikasi juga terhadap file **app.component.ts** untuk fungsi _buatAlamat()_ agar _fungsi simpan(data)_ memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada **app.component.ts** menjadi seperti berikut ini:
![Screenshot_4](https://user-images.githubusercontent.com/62321033/79532284-d41bc800-809e-11ea-85e5-6642c4288892.png)

**17. Menghapus Data**

Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada **app.component.ts**. Sesuaikan kode sehigga menjadi seperti berikut:
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79532559-b733c480-809f-11ea-9cc2-5c06f61e77c8.png)
Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter `id data`.
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79532562-b864f180-809f-11ea-921d-1efa535e0fd9.png)

**18. Mendistribusikan Aplikasi ke Website**

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![Screenshot_1](https://user-images.githubusercontent.com/62321033/79547439-199bbd80-80be-11ea-8454-89742688acba.png)
Perintah tersebut akan menciptakan folder `dist` pada proyek Angular.
Pindahkan isi folder tersebut pada folder `htdocs` pada Xampp. Pastikan nama folder pada htdocs adalah `buku-alamat`. Akses melalui browser dengan alamat _localhost/buku-alamat_. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![Screenshot_2](https://user-images.githubusercontent.com/62321033/79547876-c70ed100-80be-11ea-989c-2d76fcc718ed.png)

![Screenshot_3](https://user-images.githubusercontent.com/62321033/79547866-c0805980-80be-11ea-8776-1ab270a97471.png)

![Screenshot_4](https://user-images.githubusercontent.com/62321033/79547808-aa729900-80be-11ea-883e-3784cca3fe4c.png)


