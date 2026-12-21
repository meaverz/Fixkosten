# Fixkosten

Behalte deine Fixkosten im Blick: Wann wird was abgebucht, was teilst du dir 50/50 mit jemandem, was zahlt die andere Person ganz, und wie viel muss jeden Monat aufs Konto, damit das ganze Jahr über derselbe Betrag reicht?

**Zur App: <https://meaverz.github.io/Fixkosten/>**

Die App läuft im Browser, auch offline, und lässt sich auf Handy und PC wie eine normale App installieren. Ein Konto brauchst du nicht. Alle Daten bleiben auf deinem Gerät.

## Funktionen

- **Übersicht**
  - *Monatlich überweisen*: Summe aller Abbuchungen des Jahres geteilt durch 12. Mit diesem gleichbleibenden Betrag pro Monat sind alle Fixkosten des Jahres gedeckt, auch jährliche oder vierteljährliche.
  - *Anteil pro Person*: Die Hauptperson trägt ihre eigenen Fixkosten plus 50 % der geteilten, die zweite Person 50 % der geteilten plus alle Posten, die sie zu 100 % übernimmt.
  - *Startpuffer*: Fallen teure Posten früh im Jahr an (z. B. die Kfz-Versicherung im Januar), ist am Anfang noch nicht genug angespart. Die App rechnet aus, wie viel am 1. Januar auf dem Konto liegen muss, damit es nie ins Minus rutscht, und wie sich der Puffer auf beide Personen verteilt.
  - *Dauerauftrag*: Ein Klick auf den Monatsbetrag einer Person öffnet ein kleines Fenster, in dem du den aktuellen Dauerauftrag einträgst. Unter dem Betrag steht dann, ob der Dauerauftrag passt, zu niedrig oder höher als nötig ist.
  - *Ende Dezember*: Die Monatsrate ist so berechnet, dass am Jahresende genau der Startpuffer für den Januar des Folgejahres auf dem Konto liegt. Ändern sich die Kosten im nächsten Jahr (neuer Vertrag, Erhöhung), wird der Unterschied schon im laufenden Jahr als *Pufferanpassung* mit angespart, bei sinkenden Kosten entsprechend weniger.
  - Diagramm der Abbuchungen je Monat mit der Monatsrate als Linie, die nächsten Abbuchungen und der Monatsverlauf des Kontos.
  - Mit den Pfeilen wechselst du das Jahr.
- **Fixkosten**: Alle Posten mit Name, Kategorie, Betrag, Intervall (monatlich, alle 2 Monate, vierteljährlich, alle 4 Monate, halbjährlich, jährlich), Datum der ersten Abbuchung und optionalem Enddatum.
  - *Vertrag hat ein Enddatum*: Erst mit diesem Haken erscheinen das Enddatum und das Feld *Schlussrate*. Nach dem Enddatum wird nichts mehr abgebucht. Ist die letzte Abbuchung anders hoch (z. B. die Schlussrate eines Kredits), ersetzt die Schlussrate den Betrag dieser letzten Abbuchung.
  - *Wer zahlt?*: Hauptperson allein, 50/50 geteilt oder die zweite Person zu 100 %.
- **Betragsänderung** (Knopf auf der Seite *Fixkosten*): Ein bestehender Vertrag bekommt ab einem Datum dauerhaft einen neuen Betrag, z. B. bei einer Beitragserhöhung. Der alte Betrag bleibt für frühere Abbuchungen erhalten.
  - Gilt die Änderung rückwirkend oder schon für das laufende Jahr, war die Monatsrate bisher zu niedrig. Die App rechnet aus, wie viel bis heute fehlt (Differenz der Jahreskosten ÷ 12 × bereits überwiesene Monate), und fragt, wie das ausgeglichen werden soll: als **einmalige Sonderzahlung** an einem Datum, **aufgeteilt auf X Monate** ab einem gewählten Monat oder gar nicht.
  - Der Ausgleich wird nach dem Vertrag auf die Personen verteilt und erscheint in der Übersicht des jeweiligen Jahres zusätzlich zur Monatsrate.
  - Offene Änderungen stehen in der Liste *Betragsänderungen* und lassen sich dort samt Ausgleich wieder löschen.
  - Zum 1. Januar des Folgejahres wird eine Änderung automatisch in den *Betrag* des Vertrags übernommen und verschwindet aus der Liste. Bei Verträgen mit Monatsbeträgen ändern sich diese um dieselbe Differenz. Der alte Betrag bleibt im Hintergrund gespeichert, damit Vorjahre weiter richtig gerechnet werden. Ein noch laufender Ausgleich bleibt in der Liste, bis er abgeschlossen ist.
  - *Betrag variiert je Monat*: Für jeden Monat mit Abbuchung lässt sich ein eigener Betrag eintragen, z. B. ein höherer Heizkostenabschlag im Winter. Leere Monate nutzen den Standardbetrag.
- **Kalender**: Alle Abbuchungen eines Monats nach Tag sortiert, mit Summe und Anteil pro Person.
- **Einstellungen**: Namen der beiden Personen, Rundung der Monatsrate (Cent, volle Euro, 5 € oder 10 €), Sicherung herunterladen und einspielen.

## So wird gerechnet

1. Für das gewählte Jahr wird jede Abbuchung jedes Postens im richtigen Monat erfasst. Der Monat der ersten Abbuchung legt zusammen mit dem Intervall fest, in welchen Monaten abgebucht wird. Beginn und Ende werden berücksichtigt.
2. Anteil zweite Person = (geteilte Jahreskosten ÷ 2 + ihre eigenen Jahreskosten) ÷ 12, aufgerundet.
3. Anteil Hauptperson = (eigene Jahreskosten + geteilte ÷ 2) ÷ 12, aufgerundet.
4. Startpuffer je Person = tiefster Kontostand im Jahresverlauf, wenn ein Zwölftel der Jahreskosten jeweils zum Monatsanfang eingeht.
5. Pufferanpassung je Person = (Startpuffer des Folgejahres minus Startpuffer dieses Jahres) ÷ 12. Sie kommt auf den Anteil der Person drauf oder wird abgezogen, aber nie so weit, dass das Konto im Jahr ins Minus rutscht.
6. Monatsrate = beide Anteile zusammen. Am 31. Dezember steht damit genau der Startpuffer für das Folgejahr auf dem Konto.

## Daten sichern

Die Daten liegen im Speicher des Browsers. Unter *Einstellungen → Sicherung herunterladen* bekommst du eine JSON-Datei, die du auf einem anderen Gerät wieder einspielen kannst.

## Als App installieren

- **iPhone/iPad (Safari)**: Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome)**: **⋮** → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.
- **PC/Mac (Chrome oder Edge)**: Installieren-Symbol rechts in der Adressleiste.
