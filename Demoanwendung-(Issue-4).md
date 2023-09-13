## Einleitung
<b>
Die Demoanwendung zu ARlebnispfade erlaubt dem Anwender unterschiedliche ARlebnisse an verschiedenen vordefinierten Orten zu Triggern. Hierbei kann ein Ereginiss entweder an GPS Koordinaten gebunden sein, oder durch einen Marker gestartet werden. ARlebnisse können aus reinen Geometrischen Formen bestehen, Bilder oder Videos darstellen. Das Laden von eigenen Models im *.glb oder *.gltf Format ist auch unterstüzt, sowie das Abspielen von Animationen in diesen Modellen. Auch ist es möglich auf einem beliebigen Mesh ein Audio abzuspielen. Zu jedem ARLebniss können seperate Informationen hinterlegt werden, die auch ausserhalb des ARLebnisses angesehen werden können. Eine Kartenübersicht ermöglicht dem Anwender die optimalste Route zwischen den ARLebnissen zu finden und seine Anfahrt optimal zu planen.
</b>

***

In diesem Abschnitt wird die Demoanwendung mit ihren Funktionen und Limitationen beschrieben. Ausserdem werden die während der Entwicklung gewonnenen Erkenntnisse aus dem Abschnitt [Learnings](https://github.com/mi-classroom/mi-web-technologien-beiboot-ss2023-acvm007/wiki/Learnings-w%C3%A4hrend-der-Basisimplementierung-(Issues-1-und-3)) hier ergänzt.

## ARlebnispfade und ARlebnisse
Es gibt mehrere ARlebnispfade in der Demonawendung, wobei zu Demonstrationszwecken jeder Pfad mit einer anderen Demo ausgestattet ist. Innerhalb jedes ARlebnispfades gibt es zwei reale Events (Landmarks aus Google Maps) und mindestens zwei Location Based Demos sowie jeweils eine Marker Based Demo.
Um das Laden von eigenen Models im GLTF Format zu demonstrieren bietet der erste ARlebnispfad (Wiehl) sieben Test Cases, davon drei, welche GLTF Models darstellen. Die anderen Test Cases stellen alle einen Würfel mit verschiedenen Texturen (Plain, Video und Bild) dar.


### Demo der ARlebnisse
Es gibt verscheidene Arten von ARlebnissen, die zu Demozwecken implementiert wurden. Bei diesen Test ARlebnissen werden verschiedene Anwendungen demonstriert:
1. Video und Image ARlebnisse: Hierbei wird auf ein Mesh (entweder ein Würfel oder Plane) eine ThreeJS Videotextur oder Bildtextur gerendert. Die Videotextur kann auf Knopfdruck abgespielt werden.
2. Audio ARlebniss: Hierbei wird eine Audioquelle parallel zu dem ARlebnis geladen und kann auf Knopfdruck abgespielt werden
3. Simple ARLebnisse: Hierbei wird ein Würfel als ARLebnis mit 6 verschiedenen Texturen gerendert.
4. GLTF Models: Hier werden eigene Models im GLTF Format (.glb/.gltf) mithilfe des ThreeJS GLTFLoaders geladen. Für die Demo gibt es drei Models: Ein Gladiatoren Schwert, einen Stuhl und ein Space Shuttle. Bis auf den Stuhl haben alle GLTF Models Animationen mit Blender exportiert, welche über das Setzen des Attributs "animated" abgespielt werden können. Um zu vermeiden in der ThreeJS Szene selber Licht zu benötigen mussten alle GLTF Models in Blender mit Punctual Lights ausgestatte werden, da nur diese Art von GLTF mit exportiert werden kann.
Neben den GLTF Models gibt es die ARLebniss für Location und Marker Based, wobei abspielbare Inhalte wie Video und Audio bei Markerbase ARLebnissen aufgrund des Winkels des Objekts nicht abgespielt werden können.
Video und Bildinhalte können und werden (teils) in der Demoanwendung über das Internet geladen. GLTF Modelle und Audioinhalte müssen lokal refernziert sein (oder als ArrayBuffer geladen werden). Im Falle der Demonanwendung werden diese beiden Inhalte aus dem Public folder geladen.
Alle Testerlebnisse haben keine direkten GPS Koordinaten sondern werden zur Laufzeit mit den GPS Koordinaten des Anwenders gespeist und modifizieren die Erlebniss-Position, sodass das Event nördlich des Anwenders zu sehen ist. Aufgrund der Beschaffenheit von Längen- und Breitegraden, kann es sein, dass Norden nicht unbedingt vor dem Anwender ist, sondern etwas Reichts oder Links, oder gar hinter dem Anwender. Da muss leider etwas Suche betrieben werden bis das Objekt gefunden ist. 
Zur Vereinfachung wurde für alle Marker Based ARlebnisse nur der AR.JS Maker verwendet. (unter Markeer Images)

### Gestaltung der ARlebnisse
Um die ARlebnisse möglichst immersiv zu gestalten wurde darauf geachtet, dass die dargestellten Meshes nicht zu viel Bildschirmplatz einnehmen. Unter Meshes mit abspielbaren Medien wie Audio und/oder Video wurde ein kleiner Play bzw. Pause Button plaziert um das Abspielen des ARlebnisses zu kontrollieren. 
Um abspielbare Inhalte immer komplett auf dem Bildschirm anzuzeigen wird bei reinen Video- und Bildinhalten (denen kein extra definiertes Mesh zugrunde liegt) eine feste Höhe definiert und die Weite entsprechend des Aspect Ratios des darzustellenden Inhalts angepasst. Bei abspielbaren Inhalten dene extra ein Mesh gegeben wurde findet keine Anpassung der Größe statt, sondern der Inhalt wird skalier bzw. abgeschnitten um sich an das zugrunde liegende Mesh anzupassen.

## Datenhaltung
Alle ARlebnispfade und ARLebnisse werden in jeweils einem Array in einer JSON Datei gespeichert. Diese Datei liegt unter /src/data/store.json. Dabei besteht ein ARlebnispfad lediglich aus einer ID, einem Titel, einem Pfad zu einem Hintergrundbild und einem Array aus ARlebniss-IDs, die diesem ARlebnispfad zugehörig sind.
Ein ARlebnis besteht ebenfalls aus einer ID und einem Titel. Jedes Event hat entweder den Typ "GPS" oder "Marker". Marker Events haben zusätzlich das Attribut "file", welches auf das Pattern-File des jeweiligen Markers weist. Jedes Event besteht aus einem Objekt "media". Hier sind abspielbare Inhalte wie "audio" oder "video", aber auch "image" und die Art des zu rendernden Meshes festgehalten. Ist kein Mesh angegeben, aber sind andere Attribute ("video" oder "image") präsent wird standardmässig eine Plane gerendert. Ein "mesh" Attribut "custom" weist auf eine GLTF Model hin, wessen Pfad unter "file" gespeichert wird. Das optionale Attribut "animate" spielt die Animation des GLTF Models nur ab, wenn dieses auf TRUE gesetzt ist.
Zusätzlich kann jedes Element, unabhängig vom "media" Objekt, ein Objekt "information" enthalten, wo Information zu dem ARlebnis drin stehen, die auch vorher angesehen werden können. Dieses Objekt kann Texte, Bilder und Videos enthalten.

### Hinzufügen von ARlebnissen
Um ein ARlebnis hinzuzufügen muss dies in das Array "events" der store.json manuell hinzugefügt werden. Ein Beispiel mit allen möglichen keys kann hier geshen werden.
```
{
  id: string;
  title: string;
  type: string;
  file?: string;
  media: {
    mesh?: "cube" | "custom";
    audio?: string;
    video?: string;
    file?: string;
    animate?: boolean;
  };
  information: {
    text?: string;
    audio?: string;
    video?: string;
  };
}
```
### Hinzufügen von ARlebnispfaden
Genaus wie ARlebnisse können ganze ARlebnispfade hinzugefügt werden. Dazu einfach das unten stehende Objekt anpassen und in das Array ```paths``` im ```store.json``` kopieren.
```
{
id: string;
  title: string;
  background: string;
  events: string[];
}
```

## Bugs
Hier werden stichpunktartig alle erkannten Bugs der Demoanwendung aufgelistet
- Da der Browser kein automatisches Abspielen von Video- oder Audioquellen zulässt, muss ein solche ARlebnis aktiv vom Anwender gestartet werden. 
- Es ist (noch) kein automatisches Pausieren der abspielbaren Inhalte sobald das Mesh aus dem Sichtfeld der Kamera verschwindet möglich.
- Aufgrund der Ungenauigkeit des GPS sind Location Based Events anscheinend auch auf 500 Meter sichtbar. Ab einem Kilometer waren die Events nicht während des Testens nicht mehr sichtbar.
- Wie auch in den Learnings zu [Marker Based](https://github.com/mi-classroom/mi-web-technologien-beiboot-ss2023-acvm007/wiki/Learnings-w%C3%A4hrend-der-Basisimplementierung-(Issues-1-und-3)#marker-based-tracking) festgehalten, ist die Genauigkeit der Marker stark von den Lichtverhältnissen der Umgebung abhängig. Auch die Entfernung zum Marker spielt eine große Rolle.
- Vorallem beim Wechseln von ARlebnispfaden und dem Starten neuer ARlebnisse ist häufiger das komplette Neuladen erforderlich um die Kamera wieder zu sehen, da bei einigen Wechseln zwar das ARlebnis rendert, aber die Kamera schwarz bleibt. In diesem Fall sollte auf die Liste der ARLebnisse zurückgegangen werden und neu geladen werden. Aufgrund der Ladezeiten beitet es sich aber an, bei schwarzer Kamera erstmal einige Sekunden zu warten, da vorallem bei den GLTF Models die Initialisierung etwas länger dauern kann.
- Generell besteht noch Nachbesserungsbedarf in Sachen UX (korrekte Anzeige wann das ARlebniss komplett initialisiert ist, anzeigen von Progressbars beim Laden von GLTF Models). Auch Errorhandling kann verbessert werden, da dem User ausser Location Errors keine Fehler angezeigt werden.
Zum Debugging während der Entwicklung wurde ERUDA verwendet. Es wurde sich aber dazu entschieden ERUDA aus der Production Version herauszuhalten, um das UX nicht zu stören.
- Im Chrome Browser auf Android spielt das Intro Video in seltenen Fällen nicht ab. Der Rest der Anwendung kann aber problemlos verwendet werden.
- Die Applikation ist nur im Chrome Browser nutzbar, da Firefox, zumindest auf dem Testgerät, keine Location des Anweders zieht.
