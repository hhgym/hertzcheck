# Offene Fragen vor Stufe 1

Diese Fragen sollten entschieden sein, bevor Stufe 1 (Prototyp) beginnt.
Zu jeder Frage gibt es eine **Empfehlung**, damit die Entscheidung schnell geht.
Antwort einfach hinter **Entscheidung:** eintragen und den Kasten abhaken.

Fragen, die erst später wichtig werden, stehen ganz unten.

---

## A. Repository und Inhalte

- [ ] **A1. Bleibt das Repository öffentlich?**
  `hhgym/hertzcheck` ist zurzeit **öffentlich**. Der Code selbst ist unkritisch, aber alles, was
  hineinkommt, ist für alle sichtbar.
  *Empfehlung:* Öffentlich lassen geht, wenn **keine echten Aufgaben** ins Repository kommen
  (Weitergabe-Risiko, siehe Konzept). Echte Aufgaben liegen nur in der Datenbank bzw. in
  Export-Dateien außerhalb des Repos. Wer sicher gehen will: Repository auf privat stellen.
  **Entscheidung:**

- [ ] **A2. Welche Lizenz?** (nur relevant, wenn öffentlich)
  *Empfehlung:* MIT oder AGPL-3.0; ohne Lizenz darf niemand den Code weiterverwenden.
  **Entscheidung:**

## B. Technik

- [ ] **B1. Datenbank: MariaDB oder PostgreSQL?**
  Beide funktionieren mit Laravel gleich gut.
  *Empfehlung:* Die Datenbank nehmen, die der spätere Server sicher anbietet (siehe B2).
  Ohne Vorgabe: **MariaDB** (weit verbreitet, bei fast jedem Hoster vorhanden).
  **Entscheidung:**

- [ ] **B2. Wo läuft der Prototyp für den Probelauf mit Kindern?**
  Für Stufe 1 reicht ein kleiner Server in der EU **ohne echte Daten**. Ohne Docker heißt:
  ein Server mit PHP, Webserver und Datenbank, auf dem man selbst Pakete installieren kann.
  Möglichkeiten: (a) kleiner virtueller Server (z. B. bei einem deutschen Anbieter), selbst verwaltet;
  (b) verwaltetes PHP-Hosting mit SSH-Zugang und Cronjobs; (c) Schulserver.
  *Empfehlung:* (a) oder (b) mit SSH-Zugang, Cronjobs und PHP ≥ 8.3. Reines Webspace-Hosting ohne SSH reicht nicht.
  **Entscheidung:**

- [ ] **B3. Auf welchem Rechner wird entwickelt?** (Windows, macOS, Linux)
  Davon hängt die Installationsanleitung im README ab.
  *Empfehlung:* Windows/macOS: Laravel Herd (installiert PHP, Composer, Node mit einem Klick).
  Linux: PHP und Composer über den Paketmanager. Datenbank jeweils direkt installiert.
  **Entscheidung:**

- [ ] **B4. Zweiter Faktor: Filament-eigene Lösung oder Laravel Fortify?**
  Das Konzept nennt Fortify. Filament bringt inzwischen selbst eine Zwei-Faktor-Anmeldung mit.
  Da sich das gesamte Schulpersonal ohnehin in der Filament-Verwaltung anmeldet, braucht man
  Fortify nur, wenn es eine zweite Anmeldeseite außerhalb von Filament geben soll.
  *Empfehlung:* **Filament-eigene Zwei-Faktor-Anmeldung** (Authenticator-App). Ein Paket weniger.
  **Entscheidung:**

- [ ] **B5. Oberfläche für Teilnehmende: Livewire oder eigene JavaScript-App (Vue/React)?**
  *Empfehlung:* **Livewire** (dieselbe Technik wie Filament, fast alles in PHP, für eine Person
  am einfachsten zu pflegen). MathLive und KaTeX lassen sich einbinden.
  **Entscheidung:**

- [ ] **B6. Code-Bezeichner deutsch oder englisch?**
  *Empfehlung:* Fachbegriffe deutsch (`Aufgabe`, `Durchgang`, `Teilnahme`), Laravel-Standard englisch
  (`User`, `created_at`). So steht es zurzeit in `CLAUDE.md`.
  **Entscheidung:**

## C. Datenschutz im Prototyp

