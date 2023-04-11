## Status
Accepted

## Kontext
Wie in [ADR 1: Implementierungsansatz](https://github.com/mi-classroom/mi-web-technologien-beiboot-ss2023-acvm007/wiki/ADR-1:-Implementierungsansatz) beschrieben, muss eine konkrete Lösung gefunden werden, eine PWA zu implementieren.

## Entscheidung
Für die Implementierung der PWA wird das Framework [Quasar](https://quasar.dev/) verwendet. Quasar ist ein erprobtes Framework und wurde bereits für die Entwicklung einer Web-App eingesetzt. Um das Wissen in diesem Framework zu vertiefen, soll es nun verwendet werden, eine PWA zu implementieren. Des Weiteren erlaubt es Quasar direkt auch Komponenten und Icons im Frontend zu nutzen und mit relativ wenig Aufwand kann aus derselben Codebasis eine Cordova/Capacitor Native App erstellt werden.

## Konsequenzen
Durch das Nutzen von Quasar wird die Nutzung des Frontend-Frameworks VueJS wie in [ADR 3: VueJS als Frontend Framework](https://github.com/mi-classroom/mi-web-technologien-beiboot-ss2023-acvm007/wiki/ADR-3:-VueJS-als-Frontend-Framework) erforderlich. Die bereits gestellten Komponenten und Designs von Quasar machen extra ADRs zur Festlegung eines Komponenten- und Styling-Frameworks überflüssig, da diese Funktionalitäten ebenfalls von Quasar übernommen werden.