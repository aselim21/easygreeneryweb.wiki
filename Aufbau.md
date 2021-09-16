

# Hardware
### 1. ESP 32
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/1_esp32.png" height="150"> 

Der gewählte Microcontroller, mit dem zukünftig die Sensoren und Aktoren verbunden werden. Es ist zu beachten, dass sie den zuvor definierten Pins zugeordnet werden, damit der Source Code einwandfrei funktioniert. Eine Überarbeitung der Zuordnung der Pins ist nicht zu empfehlen, da zu jetzigem Zeitpunkt die benötigte Parameter bereits beachtet werden und ebenfalls der Bug der analogen Pins während der Verbindung mit dem WiFi berücksichtigt wird. Der zugehörige Link zu dem Bug:  https://github.com/espressif/arduino-esp32/issues/102

### 2. Pumpe + Wasserschlauch
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/2_Pumpe.PNG" height="150"> 
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/3_Wasserschlauch.PNG" height="150"> 

Die Pumpe wird mit einem Wasserschlauch verbunden, um das Wasser aus dem Wasserbehälter an die Planze zu befördern. Da kein Schalter zur An- und Ausschaltung vorhanden ist, muss ein zusätzlicher Schalter integriert werden, um die Pumpe steuern zu können. Andernfalls ist die Pumpe dauerhaft in Betrieb.

### 3.  Wifi-Steckdose + ESP32 Servo
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/4_Wifi-Steckdose.PNG" height="150"> 
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/1.1_Servo.PNG" height="150"> 

Die Wifi-Steckdose wird mit dem Stromstecker der Pumpe verbunden. Da die Wifi-Steckdose nicht mehr von IFTTT unterstützt wird, wird ein  Servo-Aktor verwendet, der den Button zur An- und Ausschaltung der Steckdose betätigt. Auf diese Weise kann indirekt die Wasserpumpe gesteuert werden. Die WiFi-Steckdose funktioniert ganz ohne Gateway (Hub).  

### 4. Moisture sensor
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/5_Moisture%20sensor.PNG" height="150"> 

Pin 33. Der Moisture Sensor misst den Feuchtigkeitsgehalt der Pflanzenerde. Der Sensor funktioniert indem er Strom durch die Erde fließen lässt und daraufhin Werte erhält. Unterschiedlichen Pflanzenarten besitzen individuelle Höchst- und Mindestwerte der Erdfeuchtigkeit. Je höher der Wert, desto feuchter ist der Erde.

### 5. Water sensor + Wasserbehälter
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/7_Water%20sensor.PNG" height="150"> 
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/6_Wasserbeh%C3%A4lter.jpg" height="150"> 

Pin 34. Der Sensor dient zum Messen des Wasser-Levels innerhalb des Wasserbehälters. Er kann durch Messung der Leitfähigkeit anzeigen, ob der Sensor trocken, feucht oder vollständig in Wasser getaucht ist. Je höher der Wert, desto weniger Wasser befindet sich im Wasserbehälter. Ist der Wasserbehälter leer, erhält der Benutzer eine Benachrichtigung. Das Wasser muss eigenständig nachgefüllt werden.

### 6. EPS32 Light bulb
<img src="https://github.com/aselim21/easygreeneryweb/blob/main/fotos_fuer_bauanleitung/1.2_Light_bulb.PNG" height="150"> 

Pin 26. Die EPS32 Light bulb ist mit dem Wasserbehälter verbunden. Ist der Wasserbehälter leer, blinkt sie, um die Aufmerksamkeit des Benutzers zu wecken. 

# Software

### 1. Webseite - Frontend
* Nötig sind 3 Buttons, eine Tabelle, und ein Formular
### 2. Server 
* Node.js Server mit dem Framework Express einrichten.
* Der Server soll mit DB und MQTT Broker kommunizieren können.
* Benötigte Paketen:
express; 
mongodb; 
mqtt; 
### 3. MongoDB
* Konto erstellen und eine kostenlose Datenbank einrichten würde reichen.
### 4. ESP32 
* Platform IO mit VS Code
* Folgende Bibliotheken aus Platform IO installieren:
ESP32Servo by Kevin Harrington; 
PubSubClient; 
#### 5. MQTT Broker 
* Es ist natürlich möglich einen privaten einzurichten, aber erstmal verwenden wir die offene von hivemq.com.

# Links

1. ESP32: https://wiki.moxd.io/display/PS/moxd+lab+IoT+ESP32+Mikrocontroller+Kit

2. Servo: https://www.premium-modellbau.de/1-83g-ultra-micro-servo-0-07kg/cm-0-05sec-digital-fuer-1s-lipo-indoorgclid=Cj0KCQjw6s2IBhCnARIsAP8RfAhGIsmP28D7TmF8K5Kb5N4CWrdmjKXqrORvzp142iP5oW_KiB22kTEaAn0WEALw_wcB

3. Light bulb: https://www.reichelt.de/de/de/arduino-grove-flash-farb-led-5mm--grv-flash-color-p191146.htmlPROVID=2788&gclid=Cj0KCQjw6s2IBhCnARIsAP8RfAgKrjmKijnNQDgp9V6Nd1-7KdILbYFStvKW87ATN6-jcj9WAgBwuEsaAoD7EALw_wcB&&r=1

4. Pumpe: https://www.conrad.de/de/p/pontec-pondocompact-300-zimmerbrunnenpumpe-300-l-h-0-7-m-409141.html

5. Wasserschlauch:https://www.amazon.de/Rehau-Benzinschlauch-Wasserschlauch-Luftschlauch-METERWARE/dp/B075YZ8YK1/ref=asc_df_B075YZ8YK1/?tag=googshopde21&linkCode=df0&hvadid=308852415741&hvpos=&hvnetw=g&hvrand=17363004426426930423&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044013&hvtargid=pla-748768484353&psc=1&th=1&psc=1&tag=&ref=&adgrpid=70002799868&hvpone=&hvptwo=&hvadid=308852415741&hvpos=&hvnetw=g&hvrand=17363004426426930423&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044013&hvtargid=pla-748768484353

6. Wifi-Steckdose:
https://www.saturn.de/de/product/_hama-wifi-2578084.htmlutm_source=google&utm_medium=cpc&utm_campaign=SHP_CMP_Saturn+2+Smart&gclid=CjwKCAjwmK6IBhBqEiwAocMc8l2V8Mx_jCOjW3jVp4QjHLbCixNJv5AmWd7Rj3rdi-gAPOj7VuwEdBoC2AsQAvD_BwE&gclsrc=aw.ds

7. Moisture sensor: 
https://www.seeedstudio.com/Grove-Moisture-Sensor.html
8. Wasserbehälter
9. Water sensor: 
https://www.seeedstudio.com/Grove-Water-Sensor.html

