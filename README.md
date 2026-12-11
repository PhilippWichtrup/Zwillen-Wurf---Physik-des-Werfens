# Zwillen-Wurf: Physik des Werfens

Ein Klassenspiel zum waagerechten, senkrechten und schiefen Wurf.

- **Teamspiel:** Bis zu 8 Teams schießen mit einer Zwille Steine in Eimer. Wer alle Eimer trifft, schießt im Finale einen Ballon senkrecht ab.
- **iPad-Steuerung:** Am PC auf „iPads anmelden“ klicken, QR-Code scannen, Teamnamen eintragen, auf dem iPad zielen und schießen.
- **Wissenschaftsmodus:** Flugweite in Abhängigkeit vom Abschusswinkel (35° bis 55°), vom Boden oder aus 2 m Höhe, mit Diagramm.

Das ganze Spiel steckt in `index.html` und läuft im Browser, ohne Installation.
Die iPads verbinden sich direkt mit dem PC (WebRTC über PeerJS). Gespeichert wird nur der Teamname auf dem jeweiligen Gerät.

Bibliotheken: qrcode-generator 1.4.4 (MIT, Kazuhiko Arase), PeerJS 1.5.4 (MIT).
