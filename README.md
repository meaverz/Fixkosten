# Fixkosten

Behalte deine Fixkosten im Blick: Wann wird was abgebucht, was teilst du dir 50/50 mit jemandem, was zahlt die andere Person ganz, und wie viel muss jeden Monat aufs Konto, damit immer derselbe Betrag reicht?

**Zur App: <https://meaverz.github.io/Fixkosten/>**

Die App läuft im Browser, auch offline, und lässt sich auf Handy und PC wie eine normale App installieren. Ein Konto brauchst du nicht. Alle Daten bleiben auf deinem Gerät.

## Funktionen

- **Übersicht**
  - *Monatlich überweisen*: Ein Betrag für die absehbare Zukunft, ohne Trennung nach Jahren. Er reicht für alle Abbuchungen bis Dezember des Folgejahres, auch jährliche oder vierteljährliche, und wird bei jeder Änderung sofort neu berechnet.
  - *Anteil pro Person*: Die Hauptperson trägt ihre eigenen Fixkosten plus 50 % der geteilten, die zweite Person 50 % der geteilten plus alle Posten, die sie zu 100 % übernimmt. Die *Rücklagenanpassung* zeigt, was über den Durchschnitt hinaus angespart wird, damit teure Monate und kommende Erhöhungen gedeckt sind.
  - *Dauerauftrag*: Ein Klick auf den Monatsbetrag einer Person öffnet ein kleines Fenster, in dem du den aktuellen Dauerauftrag einträgst. Unter dem Betrag steht dann, ob der Dauerauftrag passt, zu niedrig oder höher als nötig ist.
  - *Rücklage*: So viel sollte zu Beginn des aktuellen Monats auf dem Konto sein, damit es nie ins Minus rutscht, z. B. weil die Kfz-Versicherung im Januar fällig wird.
  - Diagramm der Abbuchungen bis Dezember des Folgejahres mit der Monatsrate als Linie und der voraussichtliche Kontoverlauf.
- **Fixkosten**: Alle Posten mit Name, Kategorie, Betrag, Intervall (monatlich, alle 2 Monate, vierteljährlich, alle 4 Monate, halbjährlich, jährlich), Datum der ersten Abbuchung und optionalem Enddatum.
  - *Vertrag hat ein Enddatum*: Erst mit diesem Haken erscheinen das Enddatum und das Feld *Schlussrate*. Nach dem Enddatum wird nichts mehr abgebucht. Ist die letzte Abbuchung anders hoch (z. B. die Schlussrate eines Kredits), ersetzt die Schlussrate den Betrag dieser letzten Abbuchung.
  - *Wer zahlt?*: Hauptperson allein, 50/50 geteilt oder die zweite Person zu 100 %.
- **Betragsänderung** (Knopf auf der Seite *Fixkosten*): Ein bestehender Vertrag bekommt ab einem Datum dauerhaft einen neuen Betrag, z. B. bei einer Beitragserhöhung. Der alte Betrag bleibt für frühere Abbuchungen erhalten.
  - Gilt die Änderung rückwirkend oder schon für das laufende Jahr, war die Monatsrate bisher zu niedrig. Die App rechnet aus, wie viel bis heute fehlt (Differenz der Jahreskosten ÷ 12 × bereits überwiesene Monate), und fragt, wie das ausgeglichen werden soll: als **einmalige Sonderzahlung** an einem Datum, **aufgeteilt auf X Monate** ab einem gewählten Monat oder gar nicht.
  - Der Ausgleich wird nach dem Vertrag auf die Personen verteilt und erscheint in der Übersicht zusätzlich zur Monatsrate, solange er läuft.
  - Offene Änderungen stehen in der Liste *Betragsänderungen* und lassen sich dort samt Ausgleich wieder löschen.
  - Zum 1. Januar des Folgejahres wird eine Änderung automatisch in den *Betrag* des Vertrags übernommen und verschwindet aus der Liste. Bei Verträgen mit Monatsbeträgen ändern sich diese um dieselbe Differenz. Der alte Betrag bleibt im Hintergrund gespeichert, damit Vorjahre weiter richtig gerechnet werden. Ein noch laufender Ausgleich bleibt in der Liste, bis er abgeschlossen ist.
  - *Betrag variiert je Monat*: Für jeden Monat mit Abbuchung lässt sich ein eigener Betrag eintragen, z. B. ein höherer Heizkostenabschlag im Winter. Leere Monate nutzen den Standardbetrag.
- **Kalender**: Alle Abbuchungen eines Monats nach Tag sortiert, mit Summe und Anteil pro Person.
- **Einstellungen**: Namen der beiden Personen, Rundung der Monatsrate (Cent, volle Euro, 5 € oder 10 €), Sicherung herunterladen und einspielen.

## So wird gerechnet

1. Jede Abbuchung jedes Postens wird im richtigen Monat erfasst. Der Monat der ersten Abbuchung legt zusammen mit dem Intervall fest, in welchen Monaten abgebucht wird. Beginn, Ende, Schlussrate, Monatsbeträge und Betragsänderungen werden berücksichtigt.
2. Intern wird für das laufende und das folgende Kalenderjahr je Person eine Rate berechnet: Jahreskosten ÷ 12, plus die Veränderung des Puffers, den der Januar des jeweils nächsten Jahres braucht. Das Konto geht dabei nie ins Minus.
3. Angezeigt wird je Person der höhere der beiden Werte. Damit reicht ein und derselbe Betrag sicher für beide Jahre. Steigen die Kosten im nächsten Jahr, wird schon jetzt mehr angespart. Was dadurch zusätzlich zusammenkommt, bleibt als Polster auf dem Konto.
4. Verträge, die auslaufen (Enddatum, Kündigung, letzte Kreditrate), senken die Rate nicht im Voraus: Für die Berechnung laufen sie mit ihrem normalen Betrag weiter, eine Schlussrate zählt in ihrem Monat. Erst ab dem Monat nach der letzten Abbuchung fallen sie heraus und die Rate sinkt. Die Übersicht zeigt an, ab wann das voraussichtlich passiert.
5. Monatsrate = beide Anteile zusammen, je Person aufgerundet.

## Daten sichern

Die Daten liegen im Speicher des Browsers. Unter *Einstellungen → Sicherung herunterladen* bekommst du eine JSON-Datei, die du auf einem anderen Gerät wieder einspielen kannst.

## Als App installieren

- **iPhone/iPad (Safari)**: Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome)**: **⋮** → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.
- **PC/Mac (Chrome oder Edge)**: Installieren-Symbol rechts in der Adressleiste.
