# Kalibrierung
Für die Kalibrierung des ADE7953 wir zum Einen eine stabile Wechselspannungsquelle zum Anderen ein Spannungsmessgerät mit einer möglichst guten Fehlerklasse benötigt.

Die zum Kalibrieren benötigte Messspannung muss im Bereich von 0-200mV möglichst fein regelbar sein.
Hierzu kann die Wechselspannungsquelle mit einem Spannungsteiler und einem Poti herunter gesetzt werden.

Zur Vereinfachung der Berechnungen kann dieses [Excel-Sheet](https://github.com/Pfannex/ADE7953_Breakoutboard/raw/master/_Datasheet/calibration.xls) genutzt werden:

***
### _Kalibrierung der RMS-Werte_
Die Kalibrierung der der RMS-Messwerte hat keinen Einfluss auf die Kalibrierung der Leistungsmesswerte.

1. **Einstellen der Eingangsempfindlichkeit des Messeingangs [V, IA, IB]**
Die Eingangsempfindlichkeit der 3 Messeingänge [V, IA, IB] wird über die PGA_x Register eingestellt.
2. re


![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/Cal_RMS.PNG)





![](https://github.com/Pfannex/ADE7953_Breakoutboard/blob/master/Pics/Cal_Power.PNG)




***

|Payload|Type|Payload|
| :--- | ---: | :--- |