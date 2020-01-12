## Feladat: 
Egy biztonsági kamera létrehozása amely alkalmas arra, hogy a kamera élő képét böngészőn keresztül elérhetővé tegye, valamint amennyiben a kamera mozgást érzékel akkor, a mozgást tartalmazó képkockát továbbítja az előre meghatározott e-mail címre. 

## Hardver:
* Raspberry Pi 3 Model B+ 
* Night Vision Camera Module for Raspberry Pi
* Sandsik Ultra 32 GB memóriakártya

## Szoftver:
* Raspbian Buster operációs rendszer (release: 2019-09-26)
* OpenCV 4.1.1
* Python 3.7

## A projekt felépítése:
<a href="https://imgbb.com/"><img src="https://i.ibb.co/tXDvpVg/Untitled-Diagram-1.jpg" alt="Untitled-Diagram-1" border="0"></a>

## A projekt működése:
### config.json:
Ezen fájl tartalmazza a felhasználó által módosítható beállításokat amelyekkel személyre tudja szabni a szoftver működését. Ezek kötelezően kitöltendő adatok. 

`"show_video": false,`
Fenti változó értéke megadja hogy a szoftver elindításakor, a 
kamera képét látni szeretné-e a felhasználó azon az eszközön amelyről a program futtatását végezte.

`"fromaddr": "xy@gmail.com",`
A mozgásérzékelésről szóló értesítés megküldéshez használt küldő e-mail cím.

`"toaddr": "xy@gmail.com",`
A mozgásérzékelésről szóló értesítés megküldéshez használt címzett e-mail cím.

`"password": "xy",`
A mozgásérzékelésről szóló értesítés megküldéshez használt küldő e-mail címhez tartozó jelszó, amely a bejelentkezéshez szükséges.

`"delta_thresh": 5,`
A minimum érték amely fölött az átlag kép – háttér – és az aktuális kép közötti különbséget mozgásnak érzékeli a szoftver. Kisebb érték esetén több mozdulatot érzékel mozgásként a program.

`"min_area": 5000,`
Minimum terület (pixelben) amely esetén mozgást érzékel a szoftver. (Kisebb érték esetén a kisebb objektumok mozgását is érzékeli)

`"ip": "192.168.1.206",
    "port": "8000"`
A szoftvert futtató eszköz IP címe és port száma.

### mail.py:
A fájl az mozgás érzékelés esetén a mozgásról szóló értesítést kiegészítve az aktuális képkockával küldi meg a felhasználó részére e-mail üzenet formájában. A fájl a gmail levelező rendszerét használja, így gmail-hez tartozó e-mail címekkel kompabilitis.  

```python

import smtplib 
from email.mime.multipart import MIMEMultipart 
from email.mime.text import MIMEText 
from email.mime.base import MIMEBase 
from email import encoders 

#Az e-mail megküldéséhez az smtplib modul, az e-mail létrehozásához pedig az e-mail modul került felhasználásra.

def sending_email(path, honnan, hova, jelszo):

	msg = MIMEMultipart()
	#Példányosításra kerül a MIMEMultipart osztály.

	msg['From'] = honnan
	msg['To'] = hova
	msg['Subject'] = "Biztonsági kamera frissítés!"
	#Az osztály feladó, küldő és tárgy részei megadásra kerülnek.

	body = "Üdv! Mozgást érzékeltem, mellékelem a készült fényképet!"
	#String-ként megadásra került az üzenet törzse.
	
	msg.attach(MIMEText(body, 'plain'))
	#Levél törzsének hozzáadása.

	filename = path
	attachment = open( path,"rb")
	#A mellékelt file megnítása. Első paraméter a fájl elérési útját adja meg, és mivel
	#kép fájl kerül elküldésre így ezt "rb" módban hajtjuk végre.

	p = MIMEBase('application', 'octet-stream') 
	#Példányosításra került a MIMEBase osztály.

	p.set_payload((attachment).read())
	encoders.encode_base64(p)
	# A melléklet hozzáadása, és az üzenet kódolása.
	
	p.add_header('Content-Disposition', "attachment; filename= %s" % filename)
	#Fejléc hozzácsatolása.

	msg.attach(p)
	#A két osztály egyesítése.

	s = smtplib.SMTP('smtp.gmail.com', 587)
	#A sikeres küldéshez létrehozásra kerül egy session, amivel felépítjük az SMTP kapcsolatot.
	#Paraméterként megadásra kerül a szerver címe és a használt port.

	s.starttls()
	#Biztonsági okokból az SMTP kapcsolat átálításra kerül TLS módba.
	#A TLS (Transport Layer Security) az összes SMTP-parancsot titkosítja

	s.login(honnan, jelszo)
	#Bejelentkezés a küldő fiókba.

	text = msg.as_string()

	s.sendmail(honnan, hova, text)
	#Az üzenet elküldése.

	s.quit()
	#Session bezárása.

```

