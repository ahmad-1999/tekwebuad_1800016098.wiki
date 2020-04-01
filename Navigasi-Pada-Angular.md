1. Buatlah halaman baru di project angular kalian kemarin masing masing (dengan perintah ng generate )
2. Buatlah navigasi ke halaman baru tersebut dan juga navigasi untuk kembali
3. Push hasil pekerjaan diatas ke github masing masing

langkah -langkah 
1. Pertama membuat tambahan component praktikum 1, 2 dan 3 dengan perintah _ng g component pages/praktikum1,2,3_ seperti dibawah ini.

![1 ng](https://user-images.githubusercontent.com/62317026/78128940-f4157f80-7440-11ea-9202-4692163fc04d.png)

2. Ketika sudah selesai dan tampil isi pages baru dengan nama (praktikum 1, 2 dan 3) lalu kita cek dengan text editor seperti dibawah ini.

![2](https://user-images.githubusercontent.com/62317026/78129129-4bb3eb00-7441-11ea-9096-2d8c98d150c4.png)

3. Lalu kita membuka bagian **app.module.ts** untuk dapat melihat import dan declarations yang kita buat. dan lalu copy dan pindahkan ke **app-routinlu.tg.modus**, yang di import ada lah praktikum 1, 2 dan 3 yang sudah saya tandai.

![image](https://user-images.githubusercontent.com/62317026/78130232-1f00d300-7443-11ea-979e-b0524c25e500.png)

4. Lalu pada bagian **app-routing.module.ts**, paste yang sudah kita copy. kemudian kita membuat path baru dengan nama path 'praktikum1,2 dan 3' dan component: Praktikum(1,2,3)Component. seperti gambar dibawah ini.

![image](https://user-images.githubusercontent.com/62317026/78130586-c54cd880-7443-11ea-8d48-5a49bc383ff4.png)

5.Kita buka pada bagian **halaman-utama.html** disini kita membuat bagian yang akan kita bikin link. contoh dibawah ini sesuai yang sudah saya tandai dan tambahkan <router-outlet></router-outlet> untuk menghubungkan praktikum3.component.html dengan halaman-utama.html seperti dibawah ini.

![image](https://user-images.githubusercontent.com/62317026/78131185-d518ec80-7444-11ea-8dc4-2ae6673e0b95.png)

6. Pada bagian ini adalah isi dari sebuah link praktikum, edit sesuai keinginan.

![image](https://user-images.githubusercontent.com/62317026/78131458-4ce71700-7445-11ea-89c8-2a1cfda2b555.png)

7. Maka hasilnya seperti dibawah ini, sebelum itu masuk cmd lalu cari posisi file projek kemudian masukkan perintah (ng serve) dan Kemudian open new tab pada browser lalu search localhost:4200 untuk melihat hasil projek yang sudah dibuat.

![image](https://user-images.githubusercontent.com/62317026/78136371-ace1bb80-744d-11ea-82ad-c032934f8568.png)

![image](https://user-images.githubusercontent.com/62317026/78131621-920b4900-7445-11ea-8a91-1a87f1e139dc.png)

8. Tambah kan perintah Back pada bagian halaman-utama.html

![image](https://user-images.githubusercontent.com/62317026/78132220-8a986f80-7446-11ea-81d5-4f87712f5e86.png)

9. hasil nya Seperti dibawah ini.

![image](https://user-images.githubusercontent.com/62317026/78132290-af8ce280-7446-11ea-8496-502e1a8726d6.png)

10. Lalukan push yang sudah di modifikasi seperti di bawah ini dengan perintah _git commit -m "modifikasi"_ setelah itu perintah _git push origin master_ seprti dibawah ini. 

![image](https://user-images.githubusercontent.com/62317026/78135305-df8ab480-744b-11ea-9fd1-f73c3b866121.png)

11. Dan hasilnya seperti dibawah ini pada folder src sudah muncul tulisan modifikasi. 

![image](https://user-images.githubusercontent.com/62317026/78135623-62ac0a80-744c-11ea-9140-ae01a0ef4626.png)


