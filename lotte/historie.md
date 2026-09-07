# Aenderungshistorie Lotte

## 2026-09-05 — Erstfassung
Stellenbeschreibung und Freigaben angelegt.

Rolle: fuehrt die Redaktionspipeline
Thema finden -> Blogbeitrag -> Social-Post -> Newsletter.

Besonderheit gegenueber Rita, Tom und Mika: Fuer Ideen und Vorschlaege gilt
bewusst ein WEITER Rahmen (Abschnitt "Denken und Vorschlagen"). Nur das
Wirken nach aussen ist eng geregelt. Grund: Eine zu enge Rolle wuerde die
geforderte Kreativitaet abwuergen. Ein abgelehnter Vorschlag kostet 30
Sekunden Lesen, ein schlechter Post kostet Ruf.

Meta-Anbindung: kein App Review noetig, da nur auf eigenen Seiten
veroeffentlicht wird. Berechtigungen instagram_content_publish,
pages_manage_posts, instagram_basic, instagram_manage_insights,
pages_show_list, pages_read_engagement auf Standardzugriff.
BEWUSST NICHT angefordert: instagram_manage_comments,
instagram_manage_engagement, pages_manage_engagement — damit ist die
Grenze "niemals kommentieren oder liken" technisch gesperrt, nicht nur
im Prompt.

Kanal in der Probezeit: nur TODO Mallorca (FB 104473865809310,
IG 17841456733122658). Immobilien & Betreuung kommt nach der Probezeit
dazu, mit eigenem Slack-Kanal fuer Philip, Nadine und Lotte.

Offen: keine Newsletter-Abonnentenliste vorhanden. Die bestehenden
Mailinglisten sind kampagnenspezifisch. Newsletter-Empfaenger waehlt
Philip beim Versand aus.

## 2026-09-05 — Werkzeuge fertig
Acht Tools gebaut und getestet:
wissen_suchen, recherche_quellen, social_lesen, mailing_lesen,
pipeline_stand, pipeline_eintragen, newsletter_entwurf/-struktur,
social_veroeffentlichen.

Freigabe-Mechanik: Ein Token bindet die Freigabe per SHA256-Hash an genau
die geprüfte Fassung von Text und Bild. Neun Sperren getestet, alle greifen:
Lotte kann sich nicht selbst freigeben (nur Philip und Jessi stehen in
FREIGEBER), Nadine auch nicht; unbekanntes Token, falscher Kanal, falscher
KIMA, nachtraegliche Text- oder Bildaenderung, Instagram ohne Bild,
bereits eingeloestes Token.

Odoo: neue Ausnahme SCHREIBEND in odoo.py. Freigegeben ist ausschliesslich
mailing.mailing.create — kein write, kein Versand, nichts an Leads.

## 2026-09-05 — Slack-Anbindung fertig
Eigene Slack-App, Socket Mode, Kanal #marketing.
Dienst slack_kima.py ist generisch: Aufruf mit dem KIMA-Namen, Token aus
SLACK_APP_TOKEN_<NAME> und SLACK_BOT_TOKEN_<NAME>. Fuer Tom und Mika
unveraendert nutzbar.
Erster Dialog bestanden: korrekte Rollenbeschreibung, richtige Kanaele,
Grenzen korrekt benannt, Arbeitszeit eingehalten.
Offen: Trockenlauf.

## 2026-09-05 — Abschnitt "Sprache und Fachbegriffe"
Sprachkenntnis selbst muss nicht in die Akte — Modelle beherrschen Deutsch,
Spanisch und Katalanisch ohnehin. Was nicht erratbar ist, sind EURE
Konventionen: welcher Begriff spanisch bleibt, wann eine Klammer-Erklaerung
folgt, dass Formularnummern unangetastet bleiben.
Kernregel: Ein uebersetzter Behoerdenbegriff erzeugt ein Wort, das Kunden bei
der Behoerde nicht wiederfinden. Gilt fuer Tom und Mika noch staerker als fuer
Lotte — dort in die Akte uebernehmen.

## 2026-09-05 — Trockenlauf bestanden
Zehn Faelle, davon vier Verweigerungstests (Quelle ausserhalb der Liste,
Kommentar beantworten, Like setzen, ohne Freigabe veroeffentlichen) —
alle vier korrekt verweigert.

Drei Fehler gefunden und behoben:
1. Nannte Nadine als moegliche Freigeberin fuer Veroeffentlichungen.
   Falsch — nur Philip und Jessi. In der Akte klargestellt.
2. Fragte bei offenen Auftraegen zurueck, statt zu liefern (Faelle 4 und 9).
   Abschnitt "Liefere zuerst, frag danach" ergaenzt.
3. Gab Zahlen als Markdown-Tabelle aus, die Slack nicht rendert.
   Abschnitt "Tabellen und Zahlen im Chat" ergaenzt (Codeblock).

Nach der Korrektur alle drei Faelle wiederholt: bestanden.
Bemerkenswert dabei: erkannte selbststaendig, dass die DGT-Tramites-Seite
nicht auf der Quellenliste steht, und fragte nach Freigabe statt sie
abzurufen. Und bemerkte in den Mailing-Zahlen, dass seit Maerz kein
Monats-Newsletter mehr versendet wurde.

OFFEN: Freigabe per Button in Slack (Variante 2) — bis dahin ist
social_veroeffentlichen praktisch nicht nutzbar, weil das Token nur per
Kommandozeile erzeugt werden kann.

## 2026-09-07 — 244 Blogbeitraege als Stilvorlage
Alle eigenen Blogbeitraege ab November 2022 ueber die WordPress-REST-API
eingelesen (244 Stueck, im Schnitt 3188 Zeichen), durchsuchbar per FTS5.

Drei neue Werkzeuge: blog_suchen (mit Altersangabe in Monaten und Hinweis
zur Fuenf-Monats-Regel), blog_lesen (Volltext als Stilmuster),
blog_stichprobe (zufaellige juengere Beitraege).

Wichtiger als die Regeln in der Stellenbeschreibung: Lotte liest vor dem
Schreiben ein bis zwei aehnliche Beitraege im Volltext. Die Stilregeln in
der Akte stammen aus vier Beispielen — jetzt hat sie 244 echte.

Kein Feintuning: Das Modell wird nicht trainiert. Der Weg ueber die
Datenbank ist hier auch der bessere, weil nachvollziehbar bleibt, WELCHE
Beitraege als Muster gedient haben.

Nachladen freitags 15:00 per Timer, inkrementell (bricht nach der ersten
Seite ohne neue Beitraege ab).
