# FHEM

Beispielhafte Konfigurationsdateien liegen [hier](https://github.com/Pfannex/ADE7953_Breakoutboard/tree/master/FHEM). Die .gplot-Dateien kommen ins Verzeichnis `fhem/www/gplot` der FHEM-Installation.

Um das ADE7953-MQTT-Wattmeter in FHEM einzubinden, wird die MQTT/MQTT_DEVICE-Suite von Gerätetypen verwendet.

Der Verlauf von V, IA und IB wird im Plot _plotrms_ gezeigt.

Um die Wellenform anzuzeigen, wird zunächst das Wellenform-Log geleert, indem in FHEM der Befehl _`set waveformlog clear`_ ausgeführt wird. Danach werden die Wellenformen von V, IA und IB geholt. Da MQTT_DEVICE noch nicht mächtig genug ist, dies zu erledigen, muss mit einem gesonderten Werkzeug (z.B. MQTT Spy) die Veröffentlichung der Momentanwerte angestoßen werden. Im Beispiel erfolgt dies über die Topics `Node52/ADE7953/getValues/V_INST`, `Node52/ADE7953/getValues/IA_INST` und `Node52/ADE7953/getValues/IB_INST`. Die Wellenformen werden dann im Plot _plotwaveform_ angezeigt.

