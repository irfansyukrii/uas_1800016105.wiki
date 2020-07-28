Pada pertemuan terakhir ini kita akan membua sebuah Aplikasi dengan AngularJs dan Codeigniter yang didalamnya terdapan login Form
buat projek angular terlebih dahulu pada local disk C dengan peritnah

1. buat projek angular terlebih dahulu pada local disk C dengan peritnah
ng new project-uas

dan hasilnya kurang lebih seperti ini 
![](https://user-images.githubusercontent.com/62322848/88647375-28980000-d0f0-11ea-99a6-e74ef8c0bb60.PNG) 

2. install material design pada projek angular kita dengan perintah

ng add @angular/material
![](https://user-images.githubusercontent.com/62322848/88647379-29c92d00-d0f0-11ea-9208-07bb4a5a2f45.PNG) 

3. buat component baru hapus, home, login, tambah dengan perintah

ng g c login // untuk halaman login
ng g c home // untuk halaman home
ng g c tambah // untuk dialog tambah data
ng g c hapus // untuk dialog hapus

dan hasil foldernya akan seperti ini 
![](https://user-images.githubusercontent.com/62322848/88647383-29c92d00-d0f0-11ea-8c03-3766d076d19f.PNG) 

4. buat file material.ts pada folder app lalu masukan code berikut image image 
![](https://user-images.githubusercontent.com/62322848/88647386-2a61c380-d0f0-11ea-8778-396c6aed045a.PNG)
5. setelah itu pada app.module.ts masukan code seperti berikut 

![](https://user-images.githubusercontent.com/62322848/88647390-2afa5a00-d0f0-11ea-9a86-492d68278f17.PNG)

6. atur routingnya seperti berikut 

![](https://user-images.githubusercontent.com/62322848/88647393-2b92f080-d0f0-11ea-9e32-02ee64bdbb0a.PNG) 

7. pada app.component.html ubah jadi seperti ini 

![](https://user-images.githubusercontent.com/62322848/88647394-2c2b8700-d0f0-11ea-8522-723178959892.PNG)

8. codingan untuk login.component.html 

![](https://user-images.githubusercontent.com/62322848/88647397-2cc41d80-d0f0-11ea-85ec-df9e76f85772.PNG) 

9. tambahkan fungsi masuk pada login.component.ts seperti gambar berikut 

![](https://user-images.githubusercontent.com/62322848/88647399-2d5cb400-d0f0-11ea-8856-8506e86c601e.PNG)) 

10. codingan untuk login.component.css 

![](https://user-images.githubusercontent.com/62322848/88647402-2df54a80-d0f0-11ea-80b4-e45ffbf4c595.PNG)
11. tampilan halaman login login 
![](https://user-images.githubusercontent.com/62322848/88647404-2e8de100-d0f0-11ea-94a8-ec530dfb034c.PNG)
12. codingan untuk home.component.html 

![](https://user-images.githubusercontent.com/62322848/88647407-2e8de100-d0f0-11ea-93e1-a40d8a58211e.PNG) 

13. codingan untuk home.component.css 

![](https://user-images.githubusercontent.com/62322848/88647411-2fbf0e00-d0f0-11ea-9dac-406a403601b1.PNG) 

14. codingn untuk home.component.ts 

![](https://user-images.githubusercontent.com/62322848/88647413-2fbf0e00-d0f0-11ea-8878-1d332d34e346.PNG)
![](https://user-images.githubusercontent.com/62322848/88647415-3057a480-d0f0-11ea-821f-110f71eadf8d.PNG) 

15. dan beginilah tampilan home home 
![](https://user-images.githubusercontent.com/62322848/88647416-30f03b00-d0f0-11ea-9e6d-b4bdd22a2c25.PNG)

16. berikutnya kita ubah codingan tambah.component.html menjadi seperti berikut 

![](https://user-images.githubusercontent.com/62322848/88647419-3188d180-d0f0-11ea-95b0-43c0d4e45f60.PNG) 

17. tambah.component.css 

![](https://user-images.githubusercontent.com/62322848/88647421-32216800-d0f0-11ea-9a49-139aca000b2c.PNG) 

18. tambah.component.ts 

![](https://user-images.githubusercontent.com/62322848/88647423-32b9fe80-d0f0-11ea-87b3-13ee41d4e3ee.PNG)

19. tampilan dialog tambah dialog tambah 
![](https://user-images.githubusercontent.com/62322848/88647425-33529500-d0f0-11ea-8deb-bc3e487699a3.PNG)
20. berikutnya kita ubah hapus.component.html menjadi seperti ini 

![](https://user-images.githubusercontent.com/62322848/88647429-33eb2b80-d0f0-11ea-95ca-187f673c80ca.PNG) 

21. hapus.component.css 

![](https://user-images.githubusercontent.com/62322848/88647431-33eb2b80-d0f0-11ea-8320-d35b8401149a.PNG)

22. hapus.component.ts 

![](https://user-images.githubusercontent.com/62322848/88647432-3483c200-d0f0-11ea-9879-82325df57a7c.PNG)

23. tampilan dialog hapus komik dialog hapus 
![](https://user-images.githubusercontent.com/62322848/88647434-351c5880-d0f0-11ea-9560-a1e3a01dd35a.PNG)
24. setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database project_uas dengan nama tabel komik dan sesuaikan kolomnya seperti dibawah ini 

![](https://user-images.githubusercontent.com/62322848/88647437-35b4ef00-d0f0-11ea-9217-fb983d7548de.PNG)

25. selanjutnya config/database.php configurasikan menjadi seperti ini agar dapat membaca database project_uas 

![](https://user-images.githubusercontent.com/62322848/88647439-364d8580-d0f0-11ea-86d2-198458410080.PNG)

26. kita buat controller baru bernama komik.php dan masukan codingan fungsi CRUD seperti berikut 

![](https://user-images.githubusercontent.com/62322848/88647444-36e61c00-d0f0-11ea-8fd4-a68021434554.PNG)

27. jika sudah pada config/config.php ubah link base_url menjadi seperti ini 

![](https://user-images.githubusercontent.com/62322848/88647446-38174900-d0f0-11ea-8e08-a077bdff88cb.PNG)

28. setelah itu kita integrasikan project angular yang sudah kita buat dengan rest-api yang sudah kita konfigurasi. pada project daftar komik kita buat services api dengan perintah

 ng g service api

jika sudah tambah fungsi" berikut 

![](https://user-images.githubusercontent.com/62322848/88647354-23d34c00-d0f0-11ea-9a31-d1db4dd44b22.PNG)

29. sebelumnya pastikan dulu mysql dan apache pada xampp sudah nyala lalu coba kita jalankan project_uas kita dengan perintah
ng serve

![](https://user-images.githubusercontent.com/62322848/88647357-25047900-d0f0-11ea-88e8-1bc79d580c1b.PNG)

30. dan inilah testing web aplikasi kita image

![](https://user-images.githubusercontent.com/62322848/88647360-259d0f80-d0f0-11ea-888f-6f1789967b66.PNG)
Fungsi CRUD

***

Create image
![](https://user-images.githubusercontent.com/62322848/88647362-2635a600-d0f0-11ea-80ef-1a442fb37814.PNG)
Read image
![](https://user-images.githubusercontent.com/62322848/88647365-26ce3c80-d0f0-11ea-91a7-8f91d9d2ce33.PNG)
Update image
![](https://user-images.githubusercontent.com/62322848/88647368-2766d300-d0f0-11ea-87f5-b04c34dd2ed9.PNG)
Delete image
![](https://user-images.githubusercontent.com/62322848/88647372-27ff6980-d0f0-11ea-8908-bae25f26d073.PNG)
