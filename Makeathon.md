# Inbetriebnahme des Sensors „LIS3DH“ mit dem Entwicklungsboard „Feather M0 Adalogger“
Zur Inbetriebnahme des Sensors „LIS3DH“ mit dem Entwicklungsboard „Feather M0 Adalogger“ ist die Arduino IDE empfehlenswert. Hier gibt es bereits vom Board- bzw. Sensor-Hersteller Adafruid verschiedene Bibliotheken und vorprogrammierte Beispiele.

## Installation und Einrichtung der Arduino IDE
Für das Board wird die Arduino IDE 1.6.4 oder höhe benötigt welche auf der [Arduino-Homepage](https://www.arduino.cc/en/Main/Software) kostenlos zum Download angeboten wird. Nach der Installation sind verschiedene Einstellungen vorzunehmen, um das Entwicklungsboard „Feather M0 Adalogger“ in die IDE zu implementieren. Über die Menüleiste **Datei/Voreinstellungen** können die Voreinstellungsoptionen geöffnet werden.  


![Board_inIDE_einfuegen](https://cloud.githubusercontent.com/assets/28532329/26152940/8e11a70e-3b09-11e7-8687-f34b479a2aa1.jpg)

Die Verwendeten Einstellungen sind in der nachfolgenden Abbildung ersichtlich. Das Hinzufügen der Boards wird durch das einfügen URL „https://adafruit.github.io/arduino-board-index/package_adafruit_index.json“ im Punkt „Zusätzliche Boardverwalter-URLs“ erreicht. Eine entsprechende Beschreibung findet sich auch unter diesem [Link](https://learn.adafruit.com/adafruit-feather-m0-adalogger/setup).

![voreinstellungen_arduino_ide](https://cloud.githubusercontent.com/assets/28532329/26153290/f89b4ffc-3b0a-11e7-9dbc-c707cccf11a0.jpg)

Unter **Werkzeuge/Board->Boardverwaltung** lässt sich nun das gewünschte Adafruid-Board installieren.


![arduino_ide_board_install](https://cloud.githubusercontent.com/assets/28532329/26152943/94edbdce-3b09-11e7-8bda-ad041173d36b.jpg)


Dort sind die „Arduino SAMD Boards“ und die „Adafruit SAMD Boards“ zu installiert. Eine alternative Anleitung zum Installieren der Boards in der Arduino IDE findet sich auf der [Adafruit-Homepage](https://learn.adafruit.com/adafruit-feather-m0-adalogger/using-with-arduino-ide).

## Treiber Installation
Im Anschluss sind die [Board-Treiber](https://github.com/adafruit/Adafruit_Windows_Drivers/releases/download/1.2/adafruit_drivers.exe) am PC zu installieren. Dabei wird dem Board ein entsprechender COM-Port zugewiesen, welche in der IDE unter **Werkzeuge/Port->COM#** zur Kommunikation mit dem Board auszuwählen ist. Die Schnittstelle ist dabei nur verfügbei bei angeschlossenem Entwicklungsboard.


## Leichter Einstig mit Programmierbeispiele
Es gibt bereits verschiedene Programmierbeispiele die den Umgang von Board und Sensor vereinfachen. Diese sind unter folgenden Links zu finden:
* https://github.com/cavemoa/Feather-M0-Adalogger
* https://github.com/adafruit/Adafruit_LIS3DH

Für dessen Nutzung sind die Bibliotheken [Adafruit_LIS3DH](https://github.com/adafruit/Adafruit_LIS3DH), [RTZero](https://github.com/arduino-libraries/RTCZero) und [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor) in die Arduino IDE einzubinden.


### Einbinden von Bibliotheken in die Arduino IDE
Über die Menüleiste unter **Sketch/Bibliothek einbinden->.ZIP-Bibliothek hinzufügen…** kann die Heruntergeladenen Bibliothek in Form einer Zip-Datei direkt eingebunden werden.


![arduino_ide_lib_einbinden](https://cloud.githubusercontent.com/assets/28532329/26152942/94d260c4-3b09-11e7-901b-0e21542c1608.jpg)

Es gilt beachten, dass Änderungen in den Bibliotheken vorgenommen wurden und daraus eine Anpassung zur Implementierung der USB-Schnittstelle in den Programmierbeispiele notwendig ist. Falls die Änderung noch nicht in den Beispielen vorgenommen wurde, ist „#define Serial SerialUSB“ durch „#define Serial Serial“ zu ersetzen.



### Einrichten einer I²C-Verbindung zum LIS3DH-Sensor
Das „Feather M0 Adalogger“ nutzt die Pins SCL (21) und SDA (20) für die Schnittstelle. Diese sind mit den gleichnamigen Pins des LIS3DH-Sensors elektrisch zu kontaktieren:
* Feather M0: SCL (21) -> LIS3DH: SCL
* Feather M0: SDA (20) -> LIS3DH: SDA

Mit einem der Programmierbeispiele wie z.B. …/Adafruit_LIS3DH-master/examples/acceldemo.ino, kann so durch einfache Anpassung der Pinbelegung des Programm-Codes der Sensors ausgelesen werden. Des Weiteren ist darauf zu achten, dass „#define Serial SerialUSB“ durch „#define Serial Serial“ ersetz und „Adafruit_LIS3DH lis“ nach der verwendeten Schnittstelle ausgewählt wurde.


### Einrichten einer SPI-Verbindung zum LIS3DH-Sensor
Um eine SPI-Verbindung aufzubauen sind folgende Pins elektrisch leitend miteinander zu verbinden:
* Feather M0: MISO (22) -> LIS3DH: SCL
* Feather M0: MOSI (23) -> LIS3DH: SDA
* Feather M0: SCK (24) -> LIS3DH: SDO
* Feather M0: 5 (5) -> LIS3DH: CS

Als Chip Select (CS) kann dabei ein beliebiger I/O-Pin des Entwicklungsboard verwendet werden. Bei Verwendung von Programmierbeispielen sind entsprechend die Pin-Belegungen anzupassen. Des Weiteren ist darauf zu achten, dass „#define Serial SerialUSB“ durch „#define Serial Serial“ ersetz und „Adafruit_LIS3DH lis“ nach der verwendeten Schnittstelle ausgewählt wurde. Ein bereits angepasstes Code-Beispiel findet sich ebenfalls hier.


