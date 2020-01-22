# Elkészítése
# Fejlesztési Napló
### Október 25.
**Téma kiválasztása**

Próbáltunk egy olyan témát választani, amelynek megvalósításakor minden kritériumnak eleget tudunk tenni, és még az érdeklődésünket is felkelti. Így jutottunk arra a választásra, hogy egy automata öntöző rendszert csinálunk.
Hosszas keresgélés után sikerült megtalálni minden szükséges alkatrészt, melyeket még aznap meg is rendeltünk!

### November 21.
**Tervezési fázis**

Az alkatrészek részben megérkeztek, így kezdetét vehette a tervezési fázis. Hosszas tervezgetés után végül a következő áramkör megvalósítása mellett döntöttünk:
* output rész
![áramkör](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/%C3%A1ramk%C3%B6r.jpg)
* input rész

ennél a résznél nem volt sok dolgunk, hiszen néhány alkatrész és kábel összeillesztésével el tudtuk készíteni

### November 28.
**Megvalósítási fázis**

* output

A fent reprezentált rajz alapján került megvalósításra az output. A raspberry pi egy digitális kimenetele csatlakozik egy 1kOhm-os ellenálláson keresztül a Power MosFET gate lábára. Nálunk a FET kapcsolóként funkciónál, tehát amint megkapja a 3.3V-os jelet, kinyit és ezzel zárja az áramkört, amivel beindítja a vízpumpát. A vízpumpát azért egy 12V-os (állítható) tápról hajtunk meg, mert a raspberry pi nem bírta volna megfelelően kiszolgálni. A vízpumpával párhuzamosan kötöttünk egy diódát, azért, hogy ha a FET kikapcsol, akkor a motorban lévő tekercs visszarúg és ezt szándékoztuk kiküszöbölni.

  
![output](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/output.jpg)
* input

A nedvességszenzort két fő részre tudjuk osztani: az érzékelő és a hozzá kapcsolódó összekötő panel, melyen az érzékelő érzékenységét tudjuk állítani egy csavarhúzó segítségével. Magát a nedvességszenzort a raspberry pi 3.3V pin-jéről tápláltunk meg. A nedvességszenzor a raspberry pi-vel digitális jeleken keresztül kommunikál, tehát vagy 3.3V-os vagy 0V-os értéket küld.

  
![input](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/input.jpg)

### December 13.
**Raspberry Pi beüzemelése**

Az első alkalmazni kívánt SD kártyát sajnos sikerült tönkretenni a Raspbian operációs rendszer telepítésekor, de a második kártyával már sikeresen jártunk, és már csak arra kellett megoldást találni, hogy valahogyan össze tudjuk kapcsolni a raspberry pi-nket a laptoppal.  
Végül az Ethernet kábeles összeköttetés mellett döntöttünk, és így a VNC Viewer alkalmazás segítségével sikerült megosztani a raspberry pi képét a laptopunkkal.  
Kicsit macerás megoldás volt, hiszen több segédprogramot is le kellett tölteni hozzá, hogy megtaláljuk a raspberry pi-nk ip címét, illetve létre kellett hozni az SD kártyán egy kiterjesztés nélküli ssh fájlt, de így nem volt szükség külön egér, monitor, és billentyű csatlakoztatására.  

### Január 6-10.
**Tesztelési és Kódírási fázis**

Miután a kivitelezés megtörtént, minden rendelkezésre állt ahhoz, hogy elkezdjük csatlakoztatni a raspberry pi-hez a kész komponenseket. Hosszas keresgélés után sikerült megtalálni, a számunkra szükséges pin-eket, amiket a lentebb látható képen különböző színű, vastag téglalapok jelölnek.

* _narancssárga kábel: a nedvességszenzorból érkezik, és egy az egybe rá van kötve a raspberry pi 3.3 V-os pin-jére_
* _sárga kábel: szintén a nedvességszenzorból érkezik, amelyet egy GROUND pin-re kötöttünk_
* _fekete kábel: vízpumpából érkezik, amelyet szintén egy GROUND pin-re kötöttünk_
* _zöld kábel: a nedvességszenzorból érkezik, ezt egy programozható GPIO(21) pin-re kötöttünk_
* _barna kábel: vízpumpából érkezik, ezt is szintén egy programozható GPIO(26) pin-re kötöttünk_

![kábelezés](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/Kepek/k%C3%A1belez%C3%A9s.png)

A kódírás szempontjából 4 dolognak kellett utána járnunk: 
* _GPIO beállításai, melyeknél egy-egy változót kellett létrehozni, majd ezeket a változókat megfelelő számú pin-re beállítani és input/output értékeket hozzájuk rendelni_
* _Vízpumpa és nedvességszenzor működtetése_
* _Fájlba írás menete/szintaxisa_
* _E-mail küldés paraméterei/menete/szintaxisa_

Mindezen megszerzett információ után, már nem volt más hátra, csak összeállítani a működő program kódot, melynek linkje [itt](https://github.com/hajdunorbi/Plant_Watering_System/blob/master/AutomataOntozoRendszer.py) található.

