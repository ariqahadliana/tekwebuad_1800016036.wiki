1.	Login server menggunakan Jendela + R  = CMD,
Kemudian klik : 
* cd tekweb1800016036
* ng serve
![01](https://user-images.githubusercontent.com/62318676/77916078-b4288e00-72c2-11ea-99e7-9d66f361af6d.png)
 
2.	Masuk kedalam projek dengan resipotory yang kemarin dengan cara localhost:4200,
Kemudian kita mengganti app.html ada folder sebelumnya  =>  C:\Users\ariqah\tekweb1800016036\src\app dengan codingan sebagai berikut : 

<div style="text-align:center">
<h1>
Sistem Informasi UAD
</h1>
<img width="90px" alt="Angular Logo" src="assets/logo.png">
</div>
<h3> Here are some links to help you start :</h3>

<ul>
	<li><a href="">HOME</a></li>
		<li><a href="">STUDENT</a></li>
</ul>
 
![02](https://user-images.githubusercontent.com/62318676/77916040-aa9f2600-72c2-11ea-8516-da3c1e8c93cd.png)

Outputnya : 

![03](https://user-images.githubusercontent.com/62318676/77916045-abd05300-72c2-11ea-91f4-888081d9b4bd.png)
 
3.	Kemudian membuat folder baru pada pages tadi cara :
* $ ng generate component pages/home
* $ ng generate component pages/student
* $ ng generate component pages/teacher

<img width="391" alt="014" src="https://user-images.githubusercontent.com/62318676/77916959-17ff8680-72c4-11ea-8ae0-1d7758ff75b4.PNG">

4.	Berikut tampilan dari output pembuatan folder tadi

![07](https://user-images.githubusercontent.com/62318676/77916052-aecb4380-72c2-11ea-8459-fe8f15bbc147.png)

5.	Terdapat perubahan pada module app yaitu :

* import { HomeComponent } from './pages/home/home.component';
* import { StudentComponent } from './pages/student/student.component';
* import { TeacherComponent } from './pages/teacher/teacher.component';

disini import berfungsi sebagai pemanggil agar biasa ngelink pada forder yang dituju.

![08](https://user-images.githubusercontent.com/62318676/77916056-affc7080-72c2-11ea-8d93-a1ccc5915895.png)

6.	Setelah mengedit di app- module , kemudian kita ke app-routing yang mana berguna untuk link real di pemanggilan menghubungkan  component-component

* import { HomeComponent } from './pages/home/home.component';
* import { StudentComponent } from './pages/student/student.component';
* import { TeacherComponent } from './pages/teacher/teacher.component';


const routes: Routes = [
{
	path:'home',
	component:HomeComponent
},
{
	path:'student',
	component:StudentComponent
},
{
	path:'teacher',
	component:TeacherComponent
}	
];

![09](https://user-images.githubusercontent.com/62318676/77916058-b0950700-72c2-11ea-8521-c41371be07ce.png) 

7.	Kemudian kita ke app-component , tuliskan  routerlik untuk semua folder yan tersedia:

<ul>
	<li><a href="" routerLink="/home">HOME</a></li>
		<li><a href="" routerLink="/student" >STUDENT</a></li>
		<li><a href="" routerLink="/teacher" >TEACHER</a></li>
</ul>


<router-outlet></router-outlet>

Router – outlet berguna untuk pemanggilan app-routing

![010](https://user-images.githubusercontent.com/62318676/77916062-b12d9d80-72c2-11ea-9638-232a520d862a.png)

8.	Output dari app-module

Localhost4200/home
![011](https://user-images.githubusercontent.com/62318676/77916067-b1c63400-72c2-11ea-983c-cf86201a06fd.png)

Localhost4200/student
![012](https://user-images.githubusercontent.com/62318676/77916071-b2f76100-72c2-11ea-8315-88daf6d9750f.png)

Localhost4200/teacher
![013](https://user-images.githubusercontent.com/62318676/77916074-b38ff780-72c2-11ea-9eb1-b3017cef1ff2.png)

Ini adalah langkah - langkah untuk upload folder projek yang telah kita buat sebelumnya :

    git init
    git status
    git add .
    git status
    git commit -m "tekweb1800016036"
    git push -u origin master
    git clone https://github.com/ariqahadliana/tekwebuad_1800016036.git
    git push --force origin master

![baru](https://user-images.githubusercontent.com/62318676/77981021-07d2c000-7333-11ea-91ee-101fc80beefb.jpg)

