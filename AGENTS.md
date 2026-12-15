# Hinweise für KI-Agenten (Codex, Claude Code und andere)

Dieses Repo ist **Tippgemeinschaften 6aus49 und Eurojackpot**, live unter https://lotto.stephan-kleikamp.de und https://eurojackpot.stephan-kleikamp.de.

Lies zuerst `README.md` (und `CLAUDE.md`, falls vorhanden). Diese Datei nennt die Regeln, die für alle Projekte des Betreibers gelten. Sie gehen allgemeinen Gewohnheiten vor.

## Wie Änderungen live gehen

- Der Server (Coolify) baut **automatisch aus dem Branch `coolify`**. Jeder Push und jeder Merge dorthin ist nach wenigen Minuten live, ohne weitere Prüfung.
- **Achtung:** Der Standard-Branch des Repos ist die ältere PHP-Fassung für Strato (mit GitHub Pages). Die Node-App für diesen Server liegt nur in `coolify`; ein Push dorthin deployt beide Instanzen (lotto und eurojackpot).
- Arbeite in einem eigenen Branch und öffne einen **Pull Request gegen `coolify`**. Nicht direkt auf `coolify` pushen. Der Betreiber merged selbst.
- Schlägt der Docker-Build fehl, bleibt die alte Version online, und der Fehler fällt niemandem auf. Vor dem Pull Request deshalb die vorhandenen Tests ausführen (siehe README, meist `npm test`) und wenn möglich `docker build .` prüfen.
- Der Betreiber arbeitet parallel mit Claude Code an einer Kopie dieses Repos auf dem Server. Halte Änderungen klein, zusammenhängend und gut beschrieben.

## Datenschutz (verbindlich)

Die zentrale Datenschutzerklärung https://stephan-kleikamp.de/datenschutz.html (Quelle: `datenschutz.html` im Repo `StephanKleikamp/startseite`) gilt für diese App. Sie sagt zu: **keine Zugriffsprotokolle, keine unnötigen Cookies, kein Tracking durch Dritte.** Abschnitt **16** (`https://stephan-kleikamp.de/datenschutz.html#tippgemeinschaft`) beschreibt genau, welche Daten diese App verarbeitet.

- **Keine externen Quellen:** keine CDNs, keine Google Fonts, keine fremden Skripte, Schriften, Bilder, Videos, Karten- oder Analysedienste, keine Werbung. Bibliotheken, Schriften und Medien werden über npm gebündelt oder liegen im Repo und kommen vom eigenen Server.
- **Keine neue Datenverarbeitung ohne Freigabe:** Formulare, Konten, Cookies, neue `localStorage`-, `sessionStorage`- oder IndexedDB-Schlüssel, Server-Logs mit Personenbezug, Speicherung auf dem Server, KI-APIs, Mailversand oder andere externe Dienste dürfen erst live gehen, wenn die Datenschutzerklärung vorher angepasst ist. Wenn eine Änderung so etwas braucht, **schreibe das ausdrücklich in den Pull Request** und ändere nichts still nebenbei.
- Keine IP-Adressen, User-Agents oder vollständigen Anfragen protokollieren oder speichern. In `nginx.conf` bleibt `access_log off;`.
- Den vorhandenen Statistik-Tag `<script defer src="https://stats.stephan-kleikamp.de/tracker.js" data-app="…" data-minimal>` nicht entfernen, nicht verändern und den Modus `data-minimal` beibehalten. Keine weiteren Tracker einbauen.
- Links auf Impressum (`https://stephan-kleikamp.de/#impressum`) und Datenschutz müssen erreichbar bleiben.
- Content-Security-Policy und Sicherheits-Header (in `nginx.conf` bzw. im Server) nicht lockern. Neue Quellen nur für den eigenen Server; `unsafe-eval` oder fremde Hosts nur mit Begründung im Pull Request.

## Sicherheit

- **Keine Geheimnisse ins Repo** (API-Schlüssel, Passwörter, Tokens, SMTP-Zugänge). Sie liegen als Umgebungsvariablen in Coolify. Beispielwerte nur als Platzhalter.
- Neue oder aktualisierte Abhängigkeiten mit `npm audit --omit=dev` prüfen. Keine ungeprüften Pakete mit wenigen Downloads.
- Eingaben auf dem Server prüfen und begrenzen. Prompts für KI-Dienste baut der Server, nicht der Browser.

## Weitere Regeln

- Keine fremden geschützten Inhalte übernehmen (Grafiken, Musik, Figuren, Spiel- oder Markennamen). Freie Assets nur mit passender Lizenz, und die Quelle wird genannt (z. B. auf einer Lizenzseite).
- Spiele: Spiellogik in festem Takt (z. B. 60 Schritte pro Sekunde) rechnen, nicht einmal pro `requestAnimationFrame`, sonst läuft sie auf 120-Hz-Bildschirmen doppelt so schnell.
- Oberfläche und Texte auf Deutsch, außer das Projekt ist schon anders angelegt.
- Bestehende Tests müssen grün bleiben. Neue Funktionen bekommen Tests, wo das Projekt welche hat.
