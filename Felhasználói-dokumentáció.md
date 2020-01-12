A PI Security Camera egy python nyelven írt, Raspberry PI-re készített biztonsági kamera, amely képes a kamera képének valós idejű stream-elésére, valamint  mozgás érzékelésre, és arról való értesítés küldésére.
 
A kamera amennyiben mozgást észlel, a mozgást tartalmazó képkockát e-mail üzenetben megküldi a felhasználó részére. Két e-mail küldés között minimum 60 másodpercnek kell eltelnie. 

## Használat:

**A használathoz szükséges, hogy a futtató eszköz az alábbi kritériumoknak megfeleljen:**

* Raspberry Pi 3 Model B 64bit
* Csatlakoztatható kamera
* Python 3.0.0 vagy magasabb
* OpenCv 4.1.1 vagy magasabb
* Internet kapcsolat

**Az alábbi könyvtár struktúra kialakítása szükséges:**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/DC3VhJY/Untitled-Diagram.jpg" alt="Untitled-Diagram" border="0"></a>

**Ez követően szükséges a config.json fájl értékeinek beállítása az alábbiak szerint:** 

* "show_video": false,
Fenti változó értéke megadja hogy a szoftver elindításakor, a 
kamera képét látni szeretné-e a felhasználó azon az eszközön amelyről a program futtatását végezte. Az értéke az adott változónak vagy true vagy false lehet. 

* "fromaddr": "kissvikpicamera@gmail.com",
A mozgásérzékelésről szóló értesítés megküldéshez használt küldő e-mail cím.

* "toaddr": "viktorkiss920209@gmail.com",
A mozgásérzékelésről szóló értesítés megküldéshez használt címzett e-mail cím.

* "password": "Security_Pi_56",
A mozgásérzékelésről szóló értesítés megküldéshez használt küldő e-mail címhez tartozó jelszó, amely a bejelentkezéshez szükséges.

* "delta_thresh": 5,
A minimum érték amely fölött az átlag kép – háttér – és az aktuális kép közötti különbséget mozgásnak érzékeli a szoftver. Kisebb érték esetén több mozdulatot érzékel mozgásként a program.

* "min_area": 5000,
Minimum terület (pixelben) amely esetén mozgást érzékel a szoftver. (Kisebb érték esetén a kisebb objektumok mozgását is érzékeli)
 
* "ip": "127.0.0.1",
"port": "8000"
A szoftvert futtató eszköz IP címe és port száma.




**A config fájl beállítását követően lehetséges a script elindítása:**

Az elindítás parancs sorból lehetséges a következő minta parancsal: `python3 main.py –c config.json` A –c paraméter értékeként kell megadnunk a config fájl nevét, amely a személyes beállításokat tartalmazza.  


A program elindítását követően a konfigurációs fájlban megadott IP címen elérhetővé válik a kamera képe, és a mozgás érzékelés is megkezdődik. A mozgás érzékelés mindaddig fut a háttérben amíg a program futását nem állítjuk le. A mozgás érzékelésnek nem feltétele a webstreaming futása. 

A config fájl beállítását valamint a program futtatását akár a futtató eszköz perifériáit használva akár egyéb más távoli elérése (pl. SSH) elvégezhetjük. 
