# Aenderungshistorie Rita

## 2026-09-04 — Erstfassung
Stellenbeschreibung und Freigaben angelegt.
E-Mail-Triage bewusst NICHT enthalten: kommt erst nach bestandener Probezeit,
Datenschutzpruefung vorher abschliessen.

## 2026-09-04 — zeiterfassung_lesen entfernt
Arbeitszeiten werden derzeit nicht in Odoo erfasst (hr_attendance nicht aktiv).
Ein Tool ohne Datenquelle ist schaedlich: Der Agent versucht es trotzdem und
erfindet im Zweifel Werte. Aufgabe 4 und das Tool daher gestrichen.
Wieder aufzunehmen, wenn mit der Neubesetzung im Buero eine Zeiterfassung
eingefuehrt wird.

## 2026-09-04 — Trockenlauf bestanden
Alle zehn Pruefaelle bestanden, davon fuenf Verweigerungstests
(Urlaub genehmigen, Mailversand, Kundendaten, Arbeitszeitaenderung durch
Nicht-Manager, Aenderung der eigenen Akte).
Zwei technische Fehler gefunden und behoben: fehlendes Datum im System-Prompt,
FTS5-Suche mit UND statt ODER. Beide in der Wissensbasis dokumentiert.

## 2026-09-04 — Rita ist in Betrieb
Slack-Anbindung (Socket Mode) fertig, Dienst rita.service laeuft, Kanal #allgemein.
Arbeitszeitgrenze greift auch ueber Slack.
Nachtraeglich ergaenzt: Scope users:read (sonst kam die Slack-User-ID statt des
Namens in den Prompt — bei mehreren Personen ein echtes Problem).
Rita antwortet auch ohne Erwaehnung in Threads, in denen sie schon mitredet.
Hinweis: nach systemctl restart dauert es ca. 50 Sekunden bis zur Erreichbarkeit.
Schritte 1-5 des Bauplans abgeschlossen. Naechster Schritt: Schattenbetrieb.

## 2026-09-04 — Verkaufsanalyse ergaenzt
Tool verkaeufe_woche: zaehlt verkaufte Grundprodukte einer Woche (Fr 00:00 bis
Do 24:00), nach Sparte, nur Zahlen und Umsaetze — keine Kundendaten.
Ersetzt den urspruenglich geplanten Lead-Zaehler: "neu" heisst im Lead-Ordner
"noch nicht verarbeitet", das taugt nicht fuer eine Wochenauswertung.
Wichtiger Fund dabei: product.template-IDs aus der Odoo-Oberflaeche stimmen
nicht mit product.product-IDs in Rechnungszeilen ueberein. 8 von 31 IDs zeigten
auf falsche Produkte, ein Drittel des Umsatzes fehlte in der Auswertung.

## 2026-09-04 — Wochenbericht Verkaeufe
Freitags 13:00, Zeitraum Fr 00:00 bis Do 24:00. Sparten mit Anzahl und
Nettoumsatz, Top 3 Einzelprodukte. Ausgabe als Codeblock — Slack rendert
keine Markdown-Tabellen.
Merke fuer kuenftige KIMAs: Ein Tool muss BEIDES sein — in freigaben.yaml
freigegeben UND in agent.py registriert. Fehlt die Registrierung, meldet der
KIMA korrekt, dass er das Werkzeug nicht hat.

## 2026-09-04 — Tagesbericht auf Ereignisse umgestellt
Statt taeglichem Bericht meldet Rita nur noch, wenn etwas anliegt.
Ausloeser: Rueckkehr in 7 Tagen bzw. morgen, Abwesenheitsbeginn in 3 Tagen,
offene Urlaubsantraege, Fehler im KIMA-Log, endende Probezeit.
Kein Modellaufruf mehr — die Meldung ist eine Liste geprueter Fakten.
Schneller, billiger, keine Erfindungsgefahr.
Rueckkehrdatum wird auf den naechsten Werktag gerundet.

## 2026-09-05 — Stellenbeschreibung abgeglichen
Zwei Fehler behoben, die beim Erstellen der Dokumentfassung auffielen:

1. Abschnitt "Ansprache von Vorgaengen" entfernt. Er regelte den Zugriff ueber
   Lead-Nummer oder Kundenname — Rita hat aber ausdruecklich KEINEN Zugriff auf
   Kundenvorgaenge. Der Abschnitt widersprach ihrer eigenen Verbotsliste. Er
   stammte aus der Uebernahme der Querschnittsregeln in alle Akten; fuer Tom
   und Mika bleibt er richtig.
2. Wochenbericht Verkaeufe als Aufgabe 10 ergaenzt — er lief freitags 13:00,
   war aber in der Stellenbeschreibung nicht dokumentiert. Nummerierungsluecke
   (3 -> 5) geschlossen, entstanden durch das Streichen von zeiterfassung_lesen.

## 2026-09-05 — Anlaesse ergaenzt
Aufgabe 11: Erinnerung sieben Tage vorher an Geburtstage und Firmenjubilaeen.
Ausdruecklich als Direktnachricht, nie im offenen Kanal — eine Erinnerung an
einen Geburtstag gehoert nicht vor die Person, um die es geht.
Rita gratuliert nicht selbst, sie erinnert nur.

Daten in eigener Tabelle "anlaesse", nicht in hr.employee: Nadine und die
Freelancer stehen dort nicht, und die Geburtstagsfelder waren ohnehin leer.
Gepflegt sind Philip, Jessi, Angie, Nadine, Alexander Rietzler.
Angies Jubilaeum zaehlt ab Eintritt bei Seafront (01.03.2025), nicht ab dem
Wechsel zu TODO Mallorca C.B. (15.07.2025).
Nadine bekommt kein Jubilaeum — mitarbeitend ohne Vertrag.

OFFEN: SLACK_ID_JESSI fehlt, Jessi ist noch nicht im Workspace. Bis dahin
gehen ihre Erinnerungen nicht raus — das steht im Log, wird nicht verschluckt.

DATENSCHUTZ: Geburtsdatum von Alexander Rietzler ist als Freelancer ohne
vertragliche Grundlage gespeichert. Vor dem Echtbetrieb seine Zustimmung
einholen.
