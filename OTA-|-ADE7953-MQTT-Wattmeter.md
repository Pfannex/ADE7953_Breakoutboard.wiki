# OTA "over the air"

## WEB-Interface OTA
Die Firmware stellt einen HTTP-Server zur Verfügung über den ein fertig kompilierter *.bin File hochgeladen werden kann.
Besonders interessant weil keine zusätzliche Software (Arduino / Python) mehr benötigt wird.

## HTTP-Server OTA
Hier erfolgt das Flashen der neuen Firmware aus dem laufenden Code heraus. Im Web-Interface wird der Pfad zum *.bin File hinterlegt, der ESP kann sich somit selber Flashen!
Interessant ist diese Option für automatische Firmwareupdates. Tagsüber mal schnell was am Code geändert, diesen einmal zentral bereitgestellt und die Firmware Flasht sich nachts selber.
Auch ein Anstoß der Updates per MQTT-Topic ist einfach machbar.