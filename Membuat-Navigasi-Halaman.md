Langkah-langkah membuat navigasi halaman pada angular.io

Sebagai contoh.

![image](https://user-images.githubusercontent.com/62322596/78133529-c6cccf80-7448-11ea-84c1-37593d85beb4.png)

Langkah pertama:
Membuat file html dengan nama prak3 yang disimpan di folder tekweb_1800016127 yang sebelumnya sudah dibuat seperti gambar di bawah ini.

![image](https://user-images.githubusercontent.com/62322596/78135224-c255e600-744b-11ea-8d6b-32d33a988229.png)

Langkah kedua:
Membuat halaman dengan cara masuk ke local C dan buka folder tekweb_1800016127.
Selanjutnya click kanan dan pilih Gith Bash Here.
Ketikkan ng g component pages/praktikum3
(untuk halamannya saya membuat dari praktikum3 sampai praktikum10)

![image](https://user-images.githubusercontent.com/62322596/78135821-b4549500-744c-11ea-9091-98320e493a0d.png)

Langkah ketiga:
buka file app.module.ts pada penyimpanan dan copy  import { Pratikum3Component } from './pages/pratikum3/pratikum3.component'; sampai import { Pratikum10Component } from './pages/pratikum10/pratikum10.component'; dan pindahkan ke app-routing.module.ts seperti berikut.

![image](https://user-images.githubusercontent.com/62322596/78144668-18ca2100-745a-11ea-87e3-fa012985aa79.png)

![image](https://user-images.githubusercontent.com/62322596/78144719-2aabc400-745a-11ea-95de-f54206272518.png)

Selanjutnya ketikkan { path:'praktikum3',component:Praktikum3Component }, sampai  { path:'praktikum10',component:Praktikum10Component } di dalam const routes: Routes = []; yang berada di app-routing.module.ts

![image](https://user-images.githubusercontent.com/62322596/78145880-a4907d00-745b-11ea-91fc-77f4c3837623.png)

Langkah keempat:
Tambahkan href="" routerLink pada html agar navigasi halaman bisa di tampilkan dan tambahkan router-outlet></router-outlet agar route2 tersebut berjalan di component utama

![image](https://user-images.githubusercontent.com/62322596/78147220-6b590c80-745d-11ea-9652-a097163d9da8.png)

![image](https://user-images.githubusercontent.com/62322596/78147255-7744ce80-745d-11ea-8b75-04997dc27744.png)

Langkah kelima:
Menambahkan tombol atau perintah untuk kembali dengan cara mengetikkan seperti pada gambar berikut

![image](https://user-images.githubusercontent.com/62322596/78148720-65642b00-745f-11ea-8e1a-c026d630ddad.png)

Dan hasilnya seperti berikut:

![image](https://user-images.githubusercontent.com/62322596/78149150-d99ece80-745f-11ea-8b29-edaee9f912cd.png)

![image](https://user-images.githubusercontent.com/62322596/78149195-e7ecea80-745f-11ea-8e9c-87b666a11edc.png)

![image](https://user-images.githubusercontent.com/62322596/78149240-f6d39d00-745f-11ea-9a3c-cd2e758028ca.png)

![image](https://user-images.githubusercontent.com/62322596/78149328-1074e480-7460-11ea-9277-cc0efe827598.png)


