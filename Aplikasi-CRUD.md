Nama : Tia Susanti

NIM  : 1800016130

Kelas : Tekweb Lanjut C

Kelas Praktikum : C

Langkah-langkah untuk membuat Aplikasi CRUD:

- Pertama, buka xampp lalu nyalakan Apache dan MySQL

![image](https://user-images.githubusercontent.com/62322069/87629566-7a8a6e80-c75d-11ea-86e4-ea79bac045cf.png)

- Selanjutnya, bikin database di localhost/phpmyadmin

![image](https://user-images.githubusercontent.com/62322069/87629770-d0f7ad00-c75d-11ea-8d7d-5638e01621da.png)

- Dan, berikut adalah data yg dimasukkan pada user_id, user_nama, user_email, user_pass

![image](https://user-images.githubusercontent.com/62322069/87629920-1a47fc80-c75e-11ea-9fd1-bd13cc127fa5.png)

- Kemudian, koding user_view_edit.php

![image](https://user-images.githubusercontent.com/62322069/87632798-4c5c5d00-c764-11ea-97c7-1f86b9c2e8fd.png)

![image](https://user-images.githubusercontent.com/62322069/87643165-b1b84a00-c774-11ea-91f5-5fe2140ae3d5.png)

- Selanjutnya, koding view_tambah_data.php

![image](https://user-images.githubusercontent.com/62322069/87643307-e62c0600-c774-11ea-91f1-f86ff216b0a4.png)

- Setelah itu, koding user_view.php untuk home page

![image](https://user-images.githubusercontent.com/62322069/87643353-f6dc7c00-c774-11ea-8801-c14d7df25263.png)

![image](https://user-images.githubusercontent.com/62322069/87643387-052a9800-c775-11ea-960f-3d8f20191c11.png)

![image](https://user-images.githubusercontent.com/62322069/87643417-11165a00-c775-11ea-9523-b134c7b975be.png)

- Dan, koding Login.php untuk mengarahkan pengguna ke home page dengan mengisi email dan password dengan benar, jika ada ketidak sesuaian dengan data di database maka akan tampil peringatannya

![image](https://user-images.githubusercontent.com/62322069/87643458-1d9ab280-c775-11ea-80cf-859d38b906b6.png)

- Selanjutnya, koding user.php untuk peringatan bahwa username dan password belum dimasukkan

![image](https://user-images.githubusercontent.com/62322069/87643594-3b681780-c775-11ea-900d-94ed3d28f495.png)

![image](https://user-images.githubusercontent.com/62322069/87643634-47ec7000-c775-11ea-9fa7-5d69f9d3dc40.png)

- Setelah itu, koding M_user.php untuk menghubungkan data pengguna yang sudah terdaftar di database ke form

![image](https://user-images.githubusercontent.com/62322069/87643672-576bb900-c775-11ea-8982-4b7bcbb23444.png)

![image](https://user-images.githubusercontent.com/62322069/87643707-63f01180-c775-11ea-9199-a5c9256b6c34.png)

- Dan, koding user_form.php untuk halaman Login Form dengan CRUD

![image](https://user-images.githubusercontent.com/62322069/87643748-6f433d00-c775-11ea-8ad9-b3346ebaa867.png)

![image](https://user-images.githubusercontent.com/62322069/87643784-7d915900-c775-11ea-9f5f-25caf76d7ad9.png)

![image](https://user-images.githubusercontent.com/62322069/87643883-a1ed3580-c775-11ea-91ff-4c3234f30dbf.png)

- Kemudian, seluruh file digabungkan dalam satu folder dan letakkan di C:\xampp\htdocs

![image](https://user-images.githubusercontent.com/62322069/87630063-727efe80-c75e-11ea-97ec-99195529bd67.png)

- Setelah itu, buka cmd di tempat yang sama dan ketikkan php spark serve 

![image](https://user-images.githubusercontent.com/62322069/87631436-7b250400-c761-11ea-9f4a-838b35bf20b2.png)

- Dan, untuk membuka di browser ketik http://localhost:8080 

![image](https://user-images.githubusercontent.com/62322069/86900336-6af3a000-c135-11ea-8af7-bc99140327d1.png)

- Berikut tampilan hasil dari form login yang sudah dibuat

![image](https://user-images.githubusercontent.com/62322069/87630880-685dff80-c760-11ea-8e4f-a628e2c44bc0.png)

- Selanjutnya, Login dengan data yang di buat pada database menggunakan password

![image](https://user-images.githubusercontent.com/62322069/87630775-203edd00-c760-11ea-8019-9617562e86b8.png)

- Setelah Login sesuai dengan data email dan password yang dibuat pada database berhasil menuju halaman User. Lalu juga bisa klik Logout untuk kembali pada tampilan sebelumnya dan data yang kita simpan tadi akan masuk ke Table dengan tampilan seperti berikut, ketika sudah login kita bisa melakukan CRUD

![image](https://user-images.githubusercontent.com/62322069/87794001-389e1d00-c870-11ea-892b-e2f3e1fa7da7.png)


- Selanjutnya, klik menambahkan data dengan tampilan seperti berikut

![image](https://user-images.githubusercontent.com/62322069/87631639-f090d480-c761-11ea-8844-4fa84fd86f8b.png)

- Setelah itu, sebagai contoh kita tulis namanya susan dan Email nya lalu klik simpan data

![image](https://user-images.githubusercontent.com/62322069/87631732-26ce5400-c762-11ea-9bf9-047245895841.png)

- Kemudian, data yang kita simpan tadi akan masuk ke table dan tampilan seperti ini

![image](https://user-images.githubusercontent.com/62322069/87631831-5b421000-c762-11ea-9496-0b1c906270de.png)

- Lalu, kita coba untuk Edit (Update) data yang sudah kita tambahkan tadi maka tampilan nya seperti berikut

![image](https://user-images.githubusercontent.com/62322069/87631916-8a588180-c762-11ea-879d-6b1b7e78a2e3.png)

- Selanjutnya, kita ubah Emailnya kemudian klik simpan data

![image](https://user-images.githubusercontent.com/62322069/87632153-f89d4400-c762-11ea-9d95-2e03d278854f.png)

- Sehingga, tampilan akan berubah seperti berikut setelah kita Edit data (Update)

![image](https://user-images.githubusercontent.com/62322069/87632291-41ed9380-c763-11ea-8b00-9f6da0c545ad.png)

- Dan, kita coba untuk Delete data dan akan muncul Alert eperti ini " Apakah Anda Yakin Untuk Menghapus Data" ?

![image](https://user-images.githubusercontent.com/62322069/87632588-e4a61200-c763-11ea-9ab7-928ee62f712d.png)

- Maka, setelah klik OK tampilan berubah seperti ini data yang sudah di delete akan terhapus

![image](https://user-images.githubusercontent.com/62322069/87632691-1ae39180-c764-11ea-8558-239b078f793a.png)

- Selanjutnya, buka project yang sudah di simpan dalam satu folder yang di letakkan pada local C:\xampp\htdocs untuk di push ke github klik pada folder project dan arahkan di file explorer setelah itu klik kanan pilih Git Bash Here

![image](https://user-images.githubusercontent.com/62322069/87650524-fd222680-c77b-11ea-8ec5-d440c8de3eaa.png)

- Dan, jangan lupa push ke github dengan langkah-langkah seperti gambar di bawah

![image](https://user-images.githubusercontent.com/62322069/87650663-32c70f80-c77c-11ea-9d8a-a8085266def1.png)

- Terakhir, untuk memastikan apakah project yang kita buat sudah berhasil push ke github klik Code

![image](https://user-images.githubusercontent.com/62322069/87650790-6b66e900-c77c-11ea-83b3-5926a376ec98.png)
