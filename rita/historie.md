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
