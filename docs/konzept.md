# Konzept: Online-Eignungstest Mathematik und Naturwissenschaften

Dec 11, 2026 · @Marcel

Empfohlen wird eine eigene Webanwendung auf einem Server in der EU, die nach festen Regeln auswertet und die Entscheidung immer bei Lehrkräften lässt. KI-Vorschläge kommen erst später und zunächst nur bei Tests ohne Aufnahmewirkung.

## Ziele und Rahmen

Die rechtliche Grundlage unterscheidet sich je nach Einsatzzweck deutlich.

| Einsatz | Stand heute | Folge für das Tool |
| --- | --- | --- |
| Aufnahme Klasse 7 | Laut [Schulwebsite](https://hhgym.de/anmeldung-schuelerinnen/) kein Test, Auswahlkriterien in Überarbeitung. Die [AufnahmeVO-SbP, § 7](https://schulgesetz-berlin.de/aufnahmevo-sbp/gesamtansicht.php) erlaubt einen eigenen Test (mindestens 50 % der Punkte). | Vor Einsatz Beschluss und Verfahren klären |
| Quereinstieg | Notenvoraussetzungen und ein mathematisch-naturwissenschaftliches Gespräch | Test als Vorbereitung des Gesprächs |
| Beratung, Kurszuordnung | Keine Aufnahmeentscheidung | Guter Einstieg zum Erproben |

Für Klasse 7 wird die Einführung eines Tests überlegt, möglicherweise zunächst als freiwilliges Angebot. Ein freiwilliger Test ohne Einfluss auf die Aufnahme kann auch zu Hause stattfinden. Datenschutz und Einwilligung der Eltern bleiben nötig.

- **Ablauf:** beaufsichtigt in der Schule oder zu Hause zu frei gewählter Zeit.
- **Aufnahmerelevante Tests nur beaufsichtigt:** Zu Hause sind Identität und Hilfsmittel nicht prüfbar. Die Verordnung sieht einen Online-Nachweis nur bei besonderen Umständen und per Videoübertragung vor (§ 2 Abs. 7).
- **Umfang:** höchstens etwa 1000 Teilnehmende pro Jahr.
- **Klasse 5:** Dort gibt es bereits einen [Eignungstest](https://hhgym.de/anmeldung-schuelerinnen/) (nächster Termin 16.02.2027). Er ist hier nicht eingeplant, wäre aber ein möglicher späterer Einsatz.

## Rollen und Abläufe

| Rolle | Darf |
| --- | --- |
| Administration | Konten, Rechte, Löschfristen, Sicherungen |
| Testleitung (Fachbereich) | Tests zusammenstellen, freigeben, Durchgänge planen |
| Lehrkraft | Aufgaben anlegen, zugewiesene Antworten korrigieren |
| Schulleitung | Ergebnisse und Ranglisten einsehen, Entscheidungen festhalten |
| Teilnehmende | Test bearbeiten |
| Erziehungsberechtigte | Anmelden, einwilligen, Rückmeldung erhalten |

Alle Personen aus der Schule melden sich mit eigenem Konto und zweitem Faktor an.

**Zugang für Teilnehmende**

- **In der Schule:** persönlicher Einmalcode. Die Zuordnung zum Namen liegt getrennt vom Test.
- **Zu Hause:** Online-Registrierung durch die Eltern mit E-Mail-Bestätigung und Einwilligung, danach ein Code.

**Ablauf eines Durchgangs**

1. Test zusammenstellen und von einer zweiten Lehrkraft prüfen lassen.
2. Codes erzeugen, Nachteilsausgleich je Code hinterlegen.
3. Test durchführen. Antworten werden laufend zwischengespeichert.
4. Automatisch auswerten, offene Aufgaben korrigieren.
5. Ergebnisse prüfen, freigeben und Rückmeldungen versenden.
6. Daten nach Fristablauf löschen.

**Nachteilsausgleich und Geräte:** Zeitverlängerung, größere Schrift, hoher Kontrast und Tastaturbedienung. Die Oberfläche läuft auf PC, Tablet und Handy. Zeichenaufgaben werden für Handys eigens geprüft oder dort ausgeschlossen.

## Aufgabenpool und Testaufbau

Der Aufgabenpool ist das Herzstück: Jede Aufgabe wird einmal angelegt und in beliebigen Tests verwendet.

**Angaben je Aufgabe:** Fach, Klassenstufe, Themengebiet, Kompetenz, Schwierigkeit, Punkte, Richtzeit, Lösung, Bewertungsregel, Auswertungsart, Version. Formeln werden in LaTeX-Schreibweise erfasst.

| Aufgabentyp | Auswertung |
| --- | --- |
| Multiple Choice, Zuordnung | automatisch |
| Zahlen, Terme, Einheiten | automatisch, mit Toleranzen und Prüfung auf Äquivalenz |
| Interaktiv (Graphen, Ziehen, Simulation) | automatisch, Regel je Aufgabe |
| Begründung, Rechenweg (Text oder Foto) | Lehrkraft, wahlweise mit KI-Vorschlag |

Neue Aufgabentypen kommen als eigene Bausteine hinzu, ohne bestehende Tests zu ändern.

| Testaufbau | Geeignet für | Hinweis |
| --- | --- | --- |
| Von der Lehrkraft zusammengestellt, gleich für alle | Aufnahme | Beste Vergleichbarkeit |
| Zufallsauswahl nach Bauplan | zu Hause, mehrere Termine | Nur mit gleich schweren Varianten |
| Adaptiv | Beratung, Kurszuordnung | Anfangs in Stufen: Das Ergebnis eines Blocks bestimmt den nächsten |

Tests werden je Klassenstufe und Fach getrennt angelegt. Eine feinere Adaptivität braucht verlässliche Schwierigkeitswerte, also zuerst Daten aus mehreren Durchgängen.

## Auswertung und Ergebnisse

Geschlossene Aufgaben wertet das System sofort aus, offene Antworten bewertet oder bestätigt immer eine Lehrkraft.

> *Hinweis: Hier stand im Originaldokument das Diagramm „Auswertungsweg einer Antwort“. Kurzfassung: Antwort geht ein → geschlossene Aufgabe wird sofort nach Regel bewertet → offene oder unklare Antwort geht an die Lehrkraft (wahlweise mit Vorschlag eines Prüfbausteins) → Lehrkraft bestätigt oder bewertet.*

Korrekturhilfe: Antworten erscheinen ohne Namen, nach Aufgabe sortiert, mit Bewertungsraster und Textbausteinen. Die Auswertungsart wird je Aufgabe gewählt. Bei Grenzfällen kann eine Zweitkorrektur verlangt werden.

| Ergebnis | Inhalt |
| --- | --- |
| Rangliste | Punkte je Test, nur für Testleitung und Schulleitung |
| Kompetenzprofil | Stärken und Lücken je Themengebiet |
| Profilempfehlung | Passt das mathematisch-naturwissenschaftliche Profil? Nach offengelegten Schwellen, von einer Lehrkraft freigegeben |
| Rückmeldung an Familien | Verständlicher Bericht als PDF, ohne Rangplatz |
| Aufgabenstatistik | Schwierigkeit, Trennschärfe, Bearbeitungszeit |

Die Profilempfehlung nennt bei wenigen Aufgaben je Gebiet ihre Unsicherheit. Ein einzelner Test ersetzt weder Zeugnisse noch ein Gespräch.

**Prüfbausteine für Terme**

Jede Prüfmethode ist ein eigener Baustein. Reihenfolge und Einsatz werden je Test oder Aufgabe eingestellt.

1. **Zahlenvergleich in PHP:** immer verfügbar.
2. **SymPy-Dienst:** für Fälle, die der Zahlenvergleich nicht sicher entscheidet. Bei Ausfall wird die Prüfung nachgeholt.
3. **KI, abschaltbar:** nur für unklare Fälle, als Vorschlag mit Bestätigung durch eine Lehrkraft. Bei Aufnahmetests standardmäßig aus.
4. **Lehrkraft:** wenn kein Baustein sicher entscheidet.

Zu jeder Bewertung wird gespeichert, welcher Baustein sie vorgeschlagen und wer sie bestätigt hat. Der SymPy-Dienst läuft abgeschottet auf demselben oder einem anderen Server. Er erhält nur Terme und Prüfregel, filtert Eingaben streng und hat ein Zeitlimit.

## Datenschutz und Recht

KI-Bewertung bei Aufnahmen ist der rechtlich anspruchsvollste Teil. Die folgenden Punkte sind eine fachliche Einschätzung, keine Rechtsberatung.

**Grundsätze für das Tool**

- Nur notwendige Daten erheben, Namen und Antworten getrennt speichern.
- Server in der EU, Vertrag zur Auftragsverarbeitung (Art. 28 DSGVO).
- Keine rein automatisierte Aufnahmeentscheidung (Art. 22 DSGVO).
- Informationsschreiben an Eltern, feste Löschfristen, Protokoll aller Bewertungsänderungen.
- Keine Kameraüberwachung, keine Trackingdienste.

**Zusätzlich bei KI-Auswertung**

- Nur pseudonymisierte Antworten übertragen. Fotos vorher auf Namen prüfen.
- Anbieter ohne Training mit den Daten, vertraglich zugesichert, möglichst mit Verarbeitung in der EU.
- Die Lehrkraft sieht Antwort, Raster und Vorschlag und kann frei abweichen.

**EU-KI-Verordnung:** KI zur Zulassung oder Leistungsbewertung gilt in der Regel als [Hochrisiko-System](https://aiadopt.eu/en/insights/eu-ai-act-education). Die Pflichten dafür greifen ab dem 2. Dezember 2027. Wer ein solches System selbst entwickelt und einsetzt, trägt voraussichtlich auch die Anbieterpflichten. Das ist vor einem KI-Einsatz zu prüfen. Eine Auswertung nach fest programmierten Regeln fällt nach dieser Einschätzung nicht darunter.

**Vor dem ersten Einsatz zu klären**

- [ ] Schulleitung: Zweck, Verfahren und nötige Beschlüsse
- [ ] Schulaufsicht: Zulässigkeit und Genehmigung eines Aufnahmetests
- [ ] Regionale Datenschutzbeauftragte: Rechtsgrundlage für Daten von Bewerbern, Datenschutz-Folgenabschätzung, Löschfristen

## Technik: Varianten und Empfehlung

Empfohlen wird eine eigene Webanwendung, getrennt von der Schulwebsite. Ausschlaggebend sind die Bedienung und die einfachere Weiterentwicklung.

| Variante | Vorteile | Nachteile |
| --- | --- | --- |
| **Eigene Webanwendung** | Bedienung passend für Kinder, freie Weiterentwicklung bei Aufgabentypen, Adaptivität und Berichten | Höchster Aufwand, Sicherheit und Pflege hängen an einer Person |
| Eigene Moodle-Instanz | Aufgabenpool, Rollen, Zufallstests und Korrektur vorhanden, [STACK](https://elearning.hwr-berlin.de/stack/) prüft Terme | Umständliche Bedienung, Erweiterungen an Moodle gebunden |
| Lernraum Berlin | Kein eigener Betrieb | Externe können per Einladungslink [keine Tests bearbeiten](https://docs.infra.run/de/moodle/faq/faqlernraum/) |
| WordPress-Plugin | Bekannte Umgebung | Testlogik selbst zu bauen, Bewerberdaten auf der öffentlichen Website |

**Aufbau der Empfehlung**

- **Server:** PHP mit Laravel. Anmeldung mit zweitem Faktor über Fortify, Rollen über das Paket laravel-permission, Verwaltungsoberfläche mit Filament. Datenbank MariaDB oder PostgreSQL.
- **Formeln:** KaTeX zur Anzeige, MathLive zur Eingabe auch auf Tablet und Handy.
- **Terme und Einheiten:** zunächst Vergleich durch Einsetzen vieler Zahlenwerte und eine eigene Einheitentabelle. Die geforderte Form (z. B. vollständig gekürzt) wird getrennt geprüft. Weitere Prüfbausteine stehen unter Auswertung und Ergebnisse.
- **Interaktive Aufgaben:** JSXGraph. Jeder Aufgabentyp ist ein eigener Baustein mit Anzeige, Eingabe und Bewertungsregel.
- **Betrieb:** in Containern, damit ein späterer Umzug auf einen Schulserver einfach bleibt.
  > *Nachtrag 11.12.2026 (Entscheidung Marcel): Die Laravel-App läuft **nicht** in Docker, sondern direkt auf dem Server. Nur der zusätzliche Python-Prüfdienst (SymPy) läuft in einem Container.*

Anmeldung, Rechte und Datenschutz müssen vor dem Einsatz mit echten Daten von einer zweiten Person geprüft werden. Für beaufsichtigte Tests können die Schulgeräte zusätzlich in einem abgesicherten Prüfungsbrowser laufen.

## Umsetzung in Stufen

Die Stufen haben keine Termine. Jede beginnt erst, wenn die vorige erprobt ist.

1. **Prototyp:** Aufgabenpool und Testdurchführung mit wenigen Aufgabentypen, von Kindern auf PC, Tablet und Handy erprobt.
2. **Pilot ohne Folgen:** eigene Klassen, Beratung oder Kurszuordnung, nur regelbasierte Auswertung.
3. **Berichte:** Kompetenzprofil, Empfehlung, Elternbericht, Aufgabenstatistik.
4. **Zugang von zu Hause:** Elternregistrierung und Zufallstests.
5. **Aufnahmeeinsatz:** erst nach Klärung der rechtlichen Punkte und mit Ersatzverfahren auf Papier.
6. **Erweiterungen:** KI-Vorschläge, feinere Adaptivität, weitere Aufgabentypen.

| Risiko | Gegenmaßnahme |
| --- | --- |
| Aufgaben werden weitergegeben | Varianten, Pool erneuern, Aufnahme nur beaufsichtigt |
| Anfechtung einer Entscheidung | Feste Bewertungsregeln, Protokoll, Einsichtsmöglichkeit |
| Ausfall während des Tests | Zwischenspeichern, Lasttest, Papierfassung |
| Wissen liegt bei einer Person | Dokumentation, zweite Person mit Administrationszugang |
| Test misst Vorwissen oder Lesetempo statt Eignung | Aufgaben im Kollegium prüfen, Statistik auswerten |

**Offene Punkte**

- [ ] Klasse 7: freiwilliges Angebot oder Aufnahmetest? Falls Aufnahmetest: Wie zählt er neben der Notensumme?
- [ ] Soll der Test für Klasse 5 später dazukommen?
- [ ] Welche naturwissenschaftlichen Gebiete werden geprüft?
- [ ] Wer erstellt und prüft Aufgaben, wer vertritt die Administration?
- [ ] Welcher Hoster, und wer prüft die Sicherheit der Anwendung?

## Quellen

- [AufnahmeVO-SbP, Gesamtansicht](https://schulgesetz-berlin.de/aufnahmevo-sbp/gesamtansicht.php)
- [Heinrich-Hertz-Gymnasium: Anmeldung](https://hhgym.de/anmeldung-schuelerinnen/)
- [AI Act in Education (aiadopt.eu)](https://aiadopt.eu/en/insights/eu-ai-act-education)
- [infra.run: FAQ Lernraum](https://docs.infra.run/de/moodle/faq/faqlernraum/)
- [HWR Berlin: STACK](https://elearning.hwr-berlin.de/stack/)
