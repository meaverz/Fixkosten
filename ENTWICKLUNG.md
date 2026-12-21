# Hinweise für die Pflege der App

## Veröffentlichung

Die App wird über GitHub Pages aus dem Branch `main`, Ordner `/ (root)` ausgeliefert (*Settings → Pages*).

## Updates

Bei jeder Änderung an den Dateien in `sw.js` die Zeile `const VERSION = 'fixkosten-vN'` hochzählen. Sonst laden installierte Apps die neue Version nicht.

## Daten

Alles liegt im `localStorage` unter dem Schlüssel `fixkosten-v1`.
