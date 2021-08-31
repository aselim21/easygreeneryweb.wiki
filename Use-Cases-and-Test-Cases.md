### TestCase für Anwendungsfall "Change plant name and type"

Precondition: Plant type ist entweder "Cactus" oder "Tomato"
	
	1. Geh auf https://easy-greenery.herokuapp.com/
	2. Navigiere zu "MyGarden"
	3. Gib folgende Daten ein 
		a. Nickname = Tokyo
		b. Plant type = Lily
	4. Prüfe, dass über das Bild die Name auf "Tokyo" aktualisiert wird. (Das Bild ändert sich nicht).
	5. Prüfe, dass falls vorher als Typ nicht "Lily" gespeichert war, die Historie-Tabelle jetzt andere Einträge enthält.

### TestCase für Anwendungsfall "Water me"

	1. Geh auf https://easy-greenery.herokuapp.com/ 
	2. Navigiere zu "MyGarden" 
	3. Klicke auf "Water me" Button.
	4. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	5. Prüfe, dass für den neuen Eintrag die Spalten "Date and Time" und "Info" nicht leer sind.



### TestCase für Anwendungsfall "Read sensors"
	
	1. Geh auf https://easy-greenery.herokuapp.com/ 
	2. Navigiere zu "MyGarden" 
	3. Klicke auf "Read sensors" Button.
	4. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	5. Prüfe, dass für den neuen Eintrag die Spalten "Date and Time", "Info" , "Moisture" und "Water level" nicht leer sind.

### TestCase für Anwendungsfall "Water tank is empty"

Preconditions: Moisture-Wert ist größer 2750.
	
	1. Geh auf https://easy-greenery.herokuapp.com/ 
	2. Navigiere zu "MyGarden" 
	3. Klicke auf "Read sensors" Button.
	4. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	5. Prüfe, dass der Moisture größer 2750 ist.
	6. Klicke auf "Water me" Button.
	7. Prüfe, dass die Pumpe nicht gestartet wird.
	8. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	9. Prüfe, dass für den ersten Eintrag der Wert in der Spalte "Info" gleich "WATER TANK IS EMPTY" ist.


### TestCase für Anwendungsfall "Watering successful"

Preconditions: Moisture-Wert ist kleiner oder gleich 2750.
	
	1. Geh auf https://easy-greenery.herokuapp.com/ 
	2. Navigiere zu "MyGarden" 
	3. Klicke auf "Read sensors" Button.
	4. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	5. Prüfe, dass der Moisture kleiner oder gleich 2750 ist.
	6. Klicke auf "Water me" Button.
	7. Prüfe, dass die Pumpe gestartet wird, die Pflanze gegossen und dann die Pumpe ausgeschaltet wird.
	8. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	9. Prüfe, dass für den ersten Eintrag der Wert in der Spalte "Info" gleich "Watering successful" ist.

### TestCase für Anwendungsfall "Normal-Moisture für Tomato-Type"

Preconditions: Plant type ist Tomato; Moisture-Wert ist zwischen 300 und 1000.
	
	1. Geh auf https://easy-greenery.herokuapp.com/ 
	2. Navigiere zu "MyGarden" 
	3. Klicke auf "Read sensors" Button.
	4. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	5. Prüfe, dass der Moisture-Wert zwischen 300 und 1000 ist.
	6. Prüfe, dass für den ersten Eintrag der Wert in der Spalte "Info" gleich "Normal" ist.

### TestCase für Anwendungsfall "Too-Dry-Moisture für Tomato-Type"

Preconditions: Plant type ist Tomato; Moisture-Wert ist kleiner oder gleich 300.
	
	1. Geh auf https://easy-greenery.herokuapp.com/ 
	2. Navigiere zu "MyGarden" 
	3. Klicke auf "Read sensors" Button.
	4. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	5. Prüfe, dass der Moisture-Wert kleiner oder gleich 300 ist.
	6. Prüfe, dass für den ersten Eintrag der Wert in der Spalte "Info" gleich "TOO DRY!" ist.

### TestCase für Anwendungsfall "Too-Wet-Moisture für Tomato-Type"

Preconditions: Plant type ist Tomato; Moisture-Wert ist größer oder gleich 1000.
	
	1. Geh auf https://easy-greenery.herokuapp.com/ 
	2. Navigiere zu "MyGarden" 
	3. Klicke auf "Read sensors" Button.
	4. Prüfe, dass in 4 Sekunden neuen Eintrag in die erste Zeile der Tabelle eingefügt wird.
	5. Prüfe, dass der Moisture-Wert größer oder gleich 1000 ist.
	6. Prüfe, dass für den ersten Eintrag der Wert in der Spalte "Info" gleich "TOO WET!" ist.
