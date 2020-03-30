1.	Login server menggunakan Jendela + R  = CMD,
Kemudian klik : 
cd tekweb1800016036
ng serve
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
$ ng generate component pages/home
$ ng generate component pages/student
$ ng generate component pages/teacher

<img width="424" alt="04" src="https://user-images.githubusercontent.com/62318676/77916563-72e4ae00-72c3-11ea-8200-f9b59eb73a79.png">

![05](https://user-images.githubusercontent.com/62318676/77916047-ad018000-72c2-11ea-9a63-58e942d1f65f.png)

![06](https://user-images.githubusercontent.com/62318676/77916049-ad9a1680-72c2-11ea-83ff-2f645911a662.png)
 


4.	Berikut tampilan dari output pembuatan folder tadi

 



5.	Terdapat perubahan pada module app yaitu :

import { HomeComponent } from './pages/home/home.component';
import { StudentComponent } from './pages/student/student.component';
import { TeacherComponent } from './pages/teacher/teacher.component';

disini import berfungsi sebagai pemanggil agar biasa ngelink pada forder yang dituju.

 


6.	Setelah mengedit di app- module , kemudian kita ke app-routing yang mana berguna untuk link real di pemanggilan menghubungkan  component-component

import { HomeComponent } from './pages/home/home.component';
import { StudentComponent } from './pages/student/student.component';
import { TeacherComponent } from './pages/teacher/teacher.component';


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
 

7.	Kemudian kita ke app-component , tuliskan  routerlik untuk semua folder yan tersedia:

<ul>
	<li><a href="" routerLink="/home">HOME</a></li>
		<li><a href="" routerLink="/student" >STUDENT</a></li>
		<li><a href="" routerLink="/teacher" >TEACHER</a></li>
</ul>


<router-outlet></router-outlet>

Router – outlet berguna untuk pemanggilan app-routing

 

8.	Output dari app-module

Localhost4200/home

 





Localhost4200/student

 


Localhost4200/teacher

 





