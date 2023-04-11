## Status
Accepted

## Kontext
Eine Anforderung des Projekts ist es, dass die Anwendung vorwiegend auf einem Smartphone genutzt werden soll. Aus diesem Grund gilt es abzuwägen, wie genau die Applikation zu implementieren ist, um einerseits auf dem Smartphone nutzbar zu sein, aber auch auf dem Desktop.

## Optionen
Es kamen mehrere Implementierungsansätze zum Einsatz.
1. Die Implementierung als Native App mithilfe von [NativeScript](https://nativescript.org)
2. Die Implementierung als reine Web-App
3. Die Implementierung als Progressive Web-App (PWA)

## Entscheidung
Um beide Plattformen (Smartphone und Desktop) zu bedienen, wurde sich für die Implementierung einer PWA entschieden. PWAs könne gnaz normal im Browser aufgerufen werden und funktionieren dann wie eine normale Web-App. PWAs können aber auch installiert werden und ermöglichen so auch eine Nutzung im Offline Betrieb.

## Konsequenzen
Durch die Implementierung als PWA entstehen technische Herausforderungen, die in den folgenden ADRs abgewägt und gelöst werden.