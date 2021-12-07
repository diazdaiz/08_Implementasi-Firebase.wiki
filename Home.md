# Technical Design Document
#  [Incremental Game]

Content version history

Time	Ver	Author	Changes/improvement
07-12-2021	0.0	Diaz	Initial Document
 
## 1	Introduction

Incremental game merupakan sebuah project unity yang dapat dijadikan base untuk game incremental. Projek ini dapat dikembangkan menjadi berbagai game misal seperti tap game ataupun idle tap game.

### 1.1	 Purpose & Objective
Incremental game yang akan dijadikan game casual ini dapat menghilangkan rasa bosan dengan memberikan pemain level, status, maupun reward dengan memainkan game ini ataupun hanya dengan menunggu. Projek game ini dapat dikembangkan seperti game dengan boss, level player, item, support hero yang menyerang boss itu tiap beberapa detik, dan lain-lain.


### 1.2	 Project Scope
Pada base game ini, diimplementasikan fitur-fitur berikut:
•	Gold
•	Tap Collect
•	Auto Collect
•	Unlock resource status
•	Upgrade resource level
•	Achievement
•	Save system























## 2	Technical Overview
### 2.1	 Target System Requirements
Platform/OS: Android 8.1 (Oreo) API level 27
RAM: 512MB
### 2.2	 Tools Used
Users	Tool	Use
Diaz	Unity	Ver 2018.3.3f1
Diaz	Android Studio	SDK Ver 31.1.4
### 2.3	 Engines & Middleware
Game ini dibuat menggunakan Unity2D game engine. Fitur seperti tap, unlock resource status, upgrade resource level, akan dihandle oleh event engine tersebut sehingga memudahkan proses programming. Asset gambar, penataan pada button, gold, dan panel juga akan menggunakan engine tersebut.

### 2.4	 File Format
File type	Extension	Description
Asset	.PNG	Image used in project
Code Script	.cs	Game Script

### 2.5	Technical Code
#### 2.5.1	Technical specification
Type	Description
Platform	Android Mobile
Programming Language	C#













## 3	Technical Feature
### 3.1	Gold
Pada projek ini, Gold merupakan fitur utama yang akan diimplementasikan pada game. Gold dapat digunakan untuk fitur-fitur lainnya.
#### 3.1.1	Solution 1  
Dibuat script UserProgressData.cs yang dibuat agar dapat diserialize juga menyimpan salah satu variabelnya adalah gold, dengan begini kita dapat menyimpan user progress secara fleksibel, fleksibel disini dimaksudkan dengan dapat diubahnya format file dari user progress ini. 
##### 3.1.2	Solution 2
Dibuat variabel gold pada resource controller, yang akan disave menggunakan playerprefs.
#### 3.1.3	Selected Implementation
Kita memilih solusi pertama, yaitu membuat class UserProgressData.cs, dengan diubahnya format file dari user progress, penyimpanan data akan lebih mudah nantinya.

### 3.2	Tap Collect
Pada projek ini, dibuat fitur utama untuk mendapatkan gold, yaitu tap pada suatu area tertentu agar mendapatkan gold.
#### 3.2.1	Solution 1  
Dapat menggunakan fitur event dari unity, yaitu event saat pointer baru saja pencet layer area tap yang bagian dari canvas.
#### 3.2.2	Solution 2
Dapat menggunakan game objek yang diberi collider.
#### 3.2.3	Selected Implementation
Kita memilih solusi pertama, karena tap area bersifat user interface, maksudnya tap area akan dirasa lebih akurat jika menggunakan canvas ketimbang game objek.


### 3.3	Auto Collect
Pada projek ini, juga dibuat fitur sampingan untuk mendapatkan gold, yaitu auto collect gold berdasarkan resource yang telah dibuka.
#### 3.3.1	Solution
Dibuat fungsi CollectPerSecond pada GameManager, yang menerima input 0.1 dari penjumlahan tiap level yang dikalikan oleh resource.
#### 3.3.2	Note
Nilai 0.1 bersefat sementara, akan dibuat penyesuaian kedepannya saat projek ini dibuat menjadi game incremental yang lebih jadi.
### 3.4	Unlock Resource Status
Fitur ini merupakan fitur yang membuat game ini menjadi lebih dapat dijelajahi, yaitu unlock status, implementasinya beragam, misal dapat berupa item, hero baru, dan lainnya.
#### 3.4.1	Solution
Dibuat fungsi UnlockResource, dimana fungsi ini memanggil fungsi lainnya yaitu GetUnlockCost, bila gold kurang dari unlock cost, maka resource belum bisa diunlock, sebaliknya fungsi akan mengset variabel isUnlocked menjadi true. Fungsi ini dipanggil saat kita mencoba menekan Resource dengan membuat listener UpgradeLevel Jika isUnlocked bernilai true, dan UnlockResource jika isUnlocked bernilai lainnya (false). 

