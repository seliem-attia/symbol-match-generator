# Symbol Match Generator

Erstellt aus deinen eigenen Bildern ein druckfertiges Kartenspiel zum Ausdrucken: 31 runde Karten mit je 6 Symbolen, und **zwei beliebige Karten haben immer genau ein Symbol gemeinsam**. Wer es zuerst findet, gewinnt die Runde. Ideal für Kinder, mit Fotos von Familie, Haustieren oder Lieblingsfiguren.

Das Prinzip kennt man aus Spielen wie Dobble oder Spot It!. Dieses Projekt ist davon unabhängig und steht in keiner Verbindung zu den Herstellern; es enthält keine Original-Grafiken.

## So geht's

1. `index.html` herunterladen und im Browser öffnen (keine Installation nötig).
2. Bilder hineinziehen oder per Klick auswählen. Mindestens 6, für ein vollständiges Spiel 31 verschiedene.
3. Auf **Karten generieren** klicken. Heraus kommt ein PDF im A4-Format mit 6 Karten pro Seite.
4. Ausdrucken, ausschneiden, spielen.

Deine Bilder werden nirgends hochgeladen: alles läuft lokal im Browser. Nur die Schrift (Google Fonts) und die PDF-Bibliothek [jsPDF](https://github.com/parallax/jsPDF) werden aus dem Netz geladen.

## Wie es funktioniert

Die Karten entsprechen den Geraden einer endlichen projektiven Ebene der Ordnung 5: 31 Punkte (Symbole), 31 Geraden (Karten), jede Gerade enthält 6 Punkte, und zwei Geraden schneiden sich in genau einem Punkt. Daraus folgt, dass jedes Kartenpaar genau ein gemeinsames Symbol hat.

Auf jeder Karte wird ein großes Symbol in die Mitte gesetzt, die übrigen fünf werden zufällig gedreht und in der Größe variiert um die Mitte verteilt, mit Kollisionsprüfung untereinander und zum Kartenrand.

## Lizenz

[MIT](LICENSE)
