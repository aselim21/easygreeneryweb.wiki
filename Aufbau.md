Im folgenden Abschnitt wird Schritt für Schritt die korrekte Verkabelung dargestellt. Alle Verkabelungen kooperieren mit der aktuellen Software.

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

## Software:

1. Webseite - Frontend
* Nötig sind 3 Buttons, eine Tabelle, und ein Formular
2. Server 
* Node.js Server mit dem Framework Express einrichten.
* Der Server soll mit DB und MQTT Broker kommunizieren können.
* Benötigte Paketen:
express; 
mongodb; 
mqtt; 
3. MongoDB
* Konto erstellen und eine kostenlose Datenbank einrichten würde reichen.
4. ESP32 
* Platform IO mit VS Code
* Folgende Bibliotheken aus Platform IO installieren:
ESP32Servo by Kevin Harrington; 
PubSubClient; 
5. MQTT Broker 
* Es ist natürlich möglich einen privaten einzurichten, aber erstmal verwenden wir die offene von hivemq.com.
