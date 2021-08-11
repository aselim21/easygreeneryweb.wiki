Im folgenden Abschnitt wird Schritt für Schritt die korrekte Verkabelung dargestellt. Alle Verkabelungen kooperieren mit der aktuellen Software.

* ESP 32
* Der gewählte Microcontroller, mit dem zukünftig die Sensoren und Aktoren verbunden werden. Es ist zu beachten, dass sie den zuvor definierten Pins zugeordnet werden, damit der Source Code einwandfrei funktioniert. Eine Überarbeitung der Zuordnung der Pins ist nicht zu empfehlen, da zu jetzigem Zeitpunkt die benötigte Parameter bereits beachtet werden und ebenfalls der Bug der analogen Pins während der Verbindung mit dem WiFi berücksichtigt wird. Der zugehörige Link zu dem Bug:  https://github.com/espressif/arduino-esp32/issues/102

