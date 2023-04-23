## Status
Superseded by [ADR 5](https://github.com/mi-classroom/mi-web-technologien-beiboot-ss2023-acvm007/wiki/ADR-5%3A-Implementierung-von-WebAR-mittels-WebXR/_edit)

## Kontext
Für das Projekt gilt es eine Lösung mittels WebAR zu implementieren. Entsprechend muss eine Library eingesetzt werden, die dies ermöglicht.

## Optionen
Es gibt zwei Optionen zur Implementierung von WebAR
1. AR.js
2. WebXR

## Entscheidung
Es wurde sich für AR.js entschieden, da diese Library Marker based Tracking in einer stabildeen Version unterstützt.

## Konsequenzen
Durch das Nutzen von AR.js muss das Endgerät WebGL und WebRTC unterstützen. Ältere Geräte werden also nicht unterstütz. Ausserdem funktioniert AR.js, zumindest das Marker Based TTracking, nicht unbedingt im mobilen Firefox, weshalb auf Chrome zurückgegriffen werden muss.