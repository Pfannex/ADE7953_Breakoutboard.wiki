# Kalibrierung
Für die Kalibrierung des ADE7953 wir zum Einen eine stabile Wechselspannungsquelle zum Anderen ein Spannungsmessgerät mit einer möglichst guten Fehlerklasse benötigt.

Die zum Kalibrieren benötigte Messspannung muss im Bereich von 0-200mV möglichst fein regelbar sein.
Hierzu kann die Wechselspannungsquelle mit einem Spannungsteiler und einem Poti herunter gesetzt werden.

Zur Vereinfachung der Berechnungen kann dieses [Excel-Sheet](https://github.com/Pfannex/ADE7953_Breakoutboard/raw/master/_Datasheet/calibration.xls) genutzt werden:

1. [**Kalibrierung der Messeingänge (RMS-Werte)**](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter/#kalibrierung-der-rms-werte)
  - [Einstellen der Eingangsempfindlichkeit der Messeingänge [V, IA, IB]](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter/#einstellen-der-eingangsempfindlichkeit-der-messeing%C3%A4nge-v-ia-ib)
  - [Vergleich der SOLL-/ und IST-Werte [V, IA, IB]](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter/#vergleich-der-soll--und-ist-werte-v-ia-ib)
  - [Einstellung der GAIN-Werte](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#einstellung-der-gain-werte)
  - [Einstellung der Übersetzungsfaktoren für die Anzeigewerte (k-Faktor)](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#einstellung-der-%C3%9Cbersetzungsfaktoren-f%C3%BCr-die-anzeigewerte-k-faktor)
2. [**Korrektur der Winkelfehler [IA, IB]**](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#korrektur-der-winkelfehler-ia-ib)
  - [Vergleich der SOLL-/ und IST-Werte [ANGEL_A/B]](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#vergleich-der-soll--und-ist-werte-angel_ab)
  - [Einstellung der Korrektur-Werte](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#einstellung-der-korrektur-werte)
3. [**Kalibrierung der Leistungsmesswerte**](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#kalibrierung-der-leistungsmesswerte)
  - [Abhängikeit der Leistungsmesswerte von der Eingangsempfindlichkeit](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#abh%C3%A4ngikeit-der-leistungsmesswerte-von-der-eingangsempfindlichkeit)
  - [Vergleich der SOLL-/ und IST-Werte [P, Q, S]](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#vergleich-der-soll--und-ist-werte-p-q-s)
  - [Einstellung der GAIN-Werte](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#einstellung-der-gain-werte-1)
  - [Abhängigkeit der Leistungsmesswerte von den k-Faktoren [k_V, k_IA, k_IB]](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#abh%C3%A4ngigkeit-der-leistungsmesswerte-von-den-k-faktoren-k_v-k_ia-k_ib)
4. [**Kalibrierung der Energiemesswerte**](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#kalibrierung-der-eneriemesswerte)
  - [Vergleich der SOLL-/ und IST-Werte [W, Wb, Ws]](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#vergleich-der-soll--und-ist-werte-w-wb-ws)
  - [Einstellung der GAIN-Werte](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/Kalibrierung-%7C-ADE7953-MQTT-Wattmeter#einstellung-der-gain-werte-2)

**Am Ende der Kalibrierung bitte daran denken, die Registerwerte über das Topic [ADE7953/Control/saveConfig](https://github.com/Pfannex/ADE7953_Breakoutboard/wiki/MQTT-%7C-ADE7953-MQTT-Wattmeter#saveconfig) zu speichern, damit sie nach dem nächsten Reset wieder zur Verfügung stehen.**

***   
# **_Kalibrierung der RMS-Werte_**
Die Kalibrierung der der RMS-Messwerte hat keinen Einfluss auf die Kalibrierung der Leistungsmesswerte.  
   
***  
   
## Einstellen der Eingangsempfindlichkeit der Messeingänge [V, IA, IB]
Die Eingangsempfindlichkeit der 3 Messeingänge [V, IA, IB] wird über die PGA_x Register eingestellt.   
 
![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/PGA.PNG)   

Die angegebene Eingansempfindlichkeiten sind "Full-Scale Differential" Werte. So hat z.B. der Gain-Mode 2 einen Spitzenwert von +/-250mV. Eine sinusförmige Wechselspannung mit einem RMS-Wert von 250mV / sqrt(2) = 176,78mV entspricht somit Full-Skale, also 100% der möglichen Eingangsempfindlichkeit. Gemäß Datenblatt werden diese 100% in DEZ 9.032.007 Schritten aufgelöst, was einer Auflösung von über 23 Bit entspricht!   
     
| Gain | Full-Scale | RMS Input | RMS-Register | Skale-Level|
| :--- | :--- | :--- | :--- | :--- |
| 1 | +/-500mV | 353,55mV | 9.032.007 | 100% |
| 2 | +/-250mV | 176,78mV | 9.032.007 | 100% |
| 4 | +/-125mV | 88,39mV | 9.032.007 | 100% |
| 8 | +/-62,5mV | 44,19,55mV | 9.032.007 | 100% |
| 16 | +/-31,25mV | 22,10mV | 9.032.007 | 100% |
| 22 | +/-22,7mV | 16,05mV | 9.032.007 | 100% |

Der IA-Input kann zwar mit einem Gain von 1 genutzt werden, darf aber maximal mit einem Peak von 250mV beaufschlagt werden. Dafür kann der IA-Input als einziger mit einer Eingangsempfindlichkeit von peak 22,7mV genutzt werden.  

**Momentan würde ich wahrscheinlich ein Gain von 2 (+/-250mV) für sinnvoll erachten.**

***

## Vergleich der SOLL-/ und IST-Werte [V, IA, IB]
Für die Aufnahme der Vergleichsmesswerte müssen die Eingangsspannung und der Istwert des Topics .../values/V_RMS [IA_RMS, IB_RMS] möglichst ohne Zeitversatz abgelesen werden. Hierfür kann z.B. das Messgerät beobachtet werden und zeitgleich mit dem Ablesen des Messwertes der Reset-Button am WeMos betätigt und gehalten werden. Dadurch werden keine weiteren Messwerte mehr an den MQTT-Broker gesendet und der zugehörige IST-Wert kann bequem abgelesen werden.    

Im Excel-Sheet können jetzt die Werte für:   

1. **PGA_xx**  -  Der Wert für den PGA_xx des entsprechenden Kanals [V, IA, IB]
2. **U RMS IST Ref.**  -  Der qualifiziert gemessene Wert der Eingangsspannung
3. **U RMS IST ADE**  -  Der per MQTT ausgelesene RMS-Wert des entsprechenden Kanals [V, IA, IB] 
  
eingetragen werden.   

Im Excel-Sheet kann jetzt die Messwertabweichung sowie der einzustellende GAIN-Wert des entsprechenden Kanals abgelesen werden.  

![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/Cal_RMS.PNG)

***
## Einstellung der GAIN-Werte
Der im vorherigen Schritt ermittelte Gainwert ist in das entsprechende Register zu schreiben.  

|Input|Register|
| :--- | :--- |
|V|AVGAIN|
|IA|AIGAIN|
|IB|BIGAIN|

Mit dem Gain-Register kann der Messwert um +/-50% korrigiert werden.  

|Korrektur|RegisterValue|
| :--- | :--- |
|+50%|0x600000|
|0%|0x400000 (default)|
|-50%|0x200000|

Die RMS-Values sind jetzt hinreichend kalibriert.
Um die Genauigkeit bei kleinen Messwerten zu erreichen, kann zusätzlich noch ein Offsetabgleich durchgeführt werden.  
[RMS Offsetabgleich]()

***
## Einstellung der Übersetzungsfaktoren für die Anzeigewerte (k-Faktor)
Der ADE7953 ist jetzt auf die Anzeige der sekundären Messwerte kalibriert. Um die übertragenen Messwerte in primären größen anzuzeigen gibt es für alle drei Inputs zusätzliche "Soft-Register". Mit den Soft-Registern können die Faktoren für die Umrechnung der sekundären Messgrößen auf Primärwerte eingestellt werden.  

|Input | Soft-Register|
| :--- | :--- |
|V|k_V|
|IA|k_IA|
|IB|k_IB|

Beispiel:  
Gemessen werden soll die Netzspannung in Höhe von 230VAC. Zum Einsatz kommt ein Spannungsteiler im Verhältnis 1500:1. Damit wird die angeschlossene primäre Netztspannung von 230VAC auf einen Sekundärwert von 230VAC / 1500 = 0,1533V umgesetzt. Demnach muss der sekundäre Messwert des ADE7953 mit dem k-Faktor 1500 multipliziert werden um die Anzeige des Primärwertes zu erreichen.

***
# **_Korrektur der Winkelfehler [IA, IB]_**
Gerade bei der Nutzung von Stronwandlern (CT) für die Umsetzung der Primärstöme in eine sekundäre Spannung ist die Korrektur von möglichen Winkelfehlern sinnvoll.
  
***
## Vergleich der SOLL-/ und IST-Werte [ANGEL_A/B]
Der Winkelfehler sollte mit rein ohmscher Last durchgeführt werden, da hier der SOLL-Winkel auf 0° festgelegt werden kann.  

Für die Aufnahme der Vergleichsmesswerte muss die Periodendauer der Spannung (...values/PERIOD) und der Istwert des Winkels (.../values/ANGLE_x) möglichst ohne Zeitversatz abgelesen werden. Hierfür kann der Reset-Button am WeMos betätigt und gehalten werden. Dadurch werden keine weiteren Messwerte mehr an den MQTT-Broker gesendet und die zugehörigen Werte können bequem abgelesen werden.    

Im Excel-Sheet können jetzt die Werte für:   

1. **t Periode**  -  Der Wert für die Periodendauer des Spannungskanals
2. **ANGLE_x IST**  -  Der Wert für den Winkel des Stromes
  
eingetragen werden.   

Im Excel-Sheet kann jetzt der Korrekturwert des Kanals abgelesen werden.  

![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/Cal_Angle.PNG)   

***
## Einstellung der Korrektur-Werte
Der im vorherigen Schritt ermittelte Korrekturwert ist in das entsprechende Register zu schreiben.  

|Input|Register|
| :--- | :--- |
|IA|PHCALA|
|IB|PHCALB|  

_Bei mir sieht es so aus, als ob das PHCALA-Register Einfluss auf beide Winkelmessungen (IA/IB) hat._
_Ich habe einfach zuerst das PHCALA-Register und im Anschluss das PHCALB-Register eingestellt._
_Damit wurde der Einfluss des PHCALA-Registers im Nachgang quasi wieder korrigiert._

Mit dem Korrekturwert kann der gemessene Winkel um 427,81µs korrigiert werden.  
Hierzu muss die gemessene Winkelabweichung in Grad in den Zeitversatz zwischen dem Nulldurchgang der Spannung und dem des entsprechenden Stromes. Hierzu ist die aktuelle Periodendauer der Spannung zu berücksichtigen.  

Beispiel:  
Die gemessene Periodendauer beträgt 20,07ms und der Angezeigte Winkel beträgt 0,64°. Demnach entsprechen 0,64° bei einer Periodendauer von 20,07° einem Zeitversatz von 20,07ms / 360° * 0,64° = 0,03568ms = 35,68µs.  
Die Korrektur kann in maximal 383 Schritten mit je 1,117µs vorgenommen werden. Daraus erbit sich eine Korrektur von 35,68µs / 1,117µs = 32. Das Vorzeichen ergibt sich durch die zu korrigierende Richtung. In diesem Fall muss der gemessene Winkelwert um DEC 32 nach unten, also negativ korrigiert werden, was einem Korrekturwert von -32 entspricht.  
Zu beachten ist jedoch, das der Registerwert im "10-bit sign magnitude format" geschrieben werden muss.
Im "10-bit sign magnitude format" entspricht das Bit-10 dem Vorzeichen (positiv=0, negativ=1). Somit müssen bei negativen Zahlenwerten zu dem Dezimalwert (DEC) 512 (Wertigkeit Bit 10) hinzu addiert werden. In diesem Beispiel 32 + 512 = 544.

***
# **_Kalibrierung der Leistungsmesswerte_**
***

## Abhängikeit der Leistungsmesswerte von der Eingangsempfindlichkeit
Die Leistungsmesswerte werden aus dem Messwert der Spannung [V] und dem Messwert des Stromes [IA/B] berechnet. Das Register für die Leistungsmesswerte erreicht 100% (DEZ 4.862.401) wenn sowohl der Spannungs als auch der Stromeingang einen Eingangslevel von 100% haben.  

Beispiel:
Der Spannungseingang und der Stromeingang haben eine eingestellte Eingangsempfindlichkeit von +/-250mV = 100% bei 176,78mV RMS. Daraus ergibt sich eine sekundäre Wirkleistung (bei cosPHI=1) von 176,78 V x 176,78 (A) = 0,03125 W = 100% = 4.862.401.

Bei anderen Kombinationen ändert sich der Leistungsmessbereich entsprechen.

|V Full-Scale|V RMS-Input|I Full-Scale|I RMS Full-Scale|P MAX|P Register|Skale Level|
|:---|:---|:---|:---|:---|:---|:---|
|+/-500mV|353,55mV|+/-250mV|176,78mV|0,0625|4.862.401|100%|
|+/-500mV|353,55mV|+/-500mV|353,55mV|0,1250|4.862.401|100%|
|+/-250mV|176,78mV|+/-31,25mV|22,1mV|0,0039|4.862.401|100%|

***

## Vergleich der SOLL-/ und IST-Werte [P, Q, S]
Für die Aufnahme der Vergleichsmesswerte müssen die Eingangsspannungen und die Istwerte der Topics .../values/V_RMS und .../values/IA_RMS [V_RMS, IB_RMS] möglichst ohne Zeitversatz abgelesen werden. Hierfür kann z.B. das Messgerät beobachtet werden und zeitgleich mit dem Ablesen der Messwerte der Reset-Button am WeMos betätigt und gehalten werden. Dadurch werden keine weiteren Messwerte mehr an den MQTT-Broker gesendet und der zugehörige IST-Wert kann bequem abgelesen werden.    
 
Im Excel-Sheet können jetzt die Werte für:   

1. **PGA_V**  -  Der Wert für den PGA_V der Spannung V
2. **PGA_xx**  -  Der Wert für den PGA_xx des entsprechenden Strom-Kanals [IA, IB]
3. **U RMS IST Ref.**  -  Der qualifiziert gemessene Wert der Eingangsspannung
4. **Ix RMS IST Ref.**  -  Der qualifiziert gemessene Wert der Eingangsspannung für den entsprechenden Strom [IA, IB]
5.  **cosPHI IST** - cosPHI der Last, vorzugsweise sollte eine rein ohmsche Last genutzt werden 
6. **P/Q/S IST ADE**  -  Der per MQTT ausgelesene Leistungswert [P, Q, S] 
  
eingetragen werden.   

Im Excel-Sheet kann jetzt die Messwertabweichung sowie der einzustellende GAIN-Wert  
der entsprechenden Leistung abgelesen werden.

![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/Cal_Power.PNG)

***
## Einstellung der GAIN-Werte
Der im vorherigen Schritt ermittelte Gainwert ist in das entsprechende Register zu schreiben.  

|Messwert|Register|
| :--- | :--- |
|P_A|AWGAIN|
|Q_A|AVARGAIN|
|S_A|AVAGAIN|
|P_B|BWGAIN|
|Q_B|BVARGAIN|
|S_B|BVAGAIN|

Mit dem Gain-Register kann der Messwert um +/-50% korrigiert werden.  

|Korrektur|RegisterValue|
| :--- | :--- |
|+50%|0x600000|
|0%|0x400000 (default)|
|-50%|0x200000|

Die Power-Values sind jetzt hinreichend kalibriert.
Um die Genauigkeit bei kleinen Messwerten zu erreichen, kann zusätzlich noch ein Offsetabgleich durchgeführt werden.  
[Power Offsetabgleich]()

***
## Abhängigkeit der Leistungsmesswerte von den k-Faktoren [k_V, k_IA, k_IB]
Die k-Faktoren für die Eingangsmesswerte sind in die Berechnung der Leistungsmesswerte integriert. Sind k-Faktoren angegeben werden auch die Leistungsmesswerte in Primärwerten bereitgestellt.


***
# **_Kalibrierung der Eneriemesswerte_**
***

## Vergleich der SOLL-/ und IST-Werte [W, Wb, Ws]  
Für die Aufnahme der Vergleichsmesswerte **MUSS **die Eingestellte Leistung für die Zeit der Integrationszyklen Konstant gehalten werden. Vorzugsweise ist die Kalibrierung des Energiemesswertes bei einem Leistungswert von 100% der Nennleistung durchzuführen. Die Nennleistung errechnet sich aus 100% Spannung x 100% Strom.  
 
müssen die Eingangsspannungen und die Istwerte der Topics .../values/V_RMS und .../values/IA_RMS [V_RMS, IB_RMS] möglichst ohne Zeitversatz abgelesen werden. Hierfür kann z.B. das Messgerät beobachtet werden und zeitgleich mit dem Ablesen der Messwerte der Reset-Button am WeMos betätigt und gehalten werden. Dadurch werden keine weiteren Messwerte mehr an den MQTT-Broker gesendet und der zugehörige IST-Wert kann bequem abgelesen werden.    
 
Im Excel-Sheet können jetzt die Werte für:   

1. **PGA_V**  -  Der Wert für den PGA_V der Spannung V
2. **PGA_xx**  -  Der Wert für den PGA_xx des entsprechenden Strom-Kanals [IA, IB]
3. **U RMS IST Ref.**  -  Der qualifiziert gemessene Wert der Eingangsspannung
4. **Ix RMS IST Ref.**  -  Der qualifiziert gemessene Wert der Eingangsspannung für den entsprechenden Strom [IA, IB]
5.  **cosPHI IST** - cosPHI der Last, vorzugsweise sollte eine rein ohmsche Last genutzt werden 
6. **P/Q/S IST ADE**  -  Der per MQTT ausgelesene Leistungswert [P, Q, S] 
  
eingetragen werden.   

Im Excel-Sheet kann jetzt die Messwertabweichung sowie der einzustellende GAIN-Wert  
der entsprechenden Leistung abgelesen werden.

![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/Cal_Energy.jpeg)   
***

## Einstellung der GAIN-Werte  
   
***
 