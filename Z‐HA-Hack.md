## Z-HA Hack: Warum? 

Ich setze Z-HA 1.2.5 als Grundlage für meine Regelengine ein

Die neuen SF2400AC+, SF1600AC+, SF2400Pro sind erst ab Z-HA 1.2.6 integriert. Dies sind alles Pre-Releases
Ontop migriert Z-HA alle Entitäten. Ein Zurück gibts nicht mehr ohne Verlust von Historie.

Daher habe ich die Z-H 1.2.5 angepasst.

Das Vorgehen sollte für alle drei Geräte funktionieren. Dargestellt wird es hier für den SF2400Pro

## Debuglog

Wenn man Z-HA im Debugmodus startet (vor dem Hack), dann findet man, dass
- Z-HA alle Geräte im Account findet 
- das Gerät aber nicht anlegen kann: "Device SolarFlow 2400 Pro is not supported!"

```
'Hub 1200', 'snNumber': 'POXXXXX641', 'online': True, 'lcnSupport': 1, 'ip': '192.168.178.95'}
2026-03-20 22:01:03.242 INFO (MainThread) [custom_components.zendure_ha.manager] Adding device: yyyyyyyyy SolarFlow 2400 Pro => {'protocol': '', 'server': '', 'username': '', 'password': '', 'port': 0, 'enable': False, 'deviceName': 'Herwegh2400Pro', 'productKey': 'cccccc', 'deviceKey': 'yyyyyyyyy', 'productModel': 'SolarFlow 2400 Pro', 'snNumber': 'EEEEEEEEEEEEE', 'online': True, 'lcnSupport': 2, 'ip': '192.168.178.143'}
2026-03-20 22:01:03.243 INFO (MainThread) [custom_components.zendure_ha.manager] Device SolarFlow 2400 Pro is not supported!
2026-03-20 22:01:03.244 INFO (MainThread) [custom_components.zendure_ha.manager] Loaded 1 devices
```

Es fehlen die Informationen zur Geräteintialisierung

## device/solarflow2400pro.py

- unter `zendure_ha/devices`
- die Datei `solarflow2400pro.py` anlegen
- mit folgendem Code: [solarflow2400pro.py](https://github.com/surfer1264/Zendure-SF2400Pro/blob/main/ZHA125_Hack/solarflow2400pro.py)