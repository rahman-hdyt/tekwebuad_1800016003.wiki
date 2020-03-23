Langkah-langkah menginstall angular pada windows 10:
1. Pertama adalah download dan install nodejs pada komputer. untuk langkah-langkah install nodejs ada pada praktikum sebelumnya.
2. jika sudah install nodejs, selanjutnya installasi angular. Caranya buka command prompt lalu masukkan perintah "npm install -g @angular/cli". Kemudian proses download dan install akan berjalan.
3. Setelah proses instalasi selesai, masukkan perintah "ng --version" untuk mengecek versi anguglar yang terinstall.
4. Setelah itu masukkan perintah "ng new tekweb1800016003" untuk membuat folder aplikasi baru pada local komputer.
5. Setelah folder tekweb1800016003 jadi, selanjutnya buat file baru dengan nama halaman-utama.html dan letakkan file pada folder tekweb1800016003/src/. Isi dari file ini adalah : 
<html>
    <head>
    </head>
    <body>
        <h1>Rahman Hidayat</h1>
        <h3>1800016003</h3>

        <ul>
            <li><a>Praktikum 3</a></li>
            <li><a>Praktikum 4</a></li>
            <li><a>Praktikum 5</a></li>
            <li><a>Praktikum 6</a></li>
            <li><a>Praktikum 7</a></li>
            <li><a>Praktikum 8</a></li>
            <li><a>Praktikum 9</a></li>
            <li><a>Praktikum 10</a></li>
        </ul>
    </body>
</html>

6. Kemudian unggah atau push file tekweb1800016003 ke repositori github yang telah dibuat minggu lalu.
7. Sebelum melakukan upload pastikan di PC atau laptop sudah tersedia git. jika sudah buka folder yang akan diuploud klik kanan diarea kosong lalu pilih git bash here. Setelah muncul command promt masukkan perintah "git init" untuk inisialisasi lalu enter. kemudian masukkan perintah "git add ." untuk memasukkan semua file dalam foldernya. lalu masukkan perintah "git commit -m "first project"" lalu enter. setelah itu masukkan perintah "git remote add origin https://github.com/rahman-hdyt/tekwebuad_1800016003.git" lalu tekan enter. Terakhir masukkan perintah "git push -u origin master". lalu akan diminta username dan password akun github kita. Setelah itu refresh halaman github. SELESAI.