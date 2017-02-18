# Softregister
Neben den Hardwareregistern des ADE7953 sind "Softwareregister" in der Firmware implementiert.
Die Softwareregister können genau wie die Hardwareregister mit den Topics /read and /write ausgelesen bzw. beschrieben werden. Folgende Softregister stehen ab Adresse 0x500 zur Verfügung:

|Name|Adresse|Funktion|
| :--- | :--- | :--- |
|k_V | 0x500 | k-Faktor für die Kalibrierung des Spannungseingangs V|
|k_IA | 0x501 | k-Faktor für die Kalibrierung des Stromeingangs IA|
|k_IB | 0x502 | k-Faktor für die Kalibrierung des Stromeingangs IB|
|WA | 0x503 | Skalierter Wert der **Wirk**arbeit A|
|WbA | 0x504 | Skalierter Wert der **Blind**arbeit A|
|WsA | 0x505 | Skalierter Wert der **Schein**arbeit A|
|WB | 0x506 | Skalierter Wert der **Wirk**arbeit B|
|WbB | 0x507 | Skalierter Wert der **Blind**arbeit B|
|WsB | 0x508 | Skalierter Wert der **Schein**arbeit B|
|updateTimeEnergy | 0x509 | Energiemessung interner Updatezyklus|
|SampleRate | 0x50B | INST SampleRate [Hz] (MAX=4000)|
|Periods | 0x50C | Anzahl der INST Perioden|

***
# MQTT
Die externe Konfiguration des ADE7953 erfolgt über einen MQTT-Broker. 
Alle Topics beginnen mit dem über das Webinterface einstellbaren MQTT-Devicenamen.
Voreingestellt ist ESP8266_ in Verbindung mit der ESP spezifischen Seriennummer.
Z.B. ESP8266_1032096

Folgende Topics werden vom ESP8266 **subscribed**:

