## Z-HA Hack: Warum? 

Ich setze [**Z-HA 1.2.5 als Grundlage**](https://github.com/Zendure/Zendure-HA/releases/tag/1.2.5) für meine Regelengine ein

Die neuen SF2400AC+, SF1600AC+, SF2400Pro sind erst ab Z-HA 1.3.x integriert. (Stand 01.5.2026)
Ontop migriert Z-HA alle Entitäten (1.3.x). Die Akku-Entitäten erhalten alle neue Namen. Automationen und Konfigurationen werden migriert. NodeRed wird nicht migriert. Es ist also auch mit Nacharbeiten zu rechnen, wenn man auf 1.3.x wechselt. Ein Zurück gibts nicht mehr ohne Verlust von Historie für einige der Sensoren.

Ich die Z-H 1.2.5 angepasst, um die neue Generation von Hubs (SF2400AC+, SF1600AC+, SF2400Pro) zu unterstützen.

Das Vorgehen sollte für alle drei Geräte funktionieren. Dargestellt wird es hier **für den SF2400Pro** und getestet. Für die anderen beiden Hubs muss das analog nachgezogen werden. (Oder schaut in die aktuellen Pre Versionen).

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

## devices/solarflow2400pro.py

- unter `zendure_ha/devices`
- die Datei `solarflow2400pro.py` anlegen
- mit folgendem Code: [solarflow2400pro.py](https://github.com/surfer1264/Zendure-SF2400Pro/blob/main/ZHA125_Hack/solarflow2400pro.py)

## api.py

- unter `zendure_ha`
- die Datei `api.py` anpassen
- mit folgenden Anpassungen:

1️⃣ die folgende Zeile einfügen in den darauffolgenden Block 

`from .devices.solarflow2400pro import SolarFlow2400Pro`

**Ausschnitt**
```
from .device import ZendureDevice
from .devices.ace1500 import ACE1500
from .devices.aio2400 import AIO2400
from .devices.hub1200 import Hub1200
from .devices.hub2000 import Hub2000
from .devices.hyper2000 import Hyper2000
from .devices.solarflow800 import SolarFlow800
from .devices.solarflow800Plus import SolarFlow800Plus
from .devices.solarflow800Pro import SolarFlow800Pro
from .devices.solarflow2400ac import SolarFlow2400AC
from .devices.superbasev4600 import SuperBaseV4600
from .devices.superbasev6400 import SuperBaseV6400

from .devices.solarflow2400pro import SolarFlow2400Pro

```

2️⃣ 
die Zeile 

`        "solarflow 2400 pro": SolarFlow2400Pro, ` einfügen in den darauf folgenden Block:

**Ausschnitt**
```
class Api:
    """Zendure API class."""

    createdevice: dict[str, Callable[[HomeAssistant, str, str, Any], ZendureDevice]] = {
        "ace 1500": ACE1500,
        "aio 2400": AIO2400,
        "solarflow aio zy": AIO2400,
        "hub 1200": Hub1200,
        "solarflow2.0": Hub1200,
        "hub 2000": Hub2000,
        "solarflow hub 2000": Hub2000,
        "hyper 2000": Hyper2000,
        "hyper2000_3.0": Hyper2000,
        "solarflow 800": SolarFlow800,
        "solarflow 800 pro": SolarFlow800Pro,
        "solarflow 800 plus": SolarFlow800Plus,
        "solarflow 2400 ac": SolarFlow2400AC,
        "superbase v6400": SuperBaseV6400,
        "superbase v4600": SuperBaseV4600,

        "solarflow 2400 pro": SolarFlow2400Pro,
```

## device.py 

Damit der Akku gefunden wird:

- unter `zendure_ha` im Abschnitt `class ZendureBattery(EntityDevice):`
- die Datei `device.py` anpassen
- mit folgenden Anpassungen:

```
            case "J":
                model = "I2400"
                self.kWh = 2.4
            case "G":
                model = "AB3000L"
                kWh = 2.88
```


## Restart HA

## Use on your own risk

Inwiefern das auch in anderen / älteren Versionen funktioniert...kann ich nicht sagen.


