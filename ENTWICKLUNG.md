# Hinweise für die Pflege der App

## Veröffentlichung

Die App wird über GitHub Pages aus dem Branch `main`, Ordner `/ (root)` ausgeliefert (*Settings → Pages*).

## Updates

Bei jeder Änderung an den Dateien in `sw.js` die Zeile `const VERSION = 'fixkosten-vN'` hochzählen. Sonst laden installierte Apps die neue Version nicht.

## Daten

Alles liegt im `localStorage` unter dem Schlüssel `fixkosten-v1`.

## OneDrive-Synchronisierung

Die Synchronisierung nutzt eine eigene App-Registrierung in Microsoft Entra (portal.azure.com → App-Registrierungen → `Fixkosten`):

- Kontotypen: Organisationsverzeichnisse und persönliche Microsoft-Konten
- Umleitungs-URI: Plattform *Single-Page-Webanwendung (SPA)*, `https://meaverz.github.io/Fixkosten/` (genau so, mit großem F und Schrägstrich am Ende)
- Die Client-ID steht in `index.html` unter `const OD_CLIENT`. Sie ist kein Geheimnis.
- Berechtigung: `Files.ReadWrite.AppFolder`. Die Daten liegen deshalb im App-Ordner der Registrierung: `OneDrive/Apps/Fixkosten/fixkosten.json`. Der Ordner heißt nach dem Namen der Registrierung.
- Abgleich: Jeder Vertrag und jeder Ausgleich trägt einen Zeitstempel `u`, Löschungen stehen in `del`. Beim Abgleich gewinnt je Eintrag der neuere Stand.

Ändert sich die Adresse der App, muss die Umleitungs-URI in der App-Registrierung angepasst werden.
