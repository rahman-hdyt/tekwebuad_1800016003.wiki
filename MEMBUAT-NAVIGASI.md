1. Buka project halaman-utama.html (tugas praktikum sebelumnya) melalui cmd --> ng serve:
![image](https://user-images.githubusercontent.com/62318109/77904352-9c470f00-72ae-11ea-8c4f-a805fb675fcf.png) 

2. Kemudian edit isi dari project sesuai pada modul yang diberikan pada classroom yaitu membuat link HOME dan STUDENT.
3. Masuk ke folder project lalu git-bash dan masukkann perintah "ng generate component pages/home" dan "ng generate component pages/home"
![3](https://user-images.githubusercontent.com/62318109/77904906-89810a00-72af-11ea-8b84-a71d19663881.JPG)
4. Akan terbentuk folder pages yang berisi folder home dan student pada folder src/app
![4](https://user-images.githubusercontent.com/62318109/77905058-cf3dd280-72af-11ea-80a9-6a977193fcac.JPG)
5. Langkah selanjutnya adalah me-link halaman-utama.html dengan folder home dan student yag teah dibuat tadi.
6. caranya buka folder project yaitu tekweb180001003 dengan menggunakan teks editor, disini saya menggunakan VSCODE.
![6](https://user-images.githubusercontent.com/62318109/77912524-ed5dff80-72bc-11ea-850c-3c6a186d9650.JPG)
7. Kemudian buka fie app-routing.module.ts, tambahkan Routes seperti dibawah:
![7](https://user-images.githubusercontent.com/62318109/77912711-37df7c00-72bd-11ea-8623-ead178c0bcbd.JPG)
8. Pada file halaman-utama.html, jangan lupa berikan link yang mengarah ke file home dan student dan dibagian bawah tambahkan code "<router-outlet></router-outlet>"
![8](https://user-images.githubusercontent.com/62318109/77912864-8ab93380-72bd-11ea-8aa7-267f628c3090.JPG)
9. Setelah memberikan link maka tampilannya akan seperti dibawah:
![9](https://user-images.githubusercontent.com/62318109/77913012-c48a3a00-72bd-11ea-8539-daac43414153.JPG)
ketika masuk ke menu home atau student maka isi file akan ditampilkan.
10. 
 



