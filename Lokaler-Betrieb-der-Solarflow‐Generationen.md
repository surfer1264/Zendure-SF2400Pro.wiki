21.03.2026 auf eine Frage eines Users:

https://forum.zendure.com/d/23585/9

vielen Dank für Ihre Nachricht und Ihr Interesse an den **lokalen Konnektivitätsfunktionen** unseres Systems.

Wir möchten gerne klarstellen, dass die lokale Kommunikation zwischen dem Shelly Pro 3EM und Ihrem SolarFlow 2400 AC tatsächlich unterstützt wird und das System nicht zwingend auf die Cloud angewiesen ist. Es scheint hier ein Missverständnis bezüglich der Aktivierung und Funktionsweise dieser Eigenschaft zu geben.

## Lokale Kommunikation: Wie sie funktioniert

### Szenarien mit einem Gerät
Wenn Sie eine SolarFlow-Einheit und den Smart Meter im selben Wi-Fi-Netzwerk betreiben, kann das System auch ohne Internetverbindung lokal arbeiten. Es passt die Ausgabe weiterhin basierend auf den Echtzeit-Leistungsmessungen des Zählers an.

### Szenarien mit mehreren Geräten
Bei Setups mit mehreren SolarFlow-Einheiten ist eine lokale Koordination möglich, erfordert jedoch eine einmalige manuelle Aktivierung. Bitte folgen Sie diesen Schritten:
Öffnen Sie die Zendure App und gehen Sie zu HEMS → Einstellungen → Lab Feature.
Aktivieren Sie die Option "Multi-to-One Local Communication".
Sobald dies aktiviert ist, können Ihre drei Einheiten lokal koordinieren, selbst wenn die Internetverbindung getrennt ist.

## Wichtige Hinweise zum Lokalmodus
Auch wenn die lokale Kommunikation funktioniert, gibt es einige Eigenschaften, die Sie beachten sollten:

1️⃣ Statusanzeige in der App: 

Im reinen Lokalmodus (Internet getrennt) zeigt die App keine Echtzeit-Statusupdates an, da keine Daten mit der Cloud synchronisiert werden. Dies ist normal und beeinträchtigt nicht die Funktionsfähigkeit des Systems.

2️⃣ Voraussetzungen: 

Zendure-Speichergeräte (wie der SF2400AC) und der Smart-CT-Messwandler müssen mit demselben lokalen Netzwerk und Router verbunden sein. Der Router und das lokale Netzwerk müssen einwandfrei funktionieren.

3️⃣ Erweiterte Funktionen: 

Strategien, die auf Cloud-Intelligenz angewiesen sind (wie die Optimierung dynamischer Stromtarife), sind offline nicht verfügbar. Die grundlegende Lastfolge- und Eigenverbrauchsoptimierung funktioniert jedoch weiterhin.

4️⃣ Überprüfung: 

Sie können bestätigen, dass das System auf lokale Befehle reagiert, indem Sie Ihren Netzanschlusszähler (installiert von Ihrem Stromanbieter) direkt beobachten – die Geräte balancieren die Leistung weiterhin gemäß Ihren Einstellungen aus.

### Basiert die App auf der Cloud?
Die App selbst kommuniziert je nach Kontext sowohl mit der Cloud als auch mit lokalen Geräten. Für Konfigurationsänderungen und Statusüberwachung nutzt sie typischerweise die Cloud-Synchronisation. Die Kernbetriebslogik – insbesondere bei aktivierter lokaler Kommunikationsfunktion – ermöglicht es den Geräten jedoch, autonom ohne Cloud-Abhängigkeit weiterzufunktionieren.

Mit freundlichen Grüßen
Zendure Technical Support Team
