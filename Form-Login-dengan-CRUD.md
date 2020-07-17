## Membuat CRUD Form Login menggunakan Codeigniter 4 

dengan memuat : 
1. Tambahkan link 'Tambah'  untuk menampilkan form Add Data
2. Tambahkan peringatan (alert) "Apakah anda yakin untuk menghapus data?" ketika link Delete di klik
seperti pada gambar di attachment 
3. Gabungkan dengan form login yang telah anda kerjakan kemarin, setelah login berhasil, akan membuka halaman tampilan daftar user.

Langkah-Langkahnya adalah sebagai berikut: 
1. Dengan form login yang sudah dibuat minggulalu maka hanya menambahkan file pada Model, Controller, dan view.
pada model kita membuat user_model.php dengan isian program sebagai berikut:

![gambar](https://user-images.githubusercontent.com/62321785/87786994-1ce14980-c865-11ea-9c3f-0c6e9c39b31f.png)

2. Selanjutnya pada folder controller menambahkan file user_login.php dan programnya sebagai berikut:

![gambar](https://user-images.githubusercontent.com/62321785/87787145-5ca83100-c865-11ea-827c-8e6c5ee1b2d0.png)
![gambar](https://user-images.githubusercontent.com/62321785/87787162-65006c00-c865-11ea-9fca-2df0746dc15a.png)

3. Selanjutnya pada folder views menambahkan file user_view.php dan programnya sebagai berikut:

![gambar](https://user-images.githubusercontent.com/62321785/87787270-8cefcf80-c865-11ea-9814-edfee4960db5.png)
![gambar](https://user-images.githubusercontent.com/62321785/87787299-98db9180-c865-11ea-9835-8379d74245c7.png)
![gambar](https://user-images.githubusercontent.com/62321785/87787331-a7c24400-c865-11ea-98f6-47e225d7148e.png)
![gambar](https://user-images.githubusercontent.com/62321785/87787356-af81e880-c865-11ea-8ffa-fa605f0f21c1.png)
![gambar](https://user-images.githubusercontent.com/62321785/87787374-b872ba00-c865-11ea-8c6f-07877b5e517a.png)
![gambar](https://user-images.githubusercontent.com/62321785/87787393-c45e7c00-c865-11ea-8654-6342192db234.png)
![gambar](https://user-images.githubusercontent.com/62321785/87787415-cc1e2080-c865-11ea-8bfd-60b37e85fdfa.png)

4. Pada bagian folder views login.php lalu ketikkan kodingan supaya pada saat login lalu bisa masuk ke dalam tampilan CRUD.

![crud](https://user-images.githubusercontent.com/62321785/87806282-d1d52f80-c880-11ea-93b9-b94330b94d97.png)

5. Setelah itu masuk kedalam Form login  atau melakukan register

![gambar](https://user-images.githubusercontent.com/62321785/87787842-82820580-c866-11ea-94a5-8db9666740b2.png)

6. Dan data akan muncul
![gambar](https://user-images.githubusercontent.com/62321785/87787880-93cb1200-c866-11ea-8e40-1918b276d841.png)

7. Setelah itu melakukan tambah data atau user 

![gambar](https://user-images.githubusercontent.com/62321785/87787971-b9f0b200-c866-11ea-8933-ee0b6ac93c41.png)

8. Dan hasilnya sebagai berikut:

![gambar](https://user-images.githubusercontent.com/62321785/87787994-c117c000-c866-11ea-95cd-1ec30648d973.png)

9. Kemudian untuk melakukan edit 

![gambar](https://user-images.githubusercontent.com/62321785/87788042-da207100-c866-11ea-9adb-a0c61748fbd5.png)

10. Dan hasilnya seperti berikut:

![gambar](https://user-images.githubusercontent.com/62321785/87788048-dd1b6180-c866-11ea-9d7b-e8f438a76499.png)

11. Kemudian ketika link Delete di klik, akan muncul peringatan (alert) "Apakah anda yakin untuk menghapus data?" 

![gambar](https://user-images.githubusercontent.com/62321785/87788069-e99fba00-c866-11ea-98e1-e96e52f99e31.png)

12. Dan hasilnya seperti berikut ketika salah satu data dihapus

![gambar](https://user-images.githubusercontent.com/62321785/87788081-f2908b80-c866-11ea-8eaf-47d32be0667d.png)