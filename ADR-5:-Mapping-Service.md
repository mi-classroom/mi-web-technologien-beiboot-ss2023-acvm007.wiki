## Status
Approved

## Kontext
Für das Projekt gilt es eine Lösung zu finden, um ARlebnisse auf einer Karte darzustellen. Dabei sollte es möglich sein basiernd auf den Kartenpunkten Informationen zu diesen einsehe zu können und direkt zum ARLebnis zu kommen. Ebenfalls sollte eine Route zwischen den ARlebnissen und der aktuellen User Position angezeigt werden. Wenn möglich sollte dem Nutzer auch Weganweisungen und die optimalste Route zum nächsten Evcent angezeigt werden können.

## Optionen
Es gibt mehrer Optionen, die in Betracht gezogen wurden um einen solchen Mapping Service zu implementieren.
1. MapBox
2. vue3-openlayers
3. Leaflet
4. Google Maps API

## Entscheidung
Da die Google Maps API nicht ohne Kredikarte verwendet werden kann, war diese schon von vornherein raus, auch wenn sie zu anfangs der Favorit war.
Nach einigen Test stellte dich heraus, dass vue3-openlayers am besten funktionierte und keine Rate Limit auf die API Anfragfen hat (wie MapBox).

## Konsequenzen
Durch die Nutzung von vue3-oppenlayers wird die Komponente etwas komplexer, und wahrscheinlich wird eine neu Komponente zm Rendern der Karte erstellt wwerden müssen. Einige Features, die bei der Google Maps API einfach einzubinden währen, wie Anzeigen der Anfahrt ist mit OpenLayers leider nicht möglich. Weshalb sich auf das reine Anzeigen von ARlebnissen beschränkt werden muss.