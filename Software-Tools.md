Für die Inbetriebnahme und Programmierung von Board und Sensor werden folgende IDE und Bibliotheken benötigt:

IDE:
* [Ardunio IDE](https://www.arduino.cc/en/Main/Software)


Bibliotheken:
* [Adafruit_LIS3DH](https://github.com/adafruit/Adafruit_LIS3DH)
* [RTZero](https://github.com/arduino-libraries/RTCZero)
* [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor)

Das Einrichten der Bibliotheken in die Arduino-IDE wird ebenfalls in der [Inbetriebnahme von Sensor und Entwicklungsboard](https://github.com/Fraunhofer-LBF/Makeathon/wiki/Inbetriebnahme-des-Sensors-%E2%80%9ELIS3DH%E2%80%9C-mit-dem-Entwicklungsboard-%E2%80%9EFeather-M0-Adalogger%E2%80%9C) detailliert beschrieben.

Eine weitere Interessante Bibliothek ist die [Arduino FAT16/FAT32](https://github.com/greiman/SdFat)-Bibliothek. Welche für das lesen und schreiben von Daten auf die SD-Karte ausgelegt ist. Unter den Examples findet sich auch eine Projekt mit dem Namen "LowLatencyLoggerADXL345". Mit wenigen Anpassungen lässt sich anstelle des dort verwendetet ADXL345 auch der LIS3DH verwenden. Ein Beispiel mit den notwendigen Änderungen findet ihr [hier](https://github.com/Fraunhofer-LBF/Makeathon/tree/master/Beispiele/LowLatencyLoggerLIS3D).
