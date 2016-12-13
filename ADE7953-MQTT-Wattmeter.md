# ADE7953 MQTT Wattmeter

Der ADE7953 wird über einen ESP8266-WLAN-Controller per I²C angesteuert.
Aktuell gibt es nur ein Breakoutboard mit Grundbeschaltung. 
Die Ankopplung der Leistungsmessgrößen erfolgt zu einem späteren Zeitpunkt.

Die externe Konfiguration des ADE7953 erfolgt über einen MQTT-Broker.
Folgende Topics werden vom ESP8266 **subscribed**:

* ESP8266
  * Control
    * Reboot
* ADE7953
  * Control
    * read
    * write
    * readBit
    * writeBit
    * init
    * updateTime
    * saveConfig
    * setDefault
  * getValues
    * V_INST

Folgende Topics werden vom ESP8266 **published**:

* ADE7953
  * Last_RW
    * HEX
    * BIN
    * DEC
    * Bit
    * value
  * values
    * V_RMS
    * IA_RMS
    * IB_RMS
    * V_INST

***
## ESP8266/Control/_Reboot_
Der ESP8266 führt einen Softreset durch.

## ADE7953/Control/_read_
Liest den Inhalt eines Registers des ADE7953.

Beispiele:







