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
