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
