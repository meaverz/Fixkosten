# Fixkosten

Behalte deine Fixkosten im Blick: Wann wird was abgebucht, was teilst du dir 50/50 mit jemandem, was zahlt die andere Person ganz, und wie viel muss jeden Monat aufs Konto, damit immer derselbe Betrag reicht?

**Zur App: <https://meaverz.github.io/Fixkosten/>**

Die App läuft im Browser, auch offline, und lässt sich auf Handy und PC wie eine normale App installieren. Ein Konto brauchst du nicht. Alle Daten bleiben auf deinem Gerät.

## Funktionen

- **Übersicht**
  - *Monatlich überweisen*: Ein Betrag, der sofort neu berechnet wird, sobald sich etwas ändert. Er enthält nur, was wirklich nötig ist: monatliche Verträge mit ihrem aktuellen Betrag, alle anderen anteilig bis zur nächsten Abbuchung (z. B. 1/12 der Jahresversicherung). Auf dem Fixkostenkonto bleibt so nichts übrig außer der Aufrundung.
  - Ändert sich die Rate in den nächsten zwölf Monaten (Erhöhung tritt in Kraft, Vertrag läuft aus), steht darunter, ab wann und auf welchen Betrag.
  - *Anteil pro Person*: Die Hauptperson trägt ihre eigenen Fixkosten plus 50 % der geteilten, die zweite Person 50 % der geteilten plus alle Posten, die sie zu 100 % übernimmt.
  - *Dauerauftrag*: Ein Klick auf den Monatsbetrag einer Person öffnet ein kleines Fenster, in dem du den aktuellen Dauerauftrag einträgst. Unter dem Betrag steht dann, ob der Dauerauftrag passt, zu niedrig oder höher als nötig ist.
  - *Rücklage*: Was zu Beginn des aktuellen Monats schon für kommende Abbuchungen angespart sein sollte, aufgeschlüsselt nach Vertrag.
  - Diagramm der Abbuchungen der nächsten zwölf Monate und der voraussichtliche Kontoverlauf mit der Rate je Monat.
  - Auswertung: wer zahlt was (nur ich, geteilt, nur Partner/in), Fixkosten nach Kategorie (aus dem Kategoriefeld) und die größten Posten, jeweils als monatlicher Anteil an der Rate. Beim Überfahren oder Antippen zeigen die Balken Details.
- **Fixkosten**: Alle Posten mit Name, Kategorie, Betrag, Intervall (monatlich, alle 2 Monate, vierteljährlich, alle 4 Monate, halbjährlich, jährlich), Datum der ersten Abbuchung und optionalem Enddatum.
  - *Vertrag hat ein Enddatum*: Erst mit diesem Haken erscheinen das Enddatum und das Feld *Schlussrate*. Nach dem Enddatum wird nichts mehr abgebucht. Ist die letzte Abbuchung anders hoch (z. B. die Schlussrate eines Kredits), ersetzt die Schlussrate den Betrag dieser letzten Abbuchung.
  - *Wer zahlt?*: Hauptperson allein, 50/50 geteilt oder die zweite Person zu 100 %.
- **Betragsänderung** (Knopf auf der Seite *Fixkosten*): Ein bestehender Vertrag bekommt ab einem Datum dauerhaft einen neuen Betrag, z. B. bei einer Beitragserhöhung. Der alte Betrag bleibt für frühere Abbuchungen erhalten.
  - Gilt die Änderung rückwirkend oder für eine Abbuchung, für die schon angespart wird, fehlt Geld auf dem Konto: bereits höher abgebuchte Beträge seit dem Gültigkeitsdatum plus die Rücklage, die nach dem neuen Betrag schon da sein müsste. Die App rechnet das aus und fragt, wie das ausgeglichen werden soll: als **einmalige Sonderzahlung** an einem Datum, **aufgeteilt auf X Monate** ab einem gewählten Monat oder gar nicht.
  - Der Ausgleich wird nach dem Vertrag auf die Personen verteilt und erscheint in der Übersicht zusätzlich zur Monatsrate, solange er läuft.
  - Offene Änderungen stehen in der Liste *Betragsänderungen* und lassen sich dort samt Ausgleich wieder löschen.
  - Zum 1. Januar des Folgejahres wird eine Änderung automatisch in den *Betrag* des Vertrags übernommen und verschwindet aus der Liste. Bei Verträgen mit Monatsbeträgen ändern sich diese um dieselbe Differenz. Der alte Betrag bleibt im Hintergrund gespeichert, damit Vorjahre weiter richtig gerechnet werden. Ein noch laufender Ausgleich bleibt in der Liste, bis er abgeschlossen ist.
  - *Betrag variiert je Monat*: Für jeden Monat mit Abbuchung lässt sich ein eigener Betrag eintragen, z. B. ein höherer Heizkostenabschlag im Winter. Leere Monate nutzen den Standardbetrag.
- **Kalender**: Alle Abbuchungen eines Monats nach Tag sortiert, mit Summe und Anteil pro Person.
- **Einstellungen**: Namen der beiden Personen, Rundung der Monatsrate (Cent, volle Euro, 5 € oder 10 €), Sicherung herunterladen und einspielen.

## So wird gerechnet

Die App rechnet nach dem Rücklagenprinzip, für jeden Vertrag einzeln:

1. **Monatliche Verträge** gehen mit dem Betrag des laufenden Monats in die Rate ein. Eine Erhöhung wirkt ab dem Monat, ab dem sie gilt, und nach der letzten Rate fällt der Vertrag weg.
2. **Verträge mit längerem Intervall** werden gleichmäßig auf die Monate bis zur nächsten Abbuchung verteilt: jährlich 1/12, vierteljährlich 1/3 usw. Gilt für die nächste Abbuchung ein neuer Betrag, wird ab sofort mit diesem angespart.
3. **Neu angelegte Verträge**, deren erste Abbuchung näher liegt als ein volles Intervall, werden auf die verbleibenden Monate verteilt.
4. **Schlussraten**, die höher sind als die normale Rate, werden über die zwölf Monate davor angespart. Niedrigere Schlussraten senken die Rate erst in ihrem Monat.
5. **Schwankende Monatsbeträge** (z. B. Heizkosten) werden über die nächsten zwölf Monate geglättet.
6. Die Anteile werden je Person zusammengezählt und aufgerundet.

Folgt man der Rate, liegt auf dem Konto immer genau die Rücklage für die anstehenden Abbuchungen plus die Aufrundung.

## Daten sichern und abgleichen

- **OneDrive**: Unter *Einstellungen → OneDrive-Synchronisierung* mit deinem Microsoft-Konto verbinden. Die Daten werden dann automatisch in deinem OneDrive gespeichert (`Apps/Fixkosten/fixkosten.json`) und zwischen deinen Geräten abgeglichen, auch nach Offline-Zeiten. Ändern zwei Geräte gleichzeitig, gewinnt je Vertrag die neuere Änderung. Liegen auf einem Gerät beim ersten Verbinden schon eigene Daten, fragt die App, ob die Daten aus OneDrive übernommen oder beide zusammengeführt werden sollen. Oben in der Kopfzeile steht, wann zuletzt abgeglichen wurde.
- **Ohne OneDrive**: Die Daten liegen im Speicher des Browsers. Unter *Einstellungen → Sicherung herunterladen* bekommst du eine JSON-Datei, die du auf einem anderen Gerät wieder einspielen kannst.

## Als App installieren

- **iPhone/iPad (Safari)**: Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome)**: **⋮** → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.
- **PC/Mac (Chrome oder Edge)**: Installieren-Symbol rechts in der Adressleiste.