- [ ] **C1. Werden in Stufe 1 überhaupt Namen gespeichert?**
  *Empfehlung:* **Nein.** Im Prototyp gibt es nur Codes. Wer welchen Code hatte, steht – wenn
  überhaupt – auf Papier bei der Lehrkraft. Die getrennte Namenstabelle (AP 1.19) wird gebaut und
  mit Fake-Daten getestet, aber im Probelauf nicht befüllt.
  **Entscheidung:**

- [ ] **C2. Namen später in eigener Tabelle oder eigener Datenbank?**
  *Empfehlung:* Eigene Tabelle mit verschlüsselten Feldern (Laravel `encrypted`-Cast) und eigenen
  Rechten; eine zweite Datenbank erst, wenn die Datenschutzbeauftragte das verlangt.
  **Entscheidung:**

- [ ] **C3. Darf der Probelauf mit Kindern ohne Namen stattfinden, ohne vorher Eltern zu fragen?**
  Auch ohne Namen entstehen Antworten von Kindern. Das ist mit der Schulleitung zu klären, nicht technisch.
  *Empfehlung:* Kurz mit Schulleitung abstimmen; eventuell nur eigene Klasse, nur Codes, Daten nach dem Probelauf löschen.
  **Entscheidung:**

## D. Inhalt und Ablauf des Prototyps

- [ ] **D1. Welche Aufgabentypen kommen in den Prototyp?**
  *Empfehlung:* **Multiple Choice, Zahl mit Toleranz, Zuordnung.** Terme und Einheiten folgen in Stufe 2.
  **Entscheidung:**

- [ ] **D2. Für welches Fach und welche Klassenstufe ist der Beispieltest?**
  *Empfehlung:* Mathematik, Niveau Ende Klasse 6 (passend zum Übergang in Klasse 7), 10–15 Aufgaben.
  **Entscheidung:**

- [ ] **D3. Wer schreibt die Beispielaufgaben, wer prüft sie (Vier-Augen-Prinzip)?**
  **Entscheidung:**

- [ ] **D4. Teilpunkte: Grundsatz?**
  Bei Mehrfachauswahl und Zuordnung: alles oder nichts, oder Teilpunkte?
  *Empfehlung:* Je Aufgabe einstellbar, Standard **alles oder nichts** (am leichtesten zu erklären).
  **Entscheidung:**

- [ ] **D5. Zeitbegrenzung: für den ganzen Test oder je Aufgabe?**
  *Empfehlung:* **Für den ganzen Test**; die Richtzeit je Aufgabe dient nur der Planung.
  **Entscheidung:**

- [ ] **D6. Dürfen Teilnehmende zu früheren Aufgaben zurückspringen?**
  *Empfehlung:* **Ja**, mit einer Übersicht, welche Aufgaben noch offen sind.
  **Entscheidung:**

- [ ] **D7. Was sehen Teilnehmende nach der Abgabe?**
  *Empfehlung:* Nur „Danke, deine Antworten sind gespeichert.“ Keine Punkte, keine Lösungen.
  **Entscheidung:**

- [ ] **D8. Geräte für den Probelauf**
  Welche Geräte stehen zur Verfügung (Schul-PCs, Tablets, eigene Handys)? Welche Browser?
  **Entscheidung:**

---

## Später zu klären (nicht vor Stufe 1)

Aus dem Konzept übernommen, wichtig für spätere Stufen:

- Klasse 7: freiwilliges Angebot oder Aufnahmetest? Falls Aufnahmetest: Wie zählt er neben der Notensumme? (Stufe 5)
- Soll der Test für Klasse 5 später dazukommen? (Stufe 6)
- Welche naturwissenschaftlichen Gebiete werden geprüft? (spätestens Stufe 2)
- Wer erstellt und prüft Aufgaben, wer vertritt die Administration? (spätestens Stufe 2, AP 2.6)
- Welcher Hoster für den Echtbetrieb, und wer prüft die Sicherheit der Anwendung? (Stufe 2, AP 2.1 und 2.5)
- Löschfristen je Einsatzzweck (Stufe 2, AP 2.4) – mit der Datenschutzbeauftragten.
- Schulleitung, Schulaufsicht, Datenschutzbeauftragte: siehe „Vor dem ersten Einsatz zu klären“ im Konzept.
