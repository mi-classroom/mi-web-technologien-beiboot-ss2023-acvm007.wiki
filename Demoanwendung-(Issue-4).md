## Einleitung
<b>
Die Demoanwendung zu ARlebnispfade erlaubt dem Anwender verschiedene ARlebnisse an verschiedenen vordefinierten Orten zu Triggern. Hierbei kann ein Ereginiss entweder an GPS Koordinaten gebunden sein, oder durch einen Marker gestartet werden. ARlebnisse können aus reinen Geometrischen Formen bestehen, Bilder oder Videos darstellen. Das Laden von eigenen Models im *..glb oder *.gltf Format ist auch unterstüzt. Auch ist es möglich auf einem beliebigen Mesh ein Audio abzuspielen. Zu jedem ARLebniss können seperate Informationen hinterlegt werden, die auch ausserhalb des ARLebnisses angesehen werden können. Eine Kartenübersicht ermöglicht dem Anwender die Optimalest Route zwischen den ARLebnissen zu finden und seine Anfahrt optimal zu planen.
</b>
<hr>
In diesem Abschnitt wird die Demoanwendung mit ihren Funktionen und Limitationen beschrieben. Ausserdem weden die während der Entwicklung gewonnene Erkenntnisse aus dem Abschnitt [Learnings](https://github.com/mi-classroom/mi-web-technologien-beiboot-ss2023-acvm007/wiki/Learnings) hier ergänzt.

## ARlebnispfade und ARlebnisse
Es gibt mehrere ARlebnispfade in der Demonawendung, wobei zu Demonstrationszwecken jeder Pfad mit einer anderen Demo ausgestattet ist. Innerhalb jedes ARlebnispfades gibt es zwei reale Events (Landmarks aus Google Maps) und mindestens zwei Location Based Demos sowie jeweils eine Marker Based Demo.
Um das Laden von eigenen Models im GLTF Format zu demonstrieren bietet der erste ARlebnispfad (Wiehl) sieben Test Cases, davon drei, welche GLTF Models darstellen. Die anderen Test Cases stellen alle einen Würfel mit verschiedenen Texturen (Plain, Video und Bild) dar.

### Gestaltung der ARlebnisse
Um die ARlebnisse möglichst immersiv zu gestalten wurde darauf geachtet, dass die dargestellten Meshes nicht zu viel Platz einnehmen. Unter Meshes mit Abspielbaren Medien wie Audio und/oder Video wurde ein kleiner Play bzw. Pause Button plaziert um das Abspielen des ARlebnisses zu kontrolieren. 
Um Abspielbare Inhalte immer komplett auf dem Bildschirm anzuzeigen wird bei reinen Video- und Bildinhalten (denen kein extra definiertes Mesh zugrunde liegt) eine feste Höhe definiert und die Weite entsprechend des Aspect Ratios des darzustellenden Inhalts angepasst. Bei abspielbaren Inhalten dene extra ein Mesh gegeben wurde findet keine Anpassung der Größe statt, sondern der Inhalt wird skalier bzw. abgeschnitten um sich andas zugrunde liegende Mesh anzupassen.

## Funktionalität
//TBD

## Datenhaltung
//TBD

## Bugs
Da der Browser kein automatisches abspielen von Video- oder Audioquellen zulässt, muss ein solche ARlebnis aktiv vom Anwender gestartet werden. Auch gibt es kein automatisches pausieren der abspielbaren Inhalte sobald das Mesh aus dem Sichtfeld der Kamera verschwindet
