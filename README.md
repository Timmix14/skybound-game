# Skybound

Ein 3D-Browsergame mit schwebenden Inseln, Kristallshop und rollenden Gegnern.

## Endloslauf

Der Endloslauf startet standardmäßig. Die Figur rennt automatisch und die Strecke wird laufend erweitert. Die Distanz und dein Rekord stehen rechts unten.

In der Pause kannst du den Lauf beenden und die gesammelten Kristalle behalten. Verlierst du alle Herzen, werden die Kristalle der laufenden Runde wie bisher abgezogen.

Im Startmenü lässt sich zu den festen Inselpfaden wechseln.

Am Computer steuerst du im Endloslauf mit A und D oder den Pfeiltasten die Spur. Die Leertaste springt, S löst einen Spurt aus oder lässt die Figur schneller fallen.

## Lokal spielen

`index.html` in einem Browser mit WebGL öffnen. Es werden keine externen Bibliotheken benötigt.

## Steuerung

- WASD oder Pfeiltasten zum Bewegen
- Leertaste zum Springen
- Shift für den Spurt
- J für das Jetpack in der Luft
- B für den Kristallshop
- Escape für die Pause

Auf Touchgeräten erscheinen Bildschirmtasten.

## Handy mit Wischsteuerung

Auf Touchgeräten läuft die Figur im Wischmodus automatisch vorwärts.

- Links oder rechts wischen wechselt die Spur.
- Nach oben wischen oder antippen springt.
- Nach unten wischen löst einen Spurt aus oder lässt die Figur schneller fallen.
- Die Jet-Taste aktiviert eine gekaufte Jetpack-Ladung in der Luft.

Über die Pause oder das Startmenü lässt sich die Steuerung wechseln.

## Bearbeiten und veröffentlichen

Die gesamte Spielwelt, Grafik und Spiellogik stehen in `index.html`. Die Datei lässt sich im GitHub Editor oder einem lokalen Texteditor bearbeiten.

Für GitHub Pages im Repository unter Settings → Pages als Quelle „Deploy from a branch“ wählen, dann den Hauptbranch und `/ (root)`. Änderungen an `index.html` auf diesem Branch werden anschließend veröffentlicht.

Spielguthaben und Ausrüstung werden lokal im Browser gespeichert. Sie sind nicht zwischen Geräten synchronisiert.
