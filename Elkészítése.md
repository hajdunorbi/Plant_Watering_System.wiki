# Elkészítése
# Fejlesztési Napló
### Október 25.
* **Téma kiválasztása**

Próbáltunk egy olyan témát választani, amelynek megvalósításakor minden kritériumnak eleget tudunk tenni, és még az érdeklődésünket is felkelti. Így jutottunk arra a választásra, hogy egy automata öntöző rendszert csinálunk.
Hosszas keresgélés után sikerült megtalálni minden szükséges alkatrészt, melyeket még aznap meg is rendeltünk!

### November 21.
* **Tervezési fázis**

Az alkatrészek részben megérkeztek, így kezdetét vehette a tervezési fázis. Hosszas tervezgetés után végül a következő áramkör megvalósítása melett döntöttünk:
1.  output rész
![áramkör](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/%C3%A1ramk%C3%B6r.jpg)
2.  input rész

ennél a résznél nem volt sok dolgunk, hiszen néhány alkatrész és kábel összeillesztésével el tudtuk készíteni

### November 28.
* **Megvalósítási fázis**

1. output
![output](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/output.jpg)
2. input
![input](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/input.jpg)

### December 13.
* **Tesztelési fázis**
Miután a kivitelezés megtörtént, minden rendelkezésre állt ahhoz, hogy elkezdjük csatlakoztatni a raspberry pi-hez a kész komponenseket. Hosszas keresgélés után sikerüt megtalálni, a számunkra szükséges pin-eket, amelyek a lentebb látható képen különböző színű, vastag téglalapok jelölnek.
* narancssárga kábel: a nedvességszenzorból érkezik, és egy az egybe rá van kötve a raspberry pi 3.3 V-os pin-jére
* sárga kábel: a nedvességszenzorból érkezik, amelyet egy GROUND pin-re kötöttünk
* zöld kábel: szintén a nedvességszenzorból érketik, ezt pedig egy programozható GPIO(21) pin-re kötöttünk
* barna kábel: vízpumpából érkezik, ezt is egy programozható GPIO(26) pin-re kötöttünk

![kábelezés](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/k%C3%A1belez%C3%A9s.png)