### 3.5	Upgrade Level Resource
Selain Fitur Unlock Resource Status, kita dapat mengupgrade resource yang sudah kita unlock melalui fitur ini, dengan diupgradenya resource, level resource akan terupgrade sehingga gold yang kita dapatkan dari fitur tap collect dan auto collect akan lebih besar.
#### 3.5.1	Solution
Dibuat fungsi UpgradeLevel, dimana fungsi ini memanggil fungsi lainnya yaitu GetUpgradeCost, bila gold kurang dari unlock cost, maka resource belum bisa diupgrade. Fungsi ini dipanggil saat kita mencoba menekan Resource dengan membuat listener UpgradeLevel Jika isUnlocked bernilai true, dan UnlockResource jika isUnlocked bernilai lainnya (false). 


### 3.6	Achievement
Fitur ini merupakan pencapaian user yang diperlihatkan kepada user, dengan begitu, user akan menjadi lebih terdorong untuk mendapatkan pencapaian-pencapaian lainnya.
#### 3.6.1	Solution:
##### 3.6.1.1 Achievement
Dibuat class AchievementController yang dijadikan singleton, dimana kita membuat syarat achievement terbuka. Hal tersebut dibuat dengan cara dibawah class AchievementController, kita membuat class achievement yang dibuat serializable. Lalu dibuatlah list dari achievement yang diserializefield, component yang terdapat pada achievement adalah Title, enumerator AchievementType type, value, dan isUnlocked.
##### 3.6.1.2 Unlock Achievement
Dibuat fungsi UnlockAchievement dimana fungsi ini dipanggil saat Resource baru terbuka yang menerima parameter type dari achievement, dan string apa achievement yang diunlock.
##### 3.6.1.3 Show Achievement
Dibuat fungsi ShowAchievementPopUp yang dipanggil saat fungsi UnlockAchievement dipanggil.



#### 3.6.2	Note
Untuk saat ini, Achievement dibuat hanya saat kita mengunlock resource baru.
### 3.7	Save system
Save system merupakan fitur untuk menyimpan User Progress
#### 3.7.1	Solution 1
Seperti yang telah disebutkan pada 3.1.1 solution 1, Dibuat script UserProgressData.cs yang dibuat dapat diserialize, terdapat progress gold dan List dari int untuk level dari resourcenya 

#### 3.7.2	Solution 2
Menggunakan playerprefs untuk save user progress berupa gold, dan level tiap resource dengan nilai int dan 0 yang berarti belum terbuka.

#### 3.7.3	Selected Implementation
Kita memilih solusi pertama, yaitu membuat class UserProgressData.cs, dengan diubahnya format file dari user progress, penyimpanan data akan lebih fleksible. Fleksible disini kita dapat membuat format file yang berbeda-beda, sehingga dimungkinkan untuk save user progress pada cloud

## 4	Technical Design
### 4.1	 Class Diagram
![](https://github.com/diazdaiz/08_Implementasi-Firebase/blob/main/class%20diagram.png)
### 4.2	 Activity Diagram
 ![](https://github.com/diazdaiz/08_Implementasi-Firebase/blob/main/load%20system%20workflow.png)
 ![](https://github.com/diazdaiz/08_Implementasi-Firebase/blob/main/incremental%20game%20worlkflow.png)




## 5	Administrative Data
### 5.1	 Server
| Item	| Value	| Note |
| --- | --- | --- |
|Host IP	| -	| - |
|Domain name	| -	| - |
|Username	| -	| - |
|Password	| -	| - |
#### 5.2	 Database
| Item	| Value	| Note |
| --- | --- | --- |
|Host IP	| -	| - |
Domain name	| -	| - |
Server username	| -	| - |
Server password	| -	| - |
DB username	| -	| - |
DB password	| -	| - |
### 5.3	 Other
| Item	| Value	| Note |
| --- | --- | --- |
| Google store account	| -	| - |
| Apple developer id	| -	| - |
| Username	| -	| - |
| Password	| -	| - |

## 6	Reusable Codes
### 6.1	 Achievement Controller
#### 6.1.1	Description
Pada achievement controller, achievement type dapat dibuat enumerator lainnya sehingga dimungkinkan untuk membuat achievement dengan tipe lainnya, misal saat gold menyentuh 1.000.000.000, beri achievement dengan title sultan.

#### 6.1.2	How to Use
Pada achievement type, berikan enum baru misal GoldReach. Pada GameManager fungsi update, cek apakah gold melebihi value gold yang telah di reach untuk mendapatkan achievement tersebut, bila iya, panggil fungsi UnlockAchievement.

