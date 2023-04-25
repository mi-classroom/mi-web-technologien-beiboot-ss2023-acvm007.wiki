# Einleitung
Auf dieser Seiter werden die während der Entwicklung gewonnen Erkentnisse und Stolpersteine festgehalten.

# Marker Based Tracking
Für das Marker Based Tracking wurden drei Marker implementiert: Hiro, AR.js und Kanji. Für den Kanji Marker wurde gezielt ein Pattern verwendet, welches das Kanji Symbol in verschiedenen Rotationen aufzeigt. Jedoch war ein Tracking basierend auf diesem Pattern File und dem Bild nicht möglich, weshalb es effektiv nur zwei funktionierende Marker gibt.

## Geometrisches Objekt
Das Marker Based Tracking mittels ThreeJS und AR.js klappt sehr gut auf mobilen (Android) Endgeräten ab ca. 1 Meter entfernung. Ab mehr wird die Rendering/Tracking Perfomance ein Hit and Miss, je nachdem wie die Kamera zum Marker steht. Die Positionierung ist dann ebenfalls off center vom Marker.
Ab einer Distanz von einem Meter war bei Firefox das Objekt ziemlich gnau auf dem Makrer, bei Chrome hingegen hing es an der unteren Kante. Bei Leichter Bewegung der Kamera blieben die Objekte in beiden Browsern gut getracked an der initialen Stelle.
Beim Testen mit der Desktop Webcam waren sowohl die Proportionen des Geometrischen Objekts falsch, als auch die Position in Bezug auf den Marker.

## Audio
In der Entwicklungsumgebung und ausgehend von einem Desktop PC funktioniert das Abspielen eines Songs super sobald der gewählte Marker ins Bild kommt. Auf dem getesteten Android Gerät war es nur sporadisch m"glich den Song zu starten. Was zum aktuellen Zeitpunkt nicht klappt, ist das beenden des Audio wenn der Marker das Bild verlässt. Es ist momentan ein komplettes neu Laden der Seit vonnöten.

# Location Based Tracking
Bei dem Loacation Based Ansatz ist zu bemerken, dass dieser nur in Firefox funktioniert. Die Positionierung erfolgt auf den GPS Daten des Nutzers und setzt das Objekt Nördlich der ursprünglichen Koordinaten, sodass es dem Nutzer seiner Initialposition direkt gegenüber ist und verschwindet sobald dieser sich rumdreht oder anderweitig entfernt. Aufgrund dieser strikten Positionierung ist dieses Feature nur mit einem Smartphone zu erkennen. Auf Firefox kannes sein, dass ein FPS Error geworfen wird, was dazu führt, dass die initialen GPS Koordinaten nicht geändert werden.

## Geometrisches Objekt
Das Tracking des geometrischen Objekt klappt sehr gut (Android).

## Audio
Dieses Feature konnte noch nicht implementiert werden, da dies mit den Angedachten Methoden aufgrund des GPS Fehlers in Firefox nicht funktioniert. Die Idee ist, das ["gpsupdate"](https://ar-js-org.github.io/AR.js-Docs/location-based/#projection-details) Event von Ar.js hierfür zu nutzen.
