# ESP8266 Web-Interface

***

Nach dem ersten Start spannt der ESP8266 einen Accesspoint auf. 
In die SSID des AP ist die spezifische Serial des ESP-Chips integriert.
Die Zugangsdaten können über die Serielle Schnittstelle des ESP8266 angezeigt werden. Diese ist auf 115.200 baud eingestellt.

![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/AP_start.PNG)![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/AP_config.PNG)


Das Web-Interface ist jetzt unter der **IP 192.168.4.1** erreichbar.

![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/WebIF_all.PNG) 

***

# Web-Interface Zugangsdaten

Noch nicht umgesetzt

***

# Accesspoint

Hier können die Zugangsdaten des Accesspoint geändert werden.

***

# WiFi

Hier können die Zugangsdaten zum eigenen WLAN eingestellt werden.
Bei erfolgreichem Reboot verbindet sich der ESP mit dem eigenen DHCP-Server.

***

# MQTT-Server

Zugangsdaten für den eigenen MQTT-Broker.
Der Devicename wird jedem Topic voran gestellt.
**ESP8266_1032096/...**

***

# OTA-Update-Server

Bei Bedarf kann hier ein beliebiger Webserver einen flashbaren *.bin File bereit stellen.
Damit ist es möglich ein Firmwareupdate über MQTT anzustoßen.

# Funktionen

## Configuration sichern
Sichert die Einstellungen des Web-Interfaces im Flash des ESP8266.

## Update Firmware
Hiermit kann ein kompilierter *.bin File von der lokalen Festplatte per OTA auf den ESP8266 geflasht werden. 

## Reset
Führt einen Softwarereset auf dem ESP8266 durch.

## Flash Firmware
Hiermit kann der kompilierte *.bin File vom angegebenen Update-Web-Server per OTA auf den ESP8266 geflasht werden. 
