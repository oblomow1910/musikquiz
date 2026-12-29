# Chronic Nostalgia Quizabend

Ein Musikquiz für den Browser. Ein Bildschirm spielt die Songs, alle raten am eigenen Handy: Jahr, Interpret und Titel. Ohne App, ohne Konto.

## So wird gespielt

1. Die Seite am Laptop oder Fernseher öffnen und auf „Spiel leiten“ klicken.
2. Die Gäste scannen den QR-Code, geben ihren Namen ein und setzen mit bis zu zwei Jahren (1960 bis 2025) ihren Schwerpunkt. Songs bis drei Jahre davor und danach laufen dann häufiger.
3. Der Song läuft 30 Sekunden über den großen Bildschirm, alle tippen ihre Antworten ein.
4. „Auflösen“ klicken, Punkte ansehen, weiter mit „Nächster Song“. Am Ende gibt es eine Rangliste.

Jahr, Interpret und Titel bringen je einen Punkt. Tippfehler sind egal. Wertet das Spiel etwas falsch, tippt die Spielleitung die Antwort in der Auflösung an.

**Modus „Nur Jahr“:** In den Einstellungen unter „Spielmodus“ wählbar. Es laufen seltener gespielte Songs aus einer eigenen Liste, getippt wird nur das Jahr. Voreingestellt zählen bis zu zwei Jahre daneben noch, das lässt sich ändern.

Vor dem Start einstellbar: Spielmodus, Anzahl der Songs, Zeit pro Song, Toleranz beim Jahr, Schwerpunkte und Jahrzehnte.

Schwerpunkte: „Stark“ nimmt 70 % der Songs aus den Schwerpunkten, „Leicht“ 40 %. Alle Personen kommen reihum dran, der Rest kommt aus der ganzen Liste.

## Veröffentlichen

Das ganze Spiel steckt in `index.html`. Es braucht nur einen Ort für statische Webseiten mit https, zum Beispiel GitHub Pages: **Settings → Pages → Deploy from a branch → `main`, `/ (root)`**. Der QR-Code übernimmt die Adresse automatisch.

## Technik

- **Musik:** 30-Sekunden-Hörproben von Apple, abgespielt auf dem Gerät der Spielleitung. Hier liegen nur Titel, Jahre und Verweise, keine Musikdateien. Die Songs gehören ihren Rechteinhabern.
- **Verbindung:** Bildschirm und Handys tauschen verschlüsselte Nachrichten über öffentliche MQTT-Server aus. Einen eigenen Server gibt man mit `?broker=wss://adresse/mqtt` an.
- **Songs:** 703 Titel und 205 seltener gespielte für „Nur Jahr“, direkt in `index.html` in der Liste `SONGS`. Die Jahreszahlen können vereinzelt Fehler enthalten.

Gedacht für private Spieleabende.

## Herkunft und Lizenz

Aufgebaut auf „Chronic Nostalgia: Millennial Trauma Edition“ von Julia Breyer (MIT-Lizenz). Von dort stammen die Gestaltung, der Grundstock an Songs und Teile des Codes. Neu sind der Quizablauf, die Anmeldung per Handy, die Punkte, die Schwerpunkte und viele weitere Songs.

Alle Lizenztexte, auch die der Schriften und Bibliotheken, stehen in `LIZENZEN.txt`.