### index.html:
A webstream szolgáltatás eléréshez szükséges weboldal forrás kódját tartalmazza. A Flask applikáció video_feed függvénye által átadott képeket jeleníti meg a böngésző. 

```html

<html>

<head>
    <title>Pi Security Camera</title>
</head>

<body>
    <h1>Pi Security Camera</h1>
    <img src="{{ url_for('video_feed') }}">
</body>

</html>

```
### main.py:

A program futtatását végző fájlban három fő függvény található amelyek a mozgásérzékelésért, web stream futtatásáért, valamint a flask applikáció elindításáért felelősek. A működési mechanizmus a kommentekben részletezésre kerül. 

```python

import argparse, datetime, imutils, json, time, cv2, threading
from imutils.video import VideoStream
from flask import Response, Flask, render_template
from mail import sending_email
#Szükséges modulok importálása.

def motion_detection(video_stream, from_address, to_address, password):
    # A függvény paraméterül kapja magát a video stream-ot valamint az
    # email elküldéséhez szükséges infromációkat.

    last_email_sending = 0
    # A script indításakor a segédváltozó amely az utolsó e-mail elküldésének
    # idejét jelzi nullára kerül beállításra.

    email_sending_interval = 60
    #Két e-mail küldés közötti idő alapértelmezetten 60 másodperce kerül beállításra.

    background = None
    # Háttér nullázása.
    while True:
        frame = video_stream.read()
        # A video stream-ból beolvasásra kerül az aktuális képkocka.

        timestamp = datetime.datetime.now()

        frame = imutils.resize(frame, width=500)
        #Újra méretezésre kerül a képkocka.

        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        #Színesből szürkeárnyalatos kép előállítása.

        gray = cv2.GaussianBlur(gray, (21, 21), 0)
        #Gaussian Blur szűrő alkalmazása.

        ts = timestamp.strftime("%A %d %B %Y %I:%M:%S%p")

        if background is None:
            print("[INFO] Háttér számolása..")
            background = gray.copy().astype("float")
            continue
            # A háttér előállítása, konvertálása a képkockából, amennyiben ez korábban nem került elvégzésre.

        cv2.accumulateWeighted(gray, background, 0.5)
        #Egyébként pedig kiszámolásra kerül a bemeneti képkocka
        #és a már meglévő háttér közötti súlyozott átlagot.

        frameDelta = cv2.absdiff(gray, cv2.convertScaleAbs(background))
        # Az abszolút különbség kiszámolásra került a bemeneti képkocka és a
        # háttér között


        thresh = cv2.threshold(frameDelta, conf["delta_thresh"], 255, cv2.THRESH_BINARY)[1]
        # Az összes pixel amelynek különbsége nagyobb a paraméternél kapott értéknél, az 255 (fehér) re kerül állításra
        # máskülönben 0-ra (fekete) kerülnek beállításra.

        thresh = cv2.erode(thresh, None, iterations=2)
        thresh = cv2.dilate(thresh, None, iterations=2)
        # A zajok eltüntésére kerül felhasználásra a fenti két függvény.


        cnts = cv2.findContours(thresh.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
        cnts = imutils.grab_contours(cnts)
        # Kontúrok detektálása a thresh objektumból.

        for c in cnts:
        # A kontúrok végig iterálása.

            if cv2.contourArea(c) < conf["min_area"]:
                continue
            # Ha a kontúr túl kicsi, figyelmen kívül hagyja.

            (x, y, w, h) = cv2.boundingRect(c)
            cv2.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)
            # A háttér előállítása, konvertálása a képkockából, amennyiben ez korábban nem került elvégzésre.

            if ((time.time() - last_email_sending) > email_sending_interval):
            # Amennyiben a korábbi e-mail küldése óta már eltelt a beálított idő megtörténik az e-mail elküldése.

                last_email_sending = time.time()
                #Akitualizálásra kerül a segéd változó.

                timestamp = datetime.datetime.now()
                ts = timestamp.strftime("%d_%B_%Y %I_%M_%S%p")
                #időbélyegkerül elkésíztésre az egyedi fájl névhez.

                path = ts + ".jpg"
                # A kimentendő képkocka elérési útjának megadása.
                if (cv2.imwrite(path, frame)):
                    print("[INFO] A kep mentese sikeres, e-mail küldése folyamatban..")

                    sending_email(path, from_address, to_address, password)
                    #amennyiben sikeres a képkocka kimentése az e-mail üzenet elküldésre kerül.
                else:
                    print("A kep mentese sikertelen")

        cv2.putText(frame, ts, (10, frame.shape[0] - 10), cv2.FONT_HERSHEY_SIMPLEX,
                    0.35, (0, 0, 255), 1)
        #A képkockára rárajzolásra kerül az aktuális időbélyeg

        if conf["show_video"]:
            cv2.imshow("PI Security Camera", frame)
            key = cv2.waitKey(1) & 0xFF

            if key == ord("q"):
                break
        # Amennyiben szükséges az aktuális képkocka megjelenítésre kerül.


def stream(video_stream):
    while True:
        frame = video_stream.read()
        (flag, encodedImage) = cv2.imencode(".jpg", frame)
        yield (b'--frame\r\n' b'Content-Type: image/jpeg\r\n\r\n' + bytearray(encodedImage) + b'\r\n')
        # A böngészők számára megfelelő formátumúra kerül kódolásra a képkocka, és azt visszaadajuk a függvényből.


def app_run(ip,port):
    app.run(host=ip, port=port, debug=True, threaded=True, use_reloader=False)
    #A Flask applikáció elindítására szolgáló függvény, melynke paraméterei határozzak meg az elérési IP címet és port számot.


app = Flask(__name__)
#A Flask objektum inicializálása.

@app.route("/")
def index():
    return render_template("index.html")
# A rendre_template meghívásra került a készített HTML fájlra.
# AZ app.route jelzi hogy az alattá található fügvény egy URL végpont amely a megadott heylen érhető el.

@app.route("/video_feed")
def video_feed():
    return Response(stream(video_stream), mimetype="multipart/x-mixed-replace; boundary=frame")
#Fenti függvény a videó stream outputja, mely byte töbé került kódolásra, mely formátumot a böngésző használni tudja a megjelenítéshez.


if __name__ == '__main__':

    ap = argparse.ArgumentParser()
    ap.add_argument("-c", "--conf", required=True, help="A konfigurációs fájl elérési útvonala.")
    args = vars(ap.parse_args())
    #A parancssoros argumentumok feldolgozása.

    conf = json.load(open(args["conf"]))
    #A szükséges beállításokat tartalmazó json fájl beolvasása.

    from_address = conf["fromaddr"]
    to_address = conf["toaddr"]
    password = conf["password"]
    ip = conf["ip"]
    port = conf["port"]
    #A felhasználó által megadott paraméterek felhasználása.

    # video_stream = VideoStream(usePiCamera=1).start()
    video_stream = VideoStream(src=0).start()
    #A kamera elindítása elindítása.

    thread1 = threading.Thread(target=app_run, args=(ip,port,))
    thread1.start()
    thread2 = threading.Thread(target=motion_detection, args=(video_stream, from_address, to_address, password))
    thread2.start()
    #A párhuzamos futás elérése érdekében threadok felhasználásával kerül elindításra a mozgásrézékelést végrehajtó
    #illetve a video streamot végrehajtó függvények.

```