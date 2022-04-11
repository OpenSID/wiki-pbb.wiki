## Kebutuhan Sistem
Untuk menjalankan aplikasi PBB ada beberapa kebutuhan teknis yang harus dipenuhi yaitu :
1. versi PHP minimal 5.6
2. extension mysqli dan driver pdo

## Cara Instalasi Aplikasi
Ada beberapa cara untuk mendapatkan aplikasi PBB, yaitu dengan menggunakan GIT Clone dan Mengunduh Kode Sumber Secara Langsung.

1. Jika menggunakan Git Clone silakan buka Terminal/ Command Promp dan ketik perintah ' git clone https://github.com/OpenSID/pbb_desa.git '.
2. Jika mengunduh kode sumber secara langsung, silakan buka halaman https://github.com/OpenSID/pbb_desa, Pilih tombol code yang berwarna hijau #1 dan pilih download Zip #2

![Screen Shot 2021-08-20 at 14 09 56](https://user-images.githubusercontent.com/5483330/130195230-3b7a2d0a-6ce4-4141-afb9-64dc0db9ef3e.jpg)

3. Kemudian pindahkan kode sumber ke folder htdocs atau www
4. Buka terminal dan jalankan perintah `composer install`
5. Buat sebuah database baru dengan nama pbb_opensid dan import file pajak.sql yang ada di dalam folder pbb_desa/database.
6. Salin dan ubah file `.env.example` tadi menjadi `.env` kemudian sesuaikan isinya.
7. Salin dan ubah file `.htaccess.example` tadi menjadi `.htaccess`.
8. Silahkan buka web browser dan akses http://localhost/pbb_desa dan akan muncul halaman login.

![Screen Shot 2021-08-20 at 14 30 14](https://user-images.githubusercontent.com/5483330/130196917-c42179f2-8e53-4d98-9a31-94533f497d68.png)

8. Masukan username : admin dan password : admin untuk melakukan login.
9. Jika semua proses sudah benar maka akan muncul halaman dashboard aplikasi PBB seperti dibawah ini 

![Screen Shot 2021-08-20 at 14 31 19](https://user-images.githubusercontent.com/5483330/130197070-7f37cc4e-2b25-42ac-a195-9756340a992f.png)

### Artikel Terkait
[Cara Instalasi Aplikasi PBB Pada Share Hosting](https://github.com/OpenSID/wiki-pbb/wiki/Cara-Instalasi-PBB-Pada-Share-Hosting)




