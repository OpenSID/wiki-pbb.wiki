Pada panduan ini kita akan melakukan deploy aplikasi pada share hosting. kita akan melakukan deploy pada alamat http://aplikasipbb.demo.opensid.my.id, langkah pertama adalah membuat subdomain nya terlebih dahulu dengan cara seperti ini 

![Screen Shot 2021-10-13 at 22 28 38](https://user-images.githubusercontent.com/5483330/137165108-10285180-8232-48d0-8c64-4dceed94a739.png)
### Upload Source Code Aplikasi PBB
Sebelum melakukan proses upload, pastikan lokasi folder yang menjadi target upload sudah benar, jika sudah maka silahkan klik upload untuk melakukan upload source code aplikasi PBB yang sudah anda download.
![Screen Shot 2021-10-13 at 22 31 20](https://user-images.githubusercontent.com/5483330/137166279-f62bfed9-d20e-44ba-8566-5ba6cacfff3a.jpg)

Sekarang pilih file aplikasi PBB yang akan di upload dan tunggu sampai proses upload selesai 100%.

![1Screen Shot 2021-10-13 at 22 38 49](https://user-images.githubusercontent.com/5483330/137167244-12ae6953-c6e3-4274-8ca4-cfc9e93213c3.jpg)

Setelah proses upload seleai, langkah selanjutnya adalah melakukan proses extrack file, silahkan klik kanan pada file dan pilih extrack.

![Screen Shot 2021-10-13 at 22 41 30](https://user-images.githubusercontent.com/5483330/137168210-04f72e0e-8f5b-4f39-8a9c-03910a544b7a.png)

Kemudian pilih extrack files here untuk memulai proses extraksi.

![Screen Shot 2021-10-13 at 22 41 40](https://user-images.githubusercontent.com/5483330/137168226-bb79c946-1d29-4109-a8ed-8e0a51ca9ae6.png)

Setelah proses extrack selesai maka selanjutnya kita akan melihat sebuah folder baru dengan nama pbb_desa-master, ini adalah folder aplikasi PBB.

![Screen Shot 2021-10-13 at 22 48 52](https://user-images.githubusercontent.com/5483330/137168696-92b99bac-803d-4501-a124-4b684114fd59.png)

Sekarang semua file harus dipindahkan ke folder subdomain utama, silahkan pilih semua file, klik kanan dan pilih move.

![1Screenshot_2 copy](https://user-images.githubusercontent.com/5483330/137176392-5ed858eb-b69e-4125-bced-f7f83e6da4df.jpg)

![1Screenshot_3 copy](https://user-images.githubusercontent.com/5483330/137176776-0a2f7324-abcf-46fb-8ea8-422ee73e002d.jpg)

Sampai tahap ini proses upload file dan restruktur file sudah selesai dan ketika domain di akses akan muncul seperti ini. 
![Screenshot_4](https://user-images.githubusercontent.com/5483330/137177213-a2f72336-5bbf-4950-af38-208034d98fb7.png)


### Melakukan Instalasi Depedency Yang Dibutuhkan
APlikasi PBB sudah menggunakan composer sebagai management library, jadi patikan vendor hosting anda sudah support composer dan bisa di akses melalui terminal.

![Screenshot_5](https://user-images.githubusercontent.com/5483330/137177143-f1e99239-9402-45b2-a55c-0286f07e020b.png)

Kemudian silahkan masuk ke folder project dan ketik perintah composer install untuk melakukan instalasi 

![Screenshot_6](https://user-images.githubusercontent.com/5483330/137177374-084016f4-94f5-40cb-9e10-66460c81eefa.png)

Kemudian silahkan rename file .env.example menjadi .env dan .htaccess.example menjadi .htaccess seperti dibawah ini 

![Screenshot_7 copy](https://user-images.githubusercontent.com/5483330/137178868-c2283267-ecab-4a81-9557-a954e415e9a2.jpg)

### Konfigurasi Database
Tahapan selanjutnya adalah melakukan pembuatan database yang akan digunakan nantinya.

![Screenshot_10](https://user-images.githubusercontent.com/5483330/137179263-414620a5-24de-4a35-941c-609363630147.png)

Setelah selesai membuat database, langah selanjutnya adalah membuat user MySQL.

![Screenshot_11](https://user-images.githubusercontent.com/5483330/137179790-f4c1034b-9f7d-40ca-ae00-3ce4427c7a59.png)

Kemudian memberikan akses user ke database tersebut.

![Screenshot_12](https://user-images.githubusercontent.com/5483330/137180046-945595f9-8be7-4069-9976-b2423ec34818.png)

Tambahkan priviilages dan klik simpan.

![Screenshot_13](https://user-images.githubusercontent.com/5483330/137180052-696b2d61-e9cf-47bd-988f-582a95842dcb.png)

Langkah selanjutnya adalah melakukan upload database, silahkan buka PhpMyAdmin, klik import dan pilih database.

![Screenshot_15](https://user-images.githubusercontent.com/5483330/137180503-f3ff2836-3693-47cf-b60d-807ccfa356bb.png)

jika proses import berhasil maka akan muncul list tabel seperti berikut.

![Screenshot_16](https://user-images.githubusercontent.com/5483330/137180634-3dadc6f8-1e64-4831-bdd0-f4a36ab8ce59.png)

Langkah selanjutnya adalah konfigurasi database, silahkan buka file .env dan sesuaikan konfigurasi.

![Screenshot_17](https://user-images.githubusercontent.com/5483330/137181008-4b485f3d-c904-4d9b-8653-4a0568be6185.png)

Jika sudah selesai semua, seharusnya apliaksi sudah bisa di akses dengan baik.

![Screenshot_18](https://user-images.githubusercontent.com/5483330/137181109-1c14bc2f-3e4d-4ae9-8fa5-45ecbcfc5263.png)












