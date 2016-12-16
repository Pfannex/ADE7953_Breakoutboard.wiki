# FileSystem
Zur permanenten Speicherung der WiFi-/ und ADE7953Register-Konfiguration sind im FileSystem des ESP8266 zwei json-Konfigurationsfiles abgelegt. Zusätzlich ist noch ein weiterer File für eigene Sicherungen vorhanden.

|File|Inhalt|
| :--- | :--- |
|config.json|Accesspoint, WiFi, MQTT, UpdateServer Konfiguration|     
|ADE7953.json|Hard-/ und Softwareregister-Konfiguration|     
|MyFile.json|Eigene Daten|   

Die json-Files können über die Arduino-IDE mit diesem Tool direkt hochgeladen weden.

[Arduino ESP8266 filesystem uploader](https://github.com/esp8266/arduino-esp8266fs-plugin) 

Zum Upload müssen die Files in im Sketck/data Verzeichnis abgelegt werden.  




 