ESP8266_1032096 
- /ESP8266
  - /Control
    - [/Reboot](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/ADE7953-MQTT-Wattmeter#reboot)
* /ADE7953
  * /Control
    * [/read](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#read)
    * [/write](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#write)
    * [/readBit](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#readbit)
    * [/writeBit](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#writebit)
    * [/init](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#init)
    * [/updateTime](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#updatetime)
    * [/saveConfig](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#saveconfig)
    * [/setDefault](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#setdefault)
    * [/resetEnergy](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#resetenergy)
  * [/getValues](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#getvalues)
    * /V_INST
    * /IA_INST
    * /IB_INST
    * /getWaves
  * /Relay
    * [/set]()

Folgende Topics werden vom ESP8266 **published**:

ESP8266_1032096 
* /ADE7953
  * /Last_RW
    * /HEX
    * /BIN
    * /DEC
    * /Bit
    * /value
  * [/values](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#messwerte-auslesen)
    * /V_RMS
    * /V_RMSrel
    * /IA_RMS
    * /IA_RMSrel
    * /IB_RMS
    * /IB_RMSrel
    * /PFA
    * /PFB
    * /ANGLE_A
    * /ANGLE_B
    * /PERIOD
    * /FREQUENZ
    * /P_A
    * /P_Arel
    * /Q_A
    * /Q_Arel
    * /S_A
    * /A_Arel
    * /P_B
    * /P_Brel
    * /Q_B
    * /Q_Brel
    * /S_B
    * /S_Brel
    * /W_A
    * /Wb_A
    * /Ws_A
    * /W_B
    * /Wb_B
    * /Ws_B
    * /V_INST
    * /IA_INST
    * /IB_INST
    * /Time
  * /Relay
    * [/state]()

***
### _Reboot_
### ESP8266_1032096/ESP8266/Control/_Reboot_
Der ESP8266 führt einen Softreset durch.

***

### _read_
### ESP8266_1032096/ADE7953/Control/_read_ ADE7953Register
Liest den Inhalt eines Registers des ADE7953.
Das Register kann sowohl Hexadezimal, als auch Binär, Dezimal oder mit Registernamen angesprochen werden.

Als Ergebnis des readings published der ESP8266 vier Topics:

|Topic|Inhalt|
| :--- | :--- |
|ESP8266_1032096/ADE7953/Last_RW|Register des letzten readings|     
|ESP8266_1032096/ADE7953/Last_RW/HEX|Hexadezimalwert des letzten readings|     
|ESP8266_1032096/ADE7953/Last_RW/BIN|Binärwertwert des letzten readings|     
|ESP8266_1032096/ADE7953/Last_RW/DEC|Dezimalwert des letzten readings|     

|Payload|Payload|
| :--- | :--- |
|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/read_publish.PNG)|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/read_return.PNG)|

 
Beispiele:   

|Payload|Type|Payload|
| :--- | ---: | :--- |
| 0x281| <dl>REG<br>HEX<br>BIN<br>DEC</dl> | <dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 
| 0b1010000001| <dl>REG<br>HEX<br>BIN<br>DEC</dl> | <dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 
| 641| <dl>REG<br>HEX<br>BIN<br>DEC</dl> | <dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 
| AIGAIN| <dl>REG<br>HEX<br>BIN<br>DEC</dl> |<dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 

***

### _write_
### ESP8266_1032096/ADE7953/Control/_write_ ADE7953Register,Wert
Schreibt einen Wert in ein Registers des ADE7953.
Das Register und der Registerwert können sowohl Hexadezimal, als auch Binär oder Dezimal angegeben werden.
Zusätzlich kann auch der Registername verwendet werden.

Als Ergebnis des writings published der ESP8266 vier Topics:

|Topic|Inhalt|
| :--- | :--- |
|ESP8266_1032096/ADE7953/Last_RW|Register des letzten writings|      
|ESP8266_1032096/ADE7953/Last_RW/HEX|Hexadezimalwert des letzten writings|      
|ESP8266_1032096/ADE7953/Last_RW/BIN|Binärwertwert des letzten writings|     
|ESP8266_1032096/ADE7953/Last_RW/DEC|Dezimalwert des letzten writings|     

|Payload|Payload|
| :--- | :--- |
|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/write_publish.PNG)|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/write_return.PNG)|
 
Beispiele:   

|Payload|Type|Payload|
| :--- | ---: | :--- |
| 0x281,0xABCD| <dl>REG<br>HEX<br>BIN<br>DEC</dl> | <dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 
| 0x281,0b1010101111001101| <dl>REG<br>HEX<br>BIN<br>DEC</dl>|<dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 
| 0x281,43981| <dl>REG<br>HEX<br>BIN<br>DEC</dl> | <dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 
| AIGAIN,0xABCD| <dl>REG<br>HEX<br>BIN<br>DEC</dl> |<dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> | 
|AIGAIN,43981| <dl>REG<br>HEX<br>BIN<br>DEC</dl> |<dl>0x281<br>0x400000<br>10000000000000000000000<br>4194304</dl> |

***

### _readBit_
### ESP8266_1032096/ADE7953/Control/_readBit_ ADE7953-Register,Bit
Liest ein Bit eines Registers des ADE7953.
Das Register kann sowohl Hexadezimal, als auch Binär, Dezimal oder mit Registernamen angesprochen werden.

Als Ergebnis des readings published der ESP8266 vier Topics:

|Topic|Inhalt|
| :--- | :--- |
|ESP8266_1032096/ADE7953/Last_RW|Register des letzten readings|     
|ESP8266_1032096/ADE7953/Last_RW/BIN|Binärwertwert des letzten readings|     
|ESP8266_1032096/ADE7953/Last_RW/Bit|Bitnummer des gelesenes Bits|     
|ESP8266_1032096/ADE7953/Last_RW/value|Wert des gelesenen Bits|     

|Payload|Payload|
| :--- | :--- |
|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/readBit_publish.PNG)|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/readBit_return.PNG)|

 
Beispiele:   

|Payload|Type|Payload|
| :--- | ---: | :--- |
| 0x281,2| <dl>REG<br>BIN<br>Bit<br>value</dl> | <dl>0x281<br>110111<br>2<br>1</dl> | 
| AIGAIN,3| <dl>REG<br>BIN<br>Bit<br>value</dl> |<dl>0x281<br>110111<br>3<br>0</dl> | 

***

### _writeBit_
### ESP8266_1032096/ADE7953/Control/_writeBit_ ADE7953-Register,Bit,value
Schreibt ein Bit eines Registers des ADE7953.
Das Register kann sowohl Hexadezimal, als auch Binär, Dezimal oder mit Registernamen angesprochen werden.

Als Ergebnis des writings published der ESP8266 vier Topics:

|Topic|Inhalt|
| :--- | :--- |
|ESP8266_1032096/ADE7953/Last_RW|Register des letzten writings|      
|ESP8266_1032096/ADE7953/Last_RW/HEX|Hexadezimalwert des letzten writings|      
|ESP8266_1032096/ADE7953/Last_RW/BIN|Binärwertwert des letzten writings|     
|ESP8266_1032096/ADE7953/Last_RW/DEC|Dezimalwert des letzten writings|     

|Payload|Payload|
| :--- | :--- |
|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/writeBit_publish.PNG)|![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/writeBit_return.PNG)|

 
Beispiele:   

|Payload|Type|Payload|
| :--- | ---: | :--- |
| 0x281,2,1| <dl>REG<br>HEX<br>BIN<br>DEC</dl> | <dl>0x281<br>0x37<br>110111<br>55</dl> |
| AIGAIN,3,0| <dl>REG<br>HEX<br>BIN<br>DEC</dl> | <dl>0x281<br>0x33<br>110011<br>51</dl> | 

***

### _init_
### ESP8266_1032096/ADE7953/Control/_init_
Führt einen Hardwarereset des ADE7953 durch und startet die Initialisierungsroutine.

***

### _updateTime_
### ESP8266_1032096/ADE7953/Control/_updateTime_ Time[ms]
Ändert den Pushintervall der Messwerte.
Dieser Wert wird automatisch im Flash gespeichert und bleibt nach einem Reboot erhalten.

***

### _saveConfig_
### ESP8266_1032096/ADE7953/Control/_saveConfig_
Speicher die geänderten Registerwerte im Flash.
Nach einem Reboot werden die gespeicherten Registerwerte automatisch wieder in den ADE7953 geschrieben.

***

### _setDefault_
### ESP8266_1032096/ADE7953/Control/_setDefault_
Alle Registerwerte werden wieder auf Standard gesetzt.
Die Dafaultkonfiguration wird auch automatisch im Flash gespeichert.

***

### _resetEnergy_
### ESP8266_1032096/ADE7953/Control/_resetEnergy_ energyRegister, value
Das entsprechende Energie-Register wird auf den Wert value gesetzt.  

| Topic | Payload | Inhalt |
| :--- | :--- | :--- | 
| ESP8266_1032096/ADE7953/Control/resetEnergy | WA,0 | Wirk-Arbeit Kanal A -> 0|     
| ESP8266_1032096/ADE7953/Control/resetEnergy | WbA,2000 | Blind-Arbeit Kanal A -> 2000|     
| ESP8266_1032096/ADE7953/Control/resetEnergy | WsA,0 | Schein-Arbeit Kanal A -> 0 |     
| ESP8266_1032096/ADE7953/Control/resetEnergy | WB,33 | Wirk-Arbeit Kanal B -> 33 |     
| ESP8266_1032096/ADE7953/Control/resetEnergy | WbB,0 | Blind-Arbeit Kanal B -> 0 |     
| ESP8266_1032096/ADE7953/Control/resetEnergy | WsB,0 | Schein-Arbeit Kanal B -> 0 |     

***

### _getValues_
### ESP8266_1032096/ADE7953/Control/_getValues_ 
Die Momentanmesswerte (instantaneous) werden nur auf Anforderung übertragen.
Vom ESP8266 werden dann die letzten Momentanwerte übertragen.
Die Anzahl der angeforderten Perioden kann über das SoftRegister _Periods_ eingestellt werden.
Die SampleRate kann über das SoftRegister _SampleRate_ eingestellt werden.

| Topic | Inhalt |
| :--- | :--- |
| ESP8266_1032096/ADE7953/getValues/V_INST | Anforderung V|     
| ESP8266_1032096/ADE7953/getValues/IA_INST | Anforderung IA|     
| ESP8266_1032096/ADE7953/getValues/IB_INST | Anforderung IB|     
| ESP8266_1032096/ADE7953/getValues/getWaves | alle drei Kanäle werden nacheinander übertragen|     

Die Übertragenen Messwerte liegen im Format int32 vor.
Die Wertepaare werden in folgendem Format übertragen:

| TimeStamp [ms],Value | 
|:---|
|0.01,0.11460|
|0.85,0.12829|
|1.69,0.13374|
|2.53,0.13490|
|3.37,0.12956|
|4.21,0.10296|
|5.05,0.07207|
|5.89,0.03806|
|6.73,0.00816|
|7.57,-0.02685|

***

# Messwerte auslesen
Die folgenden Messwerte werden zyklisch vom ESP8266 übertragen.
Der [Übertragungsintervall](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#updatetime) ist einstellbar.

Folgende Messwerte werden übertragen:

|Topic|Messwert|Datentyp|
| :--- | :--- | ---: |
|V_RMS | RMS Spannung | uint32 |
|V_RMSrel | RMS Spannung %-Messbereich | uint32 | 
|IA_RMS | RMS Strom A | uint32 |
|IA_RMSrel | RMS Strom A %-Messbereich | uint32 | 
|IB_RMS | RMS Strom B | uint32 |
|IB_RMSrel | RMS Strom B %-Messbereich | uint32 | 
| PFA | Wirkleistungsfaktor A cosPHI | int32 |
| PFB | Wirkleistungsfaktor B cosPHI | int32 |
| ANGLE_A | Phasenwinkel IA cosPHI [°] | int32 |
| ANGLE_B | Phasenwinkel IB cosPHI [°] | int32 |
| PERIOD | Periodendauer der Spannung | uint32 |
| FREQUENZ | Frequenz der Spannung | uint32 |
| P_A | Wirkleistung A | int32 |
| P_Arel | Wirkleistung A %-Messbereich | int32 |
| Q_A | Blindleistung A | int32 |
| Q_Arel | Blindleistung A %-Messbereich | int32 |
| S_A | Scheinleistung A | int32 |
| S_Arel | Scheinleistung A %-Messbereich | int32 |
| P_B | Wirkleistung B | int32 |
| P_Brel | Wirkleistung B %-Messbereich | int32 |
| Q_B | Blindleistung B | int32 |
| Q_Brel | Blindleistung B %-Messbereich | int32 |
| S_B | Scheinleistung B | int32 |
| S_Brel | Scheinleistung B %-Messbereich | int32 |




