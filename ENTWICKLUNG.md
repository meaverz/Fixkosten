# Hinweise für die Pflege der App

## Veröffentlichung

Die App wird über GitHub Pages aus dem Branch `main`, Ordner `/ (root)` ausgeliefert (*Settings → Pages*).

## Updates

Bei jeder Änderung an den Dateien in `sw.js` die Zeile `const VERSION = 'fixkosten-vN'` hochzählen. Sonst laden installierte Apps die neue Version nicht.

## Daten

Alles liegt im `localStorage` unter dem Schlüssel `fixkosten-v1`.

## OneDrive-Synchronisierung

Die App nutzt dieselbe App-Registrierung in Microsoft Entra wie ShiftLedger (portal.azure.com → App-Registrierungen → `ShiftLedger`). Die Client-ID steht in `index.html` unter `const OD_CLIENT`. Sie ist kein Geheimnis.

- Dort muss unter *Authentifizierung* bei der Plattform *Single-Page-Webanwendung (SPA)* zusätzlich die Umleitungs-URI `https://meaverz.github.io/Fixkosten/` eingetragen sein (genau so, mit großem F und Schrägstrich am Ende).
- Berechtigung: `Files.ReadWrite.AppFolder`. Die Daten liegen deshalb im App-Ordner der Registrierung: `OneDrive/Apps/ShiftLedger/fixkosten.json`.
- Abgleich: Jeder Vertrag und jeder Ausgleich trägt einen Zeitstempel `u`, Löschungen stehen in `del`. Beim Abgleich gewinnt je Eintrag der neuere Stand.

Soll Fixkosten einen eigenen Ordner bekommen, eine eigene App-Registrierung `Fixkosten` mit denselben Einstellungen anlegen und deren Client-ID in `OD_CLIENT` eintragen.
