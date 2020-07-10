# Form Login dengan CodeIgniter4
## Langkah-Langkah yang dilakukan untuk membuat Form Login dengan CodeIgniter4

1.Untuk membuat **Form-Login** langkah pertama yang dilakukan adalah mendownload CodeIgniter4 dengan link berikut : **www.codeigniter.com**

![gambar](https://user-images.githubusercontent.com/62321785/87082346-121b2900-c255-11ea-9d67-bc22ce6edf9f.png)


2. Selanjutnya adalah mendownload Bootstrap yang berfungsi untuk mempercantik tampilan dengan link berikut **www.getbootstrap.com**

![gambar](https://user-images.githubusercontent.com/62321785/87082476-4c84c600-c255-11ea-8419-73e4a549062c.png)

3. Selanjutnya adalah setelah selesai mendownload CodeIgniter4, kemudian pindahkan framework terebut ke _disk c => xampp => htdocs_ kemudian rename dengan nama **formlogin_tekweb** kemudian **php spark serve** untuk memasang CodeIgniter.

![1](https://user-images.githubusercontent.com/62321785/87149235-0e7db580-c2da-11ea-9e97-a3da779ccce4.png)


4. Kemudian tuliskan **localhost:8080** untuk mengecek CodeIgniter4.

![2](https://user-images.githubusercontent.com/62321785/87149239-0faee280-c2da-11ea-815a-30d8a20c87fb.png)

5. Bootstrap yang sudah kita download kemudian pindahkan ke dalam folder **formlogin_tekweb=> public** kemudian buat folder baru template dan pastekan dalam folder template.

![3](https://user-images.githubusercontent.com/62321785/87149246-1178a600-c2da-11ea-90af-63bcafb2e9c1.png)

6. Kemudian membuka folder formlogin_tekweb melalui _visual studio code_

![4](https://user-images.githubusercontent.com/62321785/87149252-12a9d300-c2da-11ea-8b7b-c9d56e0cf864.png)

7. Selanjutnya create database dengan nama **tekweb** dan buat table **user** . Kemudian isikan id, namadepan, namabelakang, email, password, date create dan date update.

![gambar](https://user-images.githubusercontent.com/62321785/87149922-53561c00-c2db-11ea-8a4c-046e9de74326.png)

8. Selanjutnya pada app.php ubah bagian baseUrl menjadi = 'http://localhost/formlogin_tekweb/public/';
   Kemudian bagian index page isinya dihapus.

![6](https://user-images.githubusercontent.com/62321785/87149259-163d5a00-c2da-11ea-9b4e-2ef0366d55f2.png)

9. Kemudian mengkonfigurasi database.php dengan mengubah bagian hostname, username, password, database. 

![7 1](https://user-images.githubusercontent.com/62321785/87149263-18071d80-c2da-11ea-8911-5b6f2d82e2eb.png)

10. Selanjutnya file **env** rename menjadi **.env** .Kemudian pada bagian CI_ENVIRONMET diubah menjadi development.

![8](https://user-images.githubusercontent.com/62321785/87149285-23f2df80-c2da-11ea-923c-754c1db6ed99.png)

11. Selanjutnya didalam view membuat folder baru yaitu template dan buat file baru didalam template meliputi content.php , footer.php, header.php, wrapper.php

![11](https://user-images.githubusercontent.com/62321785/87149287-25bca300-c2da-11ea-8b6d-cbf9177357fd.png)

12. Kemudian pada folder view membuat file login.php dan register.php

![12](https://user-images.githubusercontent.com/62321785/87149289-26edd000-c2da-11ea-9ef1-2d75e9cb8873.png)

13. Selanjutnya buka  folder public  => page. Kemudian buka auth-login.html dan copykan semua codenya ke dalam login.php

![13](https://user-images.githubusercontent.com/62321785/87149292-281efd00-c2da-11ea-9d9d-6ded4a9fc3b2.png)

14. Dan hasilnya sebagai berikut. Kemudian pecah kode ke dalam footer dan header

![14](https://user-images.githubusercontent.com/62321785/87149296-29e8c080-c2da-11ea-9445-d3809946d173.png)

15. Berikut kode yang dimasukkan kedalam header.

![15](https://user-images.githubusercontent.com/62321785/87149299-2b19ed80-c2da-11ea-91c9-e0363ffda825.png)

16. Berikut kode yang dimasukkan kedalam footer.

![16](https://user-images.githubusercontent.com/62321785/87149305-2ce3b100-c2da-11ea-83e4-1a44a611eab5.png)

17. Kemudian buka folder controllers kemudian membuat file baru dengan nama user.php

![17](https://user-images.githubusercontent.com/62321785/87149308-2ead7480-c2da-11ea-874a-ae181d47dd25.png)

18. Kemudian pada folder view yaitu pilih content.php memasukkan coding untuk membuat tampilan untuk pemnaggilan di controller user.

![18](https://user-images.githubusercontent.com/62321785/87149315-310fce80-c2da-11ea-8b38-ac1332571ac6.png)

19. Kmudian pada file wrapper.php membuat fungsi untuk pemanggilan 


![19](https://user-images.githubusercontent.com/62321785/87149320-32d99200-c2da-11ea-8aa5-bdc27a97aefd.png)

20. Kemudian masuk pada file user.php pada controllers kemudian coding function seperti berikut. 


![20 baru](https://user-images.githubusercontent.com/62321785/87149326-34a35580-c2da-11ea-8b79-9bb753eaced0.png)

21. Selanjutnya melakukan konfigurasi router.php


![21](https://user-images.githubusercontent.com/62321785/87149333-366d1900-c2da-11ea-8171-8a1d71765e49.png)

22. Untuk memberikan title dengan mengubah bagian title . Kemudian menghapus code pada library dan mengubah template seperti berikut.

![header](https://user-images.githubusercontent.com/62321785/87157931-290b5b00-c2e9-11ea-838d-91661f8ab30e.png)

23. Dan ini adalah hasil runnya

![23 2](https://user-images.githubusercontent.com/62321785/87149346-3a00a000-c2da-11ea-80a2-6e516214737b.png)

24. Setelah itu adalah pembuatan form register yaitu data pada auth-register.html di copy kedalam register.php . 
    Kemudian hapus bagian header dan register

![register super baru](https://user-images.githubusercontent.com/62321785/87149220-0aea2e80-c2da-11ea-8418-2a6cfe403ef2.png)

25. Kemudian pada controller , user.php yaitu menambahkan fungsi untuk pemanggilan register


![25](https://user-images.githubusercontent.com/62321785/87149355-3cfb9080-c2da-11ea-97aa-5e857df04dee.png)

26. Dan hasilnya setelah dirun adalah seperti berikut


![26 1](https://user-images.githubusercontent.com/62321785/87149358-3f5dea80-c2da-11ea-96e8-af6a4661ae52.png)

27. Selanjutnya adalah membuat fungsi pada register yaitu pada user.php untuk menginput ke dalam database

![27](https://user-images.githubusercontent.com/62321785/87149365-4127ae00-c2da-11ea-8d75-565cc2e6a70e.png)


28. Kemudian pada folder Model membuat file M_user.php dan kodingnya sebagai berikut

![28](https://user-images.githubusercontent.com/62321785/87160024-79d08300-c2ec-11ea-8401-78653c2a5f21.png)

29. Selanjutnya membuat koding validasi

![29](https://user-images.githubusercontent.com/62321785/87149371-44229e80-c2da-11ea-98e4-170989cd18d3.png)


30. Pada koneksi.php adalah untuk menyambungkan kedatabase

![30](https://user-images.githubusercontent.com/62321785/87149373-4553cb80-c2da-11ea-86ba-8df18092ab27.png)


31. Kemudian untuk mencobanya yaitu masukkan data pada register


![31](https://user-images.githubusercontent.com/62321785/87149377-4684f880-c2da-11ea-9d31-5476fe6e00ae.png)

32. Kemudian masuk dengan data yang tadi telah dibuat

![32](https://user-images.githubusercontent.com/62321785/87149201-0291f380-c2da-11ea-885f-8a51140f3ea8.png)

33. Dan berhasil login
    Apabila email atau yang dimasukkan salah maka akan muncul pemberitahuan email salah.

![33](https://user-images.githubusercontent.com/62321785/87149204-04f44d80-c2da-11ea-9ac0-419e41aad020.png)

34. Dan apabila telah melakukan registrasi maka data akan muncul pada database.
![final](https://user-images.githubusercontent.com/62321785/87160020-7806bf80-c2ec-11ea-92cf-eb5abd4060bd.png)


