*Technical Design Document*

image:media/image1.png[Shape,width=612]**[Incremental Game]**

*Content version history*

[cols=",,,",]
|===
|*Time* |*Ver* |*Author* |*Changes/improvement*

|12-09-2021 |0.0 |Rizky |Membuat Incremental Game

|03-10-2021 |0.1 |Rizky |Implementasi save/load user progress (local) &
setup and fire analytics
|===

*Table of Content*

about:blank[[.underline]#Template Version history1#]

about:blank[[.underline]#Content version history2#]

about:blank[[.underline]#Table of Content3#]

about:blank[[.underline]#1Introduction4#]

about:blank[[.underline]#2Technical Overview4#]

____
about:blank[[.underline]#2.1Target System Requirements4#]

about:blank[[.underline]#2.2Tools Used4#]

about:blank[[.underline]#2.3Engines & Middleware5#]

about:blank[[.underline]#2.4File Format5#]

about:blank[[.underline]#2.5Technical Code5#]
____

about:blank[[.underline]#3Technical Feature5#]

____
about:blank[[.underline]#3.1Feature A5#]

about:blank[[.underline]#3.2Feature B6#]
____

about:blank[[.underline]#4Technical Design6#]

____
about:blank[[.underline]#4.1System Architecture6#]

about:blank[[.underline]#4.2Class Diagram7#]

about:blank[[.underline]#4.3Database Diagram8#]
____

about:blank[[.underline]#5Administrative Data8#]

____
about:blank[[.underline]#5.1Server8#]

about:blank[[.underline]#5.2Database8#]

about:blank[[.underline]#5.3Other8#]
____

about:blank[[.underline]#6Reusable Codes8#]

____
about:blank[[.underline]#6.1FB Module8#]

about:blank[[.underline]#6.2Blablabla Module9#]
____

about:blank[[.underline]#7Other Notes9#]

￼

[arabic]
. *Introduction*

____
*Incremental game merupakan game di mana player diharuskan mengumpulkan
koin dalam game untuk membuka resource berikutnya. Kita hanya perlu
mengklik koin dan upgrade coin untuk mendapatkan pencapaian yang
terbuka. Koin ini juga dapat dihasilkan secara otomatis jika membuka
lebih banyak resource yang tersedia.*
____

[arabic]
. {blank}
+
____
*_Purpose & Objective_*
____

____
_Incremental game bergenre casual yang dapat dimainkan ketika orang
sedang santai. Tujuan utama dari game ini adalah mendapatkan koin
sebanyak-banyaknya dari resource yang tersedia._
____

[arabic, start=2]
. {blank}
+
____
*_Project Scope_*
____

____
_Pada game ini akan diimplementasikan fitur-fitur sebagai berikut:_
____

* _Auto Collect System_
* _Incremental_
* _Tap Upgrade_
* _Level Upgrade_
* _Resource Unlock_
* _Resources Achievement_
* _Save Data to Cloud and Local_
* _Load Data from Local Load Data from Cloud_

[arabic, start=2]
. *Technical Overview*
[arabic]
.. {blank}
+
____
*_Target System Requirements_*
____

____
*Platform/OS*: Android 4.1 API level 16

*RAM*: 512MB
____

[arabic, start=2]
. {blank}
+
____
*_Tools Used_*
____

[cols=",,",]
|===
|*Users* |*Tool* |*Use*
|*Prog* |Java SDK |*Jdk_v1.8.0 and jre_v1.8.0*
|*Prog* |Firebase SDK |*Ver 8.3.0*
|*Prog* |Unity |*Ver 2018.3.3f1*
|===

[arabic, start=3]
. {blank}
+
____
*_Engines & Middleware_*
____

Game ini akan dibuat dengan menggunakan Unity2D game engine.

[arabic, start=4]
. {blank}
+
____
*_File Format_*
____

[cols=",,",]
|===
|*File type* |*Extension* |*Description*
|*Image Assets* |.png |Image used in game
|*Sound Assets* |.mp3 |SFx used in game
|*Code Script* |.cs |Game Script unity
|===

[arabic, start=5]
. {blank}
+
____
*_Technical Code_*
____
[arabic]
.. {blank}
+
____
*Technical specification*
____

[cols=",",]
|===
|*Type* |*Description*
|*Platform* |Android Mobile
|*Programming Language* |C#
|===

[arabic, start=3]
. *Technical Feature*
[arabic]
.. {blank}
+
____
*_Auto Collect System_*
____

____
_Pada sesi ini, dibuat sistem pengumpulan koin otomatis dimana ketika
pemain mengklik koin, koin secara otomatis dikumpulkan dan disimpan,
kemudian ditampilkan di antarmuka._
____

[arabic]
. {blank}
+
____
*Solution 1 - Resource UI*
____

____
*Persiapan Pertama menyiapkan toggle mode lain pada resource UI,
kemudian menambahkan script untuk mengubah tampilan resource UI.*
____

[arabic, start=2]
. {blank}
+
____
*Solution 2 - Info Gold*
____

____
*Menampilkan Info Gold Membuat game object baru yang nantinya akan
menampilkan gold info kemudian memodifikasi script pada game manager*
____

[arabic, start=3]
. {blank}
+
____
*Selected Implementation*
____

_Selected Implementation Implementasi yang digunakan adalah membuat UI
terlebih dahulu dan membuat script gamemanager.cs yang berisi tentang
modifikasi script untuk menyimpan dan menampilkan fitur auto collect
system._

[arabic, start=2]
. {blank}
+
____
*_Incremental Tap_*
____

_Penjelasan fitur dan problem yang dihadapi, dan solusinya Pada fitur
ini bagaimana cara agar object coin dapat di tap dan coin akan
bertambah._

[arabic]
. {blank}
+
____
*Solution 1 - Tap Collect*
____

Membuat game object baru yang menampilkan tap text ketika di klik,
kemudian menambahkan script bernama TapText.cs yang dimasukkan ke dalam
game object Tap Text.

[arabic, start=2]
. {blank}
+
____
*Selected Implementation*
____

*Memasukkan script TapText.cs dalam game object Tap Text dan
memodifikasi script GameManager agar dapat di tap oleh player.*

[arabic, start=3]
. {blank}
+
____
*_Upgrade Level/Resource_*
____

*_Fitur ketika player dapat mengupgrade level ketika coin yang sudah
terpenuhi._*

[arabic]
. {blank}
+
____
*Solution 1 - Button Resource*
____

Memodifikasi script pada ResourceController lalu akan menambahkan button
listener agar dapat diclik pada saat upgrade

[arabic, start=2]
. {blank}
+
____
*Selected Implementation*
____

*Pada script ResourceController menambahkan button dan listener pada UI
sehingga dapat di klik*

[arabic, start=4]
. {blank}
+
____
*_Unclock Resource_*
____

*Fitur ketika player dapat meng-unlock resources yang tersedia
menggunakan coin yang diperoleh.*

[arabic]
. {blank}
+
____
*Solution 1 - New Resource*
____

Memodifikasi script pada ResourceController lalu akan menambahkan system
unclock ketika recource UI dikllik maka recource akan terbuka

[arabic, start=2]
. {blank}
+
____
*Solution 2 - Script Game Manager*
____

Memodifikasi script pada Game Mananger,disini digunakan untuk
memunculkan hanya satu buah resource yang terbuka ketika koin terpenuhi

[arabic, start=3]
. {blank}
+
____
*Selected Implementation*
____

*Pada script ResourceController menambahkan button dan listener pada UI
sehingga dapat di klik*

[arabic, start=5]
. {blank}
+
____
*_Achievment_*
____

*Fitur ketika player dapat melihat pop up achievement ketika pencapaian
terpenuhi*

[arabic]
. {blank}
+
____
*Solution 1 - UI Achievement*
____

Membuat UI Achievement,lalu Membuat game object baru dengan mengatur
Rect-Transform agar peletakan pop up sesuai dengan yang diinginkan.

[arabic, start=2]
. {blank}
+
____
*Solution 2 - AchievementController.cs*
____

Membuat script ini dibuat sebagai singleton, agar memudahkan pemanggilan
event achievement yang terlalu beragam. Script ini juga dibuat untuk
memunculkan pop up pencapaian terbuka.

[arabic, start=3]
. {blank}
+
____
*Selected Implementation*
____

*Membuat UI Achievement dengan menggunakan Rect-Transform. Kemudian
memasukkan script AchievementController.cs ke game object Achievement
Controller*

[arabic, start=6]
. {blank}
+
____
*_Save/Load User Progress Local_*
____

*Save data seperti data banyak koin dan level resource di Cloud Storage
dan Local Storage Lalu ketika Data akan digunakan untuk meload data,maka
data akan load ke local device. Ketika data yang ada di local storage
dihapus, maka data bisa dipulihkan dengan mengambil data dari cloud.*

[arabic]
. {blank}
+
____
*Solution 1 - UserProgressData*
____

Data yang menampung variabel-variabel yang akan di save, misalnya banyak
koin, level resource.

[arabic, start=2]
. {blank}
+
____
*Solution 2 - PlayerPrefs*
____

Mngecek key data di PlayerPrefs. Jika didapatkan key data, maka load
data tersebut menggunakan PlayerPrefs. Data yang akan di load dalam
bentuk JSON, maka harus di konversi ke class UserProgressData.

[arabic, start=3]
. {blank}
+
____
*Selected Implementation*
____

*Untuk mengatur script dari UserProgressData.cs lalu akan di di Load
dalam bentuk JSON agar progress user dapat di load.Controller*

[arabic, start=7]
. {blank}
+
____
*_Save/Load User Progress Local_*
____

*Save data Ketika data yang ada di local storage dihapus, maka data bisa
dipulihkan dengan mengambil data dari cloud.*

[arabic]
. {blank}
+
____
*Solution 1 - JSON*
____

Mendapatkan storage cloud difirebase. Lalu Data JSON tersebut yang
nantinya akan disimpan di storage cloud yang didapatkan tadi. Data JSON
juga akan disimpan di local storage dengan menggunakan PlayerPrefs.

[arabic, start=2]
. {blank}
+
____
*Solution 2 - Cloud Storage*
____

Mendapatkan data dari cloud storage dengan cara menambahkan upload ke
cloud pada fungsi save dan menambahkan parameter true pada pemanggilan
save yang berada di script UserDataManager.cs dan ResourceController.cs

[arabic, start=3]
. {blank}
+
____
*Selected Implementation*
____

*Pertama-tama, dapatkan cloud storage-nya terlebih dahulu. Kemudian kita
cari datanya dalam bentuk JSON. Lalu akan dikonversi data JSON tersebut
ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka
load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka
load game dari local storage.*

[arabic, start=4]
. *Technical Design*
[arabic]
.. *_Class Diagram_*
![ClasDiagram (1)](https://user-images.githubusercontent.com/75460067/136209269-86ab56f2-22c4-4a7c-a1b1-4c25b28cd460.jpg)

.. *_Activity Diagram_*
![image](https://user-images.githubusercontent.com/75460067/136209573-395d818f-1b06-40c4-9969-b970d069e61d.png)
. {blank}
+
____
*Administrative Data*
____
[arabic]
.. {blank}
+
____
*_Server_*
____

[cols=",,",]
|===
|Item |Value |Note
|Host IP | |
|Domain name | |
|Username | |
|Password | |
|===

[arabic, start=2]
. {blank}
+
____
*_Database_*
____

[cols=",,",]
|===
|Item |Value |Note
|Host IP | |
|Domain name | |
|Server username | |
|Sserver password | |
|DB username | |
|DB password | |
|===

[arabic, start=3]
. {blank}
+
____
*_Other_*
____

[cols=",,",]
|===
|Item |Value |Note
|Google store account | |
|Google Firebase account |Rizki123304@gmail.com |Akun firebase
|Apple developer id | |
|Username | |
|Password | |
|===

[arabic, start=6]
. *Reusable Codes*

* _GameManager.cs: digunakan untuk mengatur UI, auto collect,
incremental tap, upgrade resources, unlock resources_
* _ResourceController.cs: digunakan untuk membuat resource button,
incremental tap, upgrade level, unlock resources dan menampilkan
achievement pop up._
* _TapText.cs: digunakan untuk menampilkan text ketika sprite coin
diklik_
* _AchievementController.cs: digunakan untuk menampilkan pop up
achievement ketika pencapaian terbuka_
[arabic]
. {blank}
+
____
*_Modul Audio_*
____
[arabic]
.. {blank}
+
____
*Description*
____

____
Modul AudioResource digunakan untuk mengimplementasikan audio pada
button dan pop up
____

[arabic, start=2]
. {blank}
+
____
*How to Use*
____

____
*Dengan cara menambah componen audiosource pada setiap button dan di
game objek Achiement, lalu dengan menambah script Audio.Play();*
____

[arabic, start=7]
. *Other Notes*

_Notes lain yang perlu dicatat dalam project yang ada._
