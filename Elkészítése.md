# Elkészítése
# Fejlesztési Napló
### Október 25.
**Téma kiválasztása**

Próbáltunk egy olyan témát választani, amelynek megvalósításakor minden kritériumnak eleget tudunk tenni, és még az érdeklődésünket is felkelti. Így jutottunk arra a választásra, hogy egy automata öntöző rendszert csinálunk.
Hosszas keresgélés után sikerült megtalálni minden szükséges alkatrészt, melyeket még aznap meg is rendeltünk!

### November 21.
**Tervezési fázis**

Az alkatrészek részben megérkeztek, így kezdetét vehette a tervezési fázis. Hosszas tervezgetés után végül a következő áramkör megvalósítása melett döntöttünk:
* output rész
![áramkör](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/%C3%A1ramk%C3%B6r.jpg)
* input rész

ennél a résznél nem volt sok dolgunk, hiszen néhány alkatrész és kábel összeillesztésével el tudtuk készíteni

### November 28.
**Megvalósítási fázis**

* output  

![output](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/output.jpg)
* input  
A nedvességszenzor két fő részre tudjuk osztani: az érzékelő és a hozzá kapcsolódó összekötő panel, melyen az érzékelő érzékenységét tudjuk állítani egy csavarhúzó segítségével. Maga a nedvességszenzort a raspberry pi 3.3 Voltos pin-jéről tápláltuk meg. A nedvességszenzor a raspberry pi-vel digitális jelekkel kommunikál, tehát vagy 3.3V vagy 0V értéket küld.
![input](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/input.jpg)

### December 13.
**Raspberry Pi beüzemelése**

Az első alkalmazni kívánt SD kártyát sajnos sikerült tönkretenni a Raspbian operációs rendszer telepítésekor, de a második kártyával már sikeresen jártunk, és márcsak arra kellett megoldást találni, hogy valahogyan össze tudjuk kapcsolni a raspberry pi-nket a laptoppal.  
Végül az Ethernet kábeles összeköttetés mellett döntöttünk, és így a VNC Viewer alkalmazás segítségével sikerült megosztani a raspberry pi képét a laptopunkkal.  
Kicsit macerás megoldás volt, hiszen több segédprogramot is le kellett tölteni hozzá, hogy megtaláljuk a raspberry pi-nk ip címét, illetve létre kellett hozni az SD kártyán egy kiterjesztés nélküli ssh fájlt, de így nem volt szükség külön egér, monitor, és billntyű csatlakoztatására.  

### Január 6-10.
**Tesztelési és Kódírási fázis**

Miután a kivitelezés megtörtént, minden rendelkezésre állt ahhoz, hogy elkezdjük csatlakoztatni a raspberry pi-hez a kész komponenseket. Hosszas keresgélés után sikerüt megtalálni, a számunkra szükséges pin-eket, amiket a lentebb látható képen különböző színű, vastag téglalapok jelölnek.

* _narancssárga kábel: a nedvességszenzorból érkezik, és egy az egybe rá van kötve a raspberry pi 3.3 V-os pin-jére_
* _sárga kábel: szintén a nedvességszenzorból érkezik, amelyet egy GROUND pin-re kötöttünk_
* _fekete kábel: vízpumpából érkezik, amelyet szintén egy GROUND pin-re kötöttünk_
* _zöld kábel: a nedvességszenzorból érkezik, ezt egy programozható GPIO(21) pin-re kötöttünk_
* _barna kábel: vízpumpából érkezik, ezt is szintén egy programozható GPIO(26) pin-re kötöttünk_

![kábelezés](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/k%C3%A1belez%C3%A9s.png)

