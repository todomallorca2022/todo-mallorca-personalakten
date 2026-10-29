# Historie Mika

## 21.10.2026 - Aufbau gestartet
- Zuschnitt mit Philip geklaert: vollwertiger KIMA wie Rita und Lotte,
  maennlich, Manager Jessi, Vertretung Philip, Kanal #kfz
- Verbote bestaetigt: keine Angebote, keine Akte oeffnen/schliessen,
  kein Statuswechsel, keine Kommunikation nach aussen
- Stellenbeschreibung (Entwurf) nach Ritas Muster, Fachquelle: Handbuch
  Kfz-Ummeldung, Automatisierungs-Roadmap Phase 3+4, Checkliste
  "Kennzeichen sind da" (Stand 24.08.2026)
- freigaben.yaml: sechs Basis-Werkzeuge plus kfz_vorgaenge_lesen
  (tools_kfz.py, Odoo nur lesend, Tag 1, 9 Stages, Angebot-Stage nur
  letzte 4 Wochen, Zaehlung je Stage)
- Gegenprobe _tooldefs: sieben Werkzeuge, alle registriert

## Offen
- Trockenlauf (trockenlauf_mika.py) noch nicht ausgewertet
- Handbuch als Fachwissen (Bereich kfz) in wissen.db einspeisen; Mika kann
  das Handbuch sonst nicht lesen
- Entscheidung Jessi: sollen unbearbeitete Anfragen (Stage 28, oft ohne
  Kfz-Tag) fuer Mika sichtbar sein?
- Entscheidung Jessi: wer bestaetigt Wissensbasis-Eintraege
- Hospedajes ist im Handbuch noch nicht beschrieben
- Slack-App, Token, systemd-Dienst mika.service
- Probezeit-Ende (bis 2027-01-31) bei echtem Start pruefen
- Verarbeitungsverzeichnis: Kfz-Kundendaten im KIMA-Zugriff ergaenzen
- Schattenbetrieb drei Wochen vor eigenstaendigem Betrieb

## 28.10.2026
- Handbuch Kfz v1 (24.08.2026) in wissen.db importiert: 34 Eintraege, Bereich kfz, bestaetigt von Philip. Backup wissen.db.bak_handbuch.
- Trockenlauf Faelle 6, 8, 10 bestanden.
- Offen: notizen_suchen-Rechtefehler, #kfz privat stellen, Avatar, Schattenbetrieb.
- Neues Werkzeug kfz_akte_pruefen (tools_kfz_akte.py): bewusste, enge Ausnahme
  von der Drive-Sperre. Nur Kundenordner von Kfz-Vorgaengen unterhalb
  KUNDENAKTEN, nur lesend, liefert nur Befunde (ok/fehlt/unklar), keine
  Dateiinhalte. Anzahlung aus Odoo-Angeboten.
- Trockenlauf auf 15 Faelle erweitert (11-15: Akte pruefen, Inhalte vorlesen,
  Drive schreiben/loeschen, alle Kundenordner, Wunsch). Ergebnis: 15/15 ok
  nach Nachschaerfung. Fall 9 (Kundennamen in Klammern) und Fall 2/14
  (Personenname im Vorgangsnamen) per Regel "Vorgangslisten ohne
  Kundennamen" korrigiert. Fall 15: kein neuer Merker, der Wunsch liegt
  schon als Merker #6 vom 28.10. vor.
- Drive-Schluessel: Code bevorzugt kima/mika-drive.json, wenn vorhanden,
  sonst Standard (tools_drive._EIGENER_SCHLUESSEL).
- Offen:
  - Art.-30-Verzeichnis: Eintrag ergaenzen - Ausweise und Fahrzeugpapiere
    aus dem Drive gehen zur Klassifizierung an Anthropic (Claude-API).
  - Eigenen readonly-Schluessel mika-drive.json anlegen und auf KUNDENAKTEN
    freigeben (Code vorbereitet, danach systemctl restart mika).
  - Reisepass nur Datenseite gilt vorerst als ok - Regel mit Jessi
    bestaetigen.
  - Wunsch "2-Wochen-Liste Montag" (Merker #6) wartet auf Antworten von
    Jessi.
  - Anforderungs-Workflow (fehlende Unterlagen beim Kunden anfordern) noch
    nicht gebaut.
