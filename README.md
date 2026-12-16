# Projektdokumentation - GameNight-Generator

## Projektübersicht & Zugänge

| Angabe | Inhalt |
|---|---|
| Projekttitel | GameNight-Generator |
| Verfasser/in | Noah Büchler, BIS25b  |
| GitHub-Repository | https://github.com/buechno1/GameNight |
| Aktuelle App | https://gamenight-pt.netlify.app/ |
| Getestete Version | Commit [04b5708](https://github.com/buechno1/GameNight/tree/04b5708) (Stand der Usability-Tests vom 16.12.2026) |
| Testzugänge | Registrierung in der App frei möglich (Rolle «Mitglied»). Admin-Testkonto: wird bei der Abgabe auf Moodle mitgeteilt. |
| Figma / Referenz-Mockup | [Klickbarer Prototyp (Figma)](https://www.figma.com/proto/JeLStcsRg6aNcmxh1Jcre7/GameNight?node-id=4-508&starting-point-node-id=4%3A508) |
| Weitere Artefakte | [User Journey Map (Bild)](docs/user-journey-map.png), [Skizze vor den Kommentaren](docs/crazy8s-flow-vorher.jpg), [Skizze nach den Kommentaren](docs/skizze-nachher.jpg), Mockup-Screenshots: [Anmelden](docs/mockup-1-login.png), [Spielsuche](docs/mockup-2-spiele.png), [Zufallsvorschlag](docs/mockup-3-vorschlag.png), [Historie](docs/mockup-4-historie.png) |

## Inhaltsverzeichnis

[Projektübersicht & Zugänge](#projektübersicht--zugänge)

1. [Ausgangslage](#1-ausgangslage)
2. [Lösungsidee](#2-lösungsidee)
3. [Vorgehen & Artefakte](#3-vorgehen--artefakte)
    1. [Understand & Define](#31-understand--define)
    2. [Sketch](#32-sketch)
    3. [Decide](#33-decide)
    4. [Prototype](#34-prototype)
    5. [Validate](#35-validate)
4. [Erweiterungen](#4-erweiterungen)
5. [Projektorganisation](#5-projektorganisation)
6. [KI-Deklaration](#6-ki-deklaration)
7. [Anhang](#7-anhang)

## 1. Ausgangslage

Vor jedem Spieleabend steht man oft vor einer unübersichtlichen Auswahl an Brett- oder Videospielen. Welche Spiele passen zur Anzahl anwesender Personen, wie viel Zeit steht zur Verfügung und welches Genre ist erwünscht? Manuell wälzt man Regale oder durchsucht digitale Sammlungen, was zu langen Diskussionen oder frustrierenden Kompromissen führt. Im Nachhinein fehlt zudem oft eine verlässliche Historie darüber, wer welche Runde gewonnen hat oder welche Spiele oft auf den Tisch kommen.

- **Problem:** Die Spielauswahl vor dem Spieleabend dauert zu lange. Bestehende Plattformen wie BoardGameGeek sind überladen und eher Datenbanken als spontane Entscheidungshilfen. Ergebnisse und Erfahrungen vergangener Abende gehen verloren.
- **Ziele:**
  - In unter einer Minute ein passendes Spiel finden (Filter nach Spieleranzahl, Spieldauer und Genre, ergänzt durch einen Zufalls-Generator).
  - Spiele einfach erklärt abrufen (Anleitung in Schritten).
  - Gewinner, Bewertung und Notizen jeder Runde festhalten und als Statistik auswerten.
  - Die Spielesammlung vor unbefugten Änderungen schützen (Anmeldung mit Rollen).
- **Primäre Zielgruppe:** Brettspiel-Enthusiasten, Gamer und Freundesgruppen, die regelmässig (wöchentlich oder monatlich) Spieleabende veranstalten, sowie Gelegenheitsspielende und Hobbyspielende, die schnell eine Entscheidung brauchen. Der Einsatz erfolgt direkt vor dem Spieleabend, meist im Wohnzimmer am Smartphone, Tablet oder Laptop.
- **Weitere Stakeholder [Optional]:** Mitspielende (Familie, Enkel, Seniorentreff), die über die Anleitung ins Spiel finden.

## 2. Lösungsidee

Der **GameNight-Generator** ist eine Web-App, die aus einer Spielesammlung in der Datenbank in wenigen Schritten das passende Spiel für den Abend findet und die Ergebnisse festhält.

- **Kernfunktionalität:**
  1. **Suchen & Filtern:** Spieleranzahl, maximale Dauer, Genre und Stichwort. Die Trefferliste aktualisiert sich live. Alternativ schlägt der **Zufalls-Generator** ein passendes Spiel vor.
  2. **Spiel starten:** Aus der Detailansicht wird mit «Spiel starten: Ja/Nein» bestätigt, danach erscheint die **Anleitung in einfachen Schritten** (Vorbereitung, Ablauf, Spielende, Tipps).
  3. **Spiel beenden:** Gewinner wählen, bewerten (Super / Gut / Schlecht) und eine Notiz speichern.
  4. **Historie & Gewinner:** Rangliste der Gewinner, meistgespielte Spiele und Verlauf aller Runden mit Suchfeld.
  5. **Anmeldung mit Rollen:** Gäste können nur suchen. Mitglieder können zusätzlich Runden, Bewertungen und Notizen speichern. Nur **Administratoren** dürfen Spiele hinzufügen, bearbeiten und löschen. Die Registrierung ist in der App möglich.
- **Annahmen:** Eine Kombination aus harten Filtern und einem Zufallselement hilft der Gruppe, Entscheidungsträgheit zu überwinden. Eine kurze, schrittweise Anleitung reduziert den Erklärungsaufwand, besonders für Personen, die Regeln vergessen haben.
- **Abgrenzung:** Es erfolgt keine Anbindung an externe Spieldatenbanken (z. B. BoardGameGeek), keine Online-Mehrspielerfunktion und keine Verwaltung von Besitz oder Ausleihe der Spiele. Zudem sind die Spiele physisch nötig, auf der Website selbst lassen sich die Spiele nicht direkt spielen.

## 3. Vorgehen & Artefakte

Die Durchführung erfolgte phasenbasiert (Understand & Define, Sketch, Decide, Prototype, Validate).

### 3.1 Understand & Define

- **Zielgruppenverständnis:**

  **Problemraum:** Unübersichtliche Spielauswahl vor dem Spieleabend, lange Diskussionen und fehlende Historie vergangener Runden.

  **Nutzer, Bedürfnisse, Kontext, Herausforderungen:**
  - Primäre Nutzer: Brettspiel-Enthusiasten, Gamer und Freundesgruppen mit regelmässigen Spieleabenden.
  - Bedürfnisse: schnelle, unkomplizierte Entscheidung; Filterung nach harten Fakten (Spieleranzahl, Dauer, Komplexität); Festhalten von Erfolgen, Gewinnern und Erfahrungen.
  - Kontext: direkt vor dem Spieleabend, meist im Wohnzimmer oder am Computer, wenn die Gruppe bereits wartet.
  - Herausforderung: Die Bedienung muss extrem schnell und intuitiv sein, da niemand lange Daten eingeben möchte, während die Mitspielenden warten.

  **How Might We:**
  - Wie könnten wir den Auswahlprozess so spielerisch und schnell gestalten, dass die Gruppe in unter einer Minute das perfekte Spiel findet?
  - Wie könnten wir eine unstrukturierte Spielesammlung so übersichtlich in einer Datenbank erfassen, dass Filter (Spieleranzahl, Zeit) sekundenschnell greifen?
  - Wie könnten wir die Historie vergangener Spielabende so dokumentieren, dass Rivalitäten und Sieger-Statistiken ersichtlich werden?

  **Proto-Personas:**

  | | **Lukas (32)** | **Sarah (27)** | **Helga (68)** |
  |---|---|---|---|
  | **Rolle / Profil** | Brettspiel-Enthusiast, Organisator der wöchentlichen Spielegruppe | Gelegenheitsspielerin, Mitglied in verschiedenen Freundesgruppen | Hobbyspielerin, Oma, Mitglied im lokalen Seniorentreff |
  | **Eigenschaften** | Gesellig, gut organisiert, leidenschaftlicher Gamer, schätzt Statistiken und Wettbewerb | Pragmatisch, entscheidungsmüde nach dem Arbeitstag, sucht unkomplizierte Unterhaltung | Geduldig, schätzt Geselligkeit, wird von langen und verschachtelten Regeltexten schnell überfordert, sucht klare Strukturen |
  | **Umfeld (Kontext)** | Hostet regelmässig Spieleabende zu Hause. 3–6 Freunde warten am Tisch. Zugriff spontan per Smartphone oder Laptop. | Trifft sich spontan unter der Woche oder am Wochenende. Nutzt digitale Sammlungen oder Klassiker aus dem Regal. Unter Zeitdruck sinkt die Stimmung. | Spielt mit Enkeln oder Gleichaltrigen. Holt Spiele erst nach langer Zeit wieder hervor und hat die Regeln vergessen. Nutzt Smartphone oder Tablet am Esstisch. |
  | **Ziele** | Schnelle Entscheidung ohne langes Suchen; passendes Spiel nach Personenanzahl, Dauer und Komplexität; Erfolge und Sieger-Statistiken festhalten | In unter einer Minute das passende Spiel finden; Mischung aus Filtern und Überraschungsmoment; minimaler Aufwand beim Erfassen | Auf einen Blick verstehen, worum es geht; leicht verständliche Spiele mit wenig Vorbereitung; ohne fremde Hilfe eine passende Spielidee wählen |
  | **Aufgaben** | Spieledatenbank pflegen; filtern oder Zufall nutzen; Gewinner und Ergebnisse eintragen | Kriterien wie «exakt 4 Spieler, max. 40 Minuten» eingeben; Zufallsvorschlag präsentieren; kurze Notizen festhalten | Nach einfach erklärten Spielen suchen; Kurz-Anleitung abrufen; Notizen speichern, welches Spiel den Enkeln am meisten Spass machte |
  | **Frustpunkte** | Lange Diskussionen und Kompromisse; überladene Plattformen wie BoardGameGeek; fehlende Historie | Aufwändige Dateneingabe, während alle warten; Regeln wälzen; unübersichtliche Sammlungen | Kleingedruckte, komplizierte Regelhefte; überladene Oberflächen mit kleiner Schrift; Sorge, dass das Erklären zu lange dauert |

- **Wesentliche Erkenntnisse:**
  - Bestehende Lösungen (z. B. BoardGameGeek) sind überladen und eher Datenbanken als spontane Entscheidungshelfer.
  - Nutzende schätzen die Mischung aus gezielten Filtern (z. B. exakt 4 Spieler, max. 60 Minuten) und einem Zufallselement, um Entscheidungsträgheit zu brechen.
  - Das Erfassen von Spielen muss mit wenigen Klicks möglich sein (Titel, Spieler von–bis, Dauer, Genre), sonst wird das Tool nicht gepflegt.
  - Alle drei Personas teilen dasselbe Kernproblem: Die Auswahl dauert zu lange. Helga braucht zusätzlich eine einfache, schrittweise Anleitung, Lukas eine Historie mit Statistiken.

### 3.2 Sketch

- **Variantenüberblick:** In der Skizzenphase (Crazy 8s) wurde statt acht einzelner Ideen direkt der gesamte Ablauf der App skizziert (Wahl-Option der Übung). Es gab daher keine alternativen Varianten, sondern eine Skizze, die nach Kommentaren überarbeitet wurde.
- **Skizzen:**

  **Abbildung 1: Crazy 8s – Flow direkt skizziert (vor den Kommentaren)**

  ![Crazy 8s – Flow vor den Kommentaren](docs/crazy8s-flow-vorher.jpg)

  **Abbildung 2: Ausgearbeitete Skizze (nach den Kommentaren)** mit Anmeldung («angemeldet als Noah (Admin)») und Auswahl des Gewinners

  ![Ausgearbeitete Skizze nach den Kommentaren](docs/skizze-nachher.jpg)

  **Erhaltene Kommentare und deren Umsetzung:**

  | Kommentar | Anpassung |
  |---|---|
  | Fehlende Anmeldung und Rollenvergabe: Ohne Anmeldung kann jede Person Spiele bearbeiten, löschen und hinzufügen. | Anmeldung mit Rollen in den Ablauf eingebaut. Oben links wird angezeigt, wer mit welcher Rolle angemeldet ist. |
  | Vorschlag: eintragen können, wer das Spiel gewonnen hat. | Das Feld «Wer gewinnt?» wurde durch eine Auswahl «Gewinner?» ersetzt, die vor dem Beenden des Spiels bestätigt wird. |

### 3.3 Decide

- **Gewählte Variante & Begründung:** Gewählt wurde der **komplette Ablauf der App**: «Kriterien eingeben, Spiel finden, Anleitung, Ergebnis und Bewertung festhalten». Beim Skizzieren durfte der Flow direkt Schritt für Schritt entworfen werden, so liess sich die gesamte Nutzung vom Start bis zum Spielende durchdenken. Entscheidkriterien waren die Bedürfnisse der Personas:
  - **Geschwindigkeit:** Alle Personas haben dasselbe Kernproblem, die Auswahl dauert zu lange. Deshalb steht die Suche mit den Filtern Spieleranzahl, Spieldauer und Genre am Anfang und führt in wenigen Schritten zum Spiel.
  - **Verständlichkeit:** Die Anleitung in einfachen Schritten hilft Helga, ohne dicke Regelhefte zu spielen.
  - **Statistik:** Gewinner und Notiz am Ende decken Lukas' Wunsch nach Statistiken ab und liefern die Basis für künftige Empfehlungen.
  - **Schutz der Daten (aus dem Feedback):** Anmeldung mit Rollenvergabe. Alle Mitglieder können Spiele suchen, spielen und bewerten, nur Administratoren dürfen Spiele hinzufügen, bearbeiten und löschen.

- **End-to-End-Ablauf:** User Journey Map (Soll-Zustand) «Spiel für den Abend finden und spielen»:

  | | 1) Start & Anmeldung | 2) Kriterien & Suche | 3) Auswählen & Starten | 4) Spielen & Festhalten |
  |---|---|---|---|---|
  | **Ziel** | Schnell einsteigen, ohne lange Registrierung | In unter einer Minute ein passendes Spiel finden | Sicher entscheiden und ohne Diskussion starten | Ergebnis und Erfahrung festhalten |
  | **Aktionen** | App öffnen → anmelden (Rolle Administrator oder Mitglied wird erkannt) → Start-Bildschirm | Spieleranzahl, Spieldauer und Genre wählen (oder Stichwort / Zufalls-Generator) → «Suchen» | Trefferliste ansehen → Spiel öffnen → Details prüfen → «Spiel starten: Ja» | Anleitung lesen → spielen → Gewinner eintragen → bewerten (Super / Gut / Schlecht) und Notiz speichern |
  | **Touchpoints** | Anmelde-Screen, Start-Screen | Filter-Screen, Suchfeld, Zufalls-Button | Trefferliste, Detailansicht, Start-Abfrage | Anleitung, Ergebnis-Screen, Notizfeld |
  | **Emotion** | Klarer, einfacher Start | «Wow, ging schnell» | Sicherheit und Vorfreude | Zufriedenheit |
  | **Risiko** | Anmeldung dauert zu lange oder Passwort vergessen → Frust | Zu strenge Filter → keine Treffer | Zu viele Treffer → Entscheidungsmüdigkeit, Diskussion in der Gruppe | Eintrag wird vergessen; Mitglied versucht, Spiele zu ändern oder zu löschen |
  | **Mitigation** | Angemeldet bleiben (Sitzung 7 Tage); Gäste können sofort suchen | Hinweis bei fehlenden Treffern; Zufalls-Generator als Alternative | Wenige, übersichtliche Treffer mit Kurzinfo; Zufallsvorschlag; grosse, klare Schrift | Ergebnis direkt beim «Spiel beenden» abfragen; Bearbeiten und Löschen nur für Administratoren |

  ![User Journey Map](docs/user-journey-map.png)

- **Mockup:** Link siehe «Figma / Referenz-Mockup» in der [Projektübersicht](#projektübersicht--zugänge).

  Das Mockup wurde in Figma erstellt und ist klickbar. Es zeigt die wichtigsten Seiten der App und diente als Vorlage für die Umsetzung. Die fertige App sieht anders aus und hat mehr Funktionen (siehe [3.4](#34-prototype)).

  **Abbildung 3: Anmelden**

  ![Mockup – Anmelden](docs/mockup-1-login.png)

  Anmeldung mit E-Mail und Passwort. Von hier kommt man auch zur Registrierung.

  **Abbildung 4: Spielsuche**

  ![Mockup – Spielsuche](docs/mockup-2-spiele.png)

  Startseite nach der Anmeldung. Links wählt man Personen, Dauer und Kategorie, rechts erscheinen die passenden Spiele. Mit «Spiel würfeln» schlägt die App ein zufälliges Spiel vor.

  **Abbildung 5: Zufallsvorschlag**

  ![Mockup – Zufallsvorschlag](docs/mockup-3-vorschlag.png)

  Der Vorschlag wird oben angezeigt und das Spiel in der Liste markiert.

  **Abbildung 6: Historie**

  ![Mockup – Historie](docs/mockup-4-historie.png)

  Übersicht der vergangenen Spieleabende mit Gewinner und Bewertungen. Oben stehen einige Kennzahlen, z. B. wer am häufigsten gewonnen hat.

  Im Mockup noch nicht enthalten sind die Spiel-Detailseite mit Anleitung und das Eintragen neuer Spiele. Beides wurde in der App umgesetzt.

### 3.4 Prototype

#### 3.4.1. Entwurf (Design)

- **Informationsarchitektur:**

  | Seite | Pfad | Zugriff | Zweck |
  |---|---|---|---|
  | Spielsuche | `/` | alle | Filter, Zufalls-Generator, Spielkarten. Admin: Spiele hinzufügen, bearbeiten, löschen |
  | Spieldetail / Spielablauf | `/spiel/[id]` | alle (Speichern nur Mitglieder) | Spiel starten → Anleitung → Spiel beenden (Gewinner, Bewertung, Notiz) |
  | Historie & Gewinner | `/historie` | angemeldet | Rangliste, meistgespielte Spiele, Verlauf. Admin: Einträge löschen |
  | Anmelden | `/login` | alle | Anmeldung |
  | Registrieren | `/register` | alle | Konto anlegen (Rolle «Mitglied») |

  Die Navigation (Spielsuche, Historie & Gewinner, Anmelden / Registrieren / Abmelden) ist auf allen Seiten oben sichtbar. Rechts oben steht, wer mit welcher Rolle angemeldet ist.

  | Funktion | Gast | Mitglied | Admin |
  |---|:-:|:-:|:-:|
  | Spiele suchen, filtern, Zufalls-Generator, Anleitung lesen | ✓ | ✓ | ✓ |
  | Runde speichern (Gewinner, Bewertung, Notiz), Historie sehen | – | ✓ | ✓ |
  | Spiele hinzufügen, bearbeiten, löschen | – | – | ✓ |
  | Historie-Einträge löschen | – | – | ✓ |

- **User Interface Design:** Die wichtigsten Screens der App entlang des Ablaufs «Spiel finden und spielen». Weitere Ansichten je Rolle (Gast, Mitglied, Admin) sind in Kapitel [4](#4-erweiterungen) zu sehen.

  **Abbildung 7: Spielsuche (Startseite)**

  ![Spielsuche](docs/erweiterung-1-gast.png)

  Oben die Filter (Stichwort, Spieler, max. Minuten, Genre) und der Zufalls-Generator, darunter die passenden Spiele als Karten. Die Trefferliste aktualisiert sich bei jeder Eingabe.

  **Abbildung 8: Zufallsvorschlag**

  ![Zufallsvorschlag](docs/erweiterung-4-zufall.png)

  Der Zufalls-Generator wählt aus den gefilterten Spielen eines aus. Von hier kann man das Spiel direkt öffnen, nochmals würfeln oder den Vorschlag schliessen.

  **Abbildung 9: Spielseite**

  ![Spielseite](docs/erweiterung-3-spielkarten_2.png)

  Bild, Spielerzahl, Dauer, Genre und eine kurze Beschreibung. Oben zeigt eine Schrittanzeige den Ablauf (Spiel wählen → Anleitung & Spiel → Ergebnis). Mit «Spiel starten» erscheint die Anleitung in einfachen Schritten.

  **Abbildung 10: Spiel beenden**

  ![Spiel beenden](docs/erweiterung-2-runde-speichern.png)

  Nach dem Spielen trägt man den Gewinner ein, wählt eine Bewertung (Super / Gut / Schlecht) und kann eine Notiz speichern.

  **Abbildung 11: Historie & Gewinner**

  ![Historie & Gewinner](docs/erweiterung-2-historie.png)

  Links die Rangliste mit den Siegen pro Person, rechts der durchsuchbare Verlauf aller gespielten Runden.

  **Abbildung 12: Anmelden**

  ![Anmelden](docs/erweiterung-1-gast_2.png)

  Einfaches Formular mit Benutzername und Passwort. Wer noch kein Konto hat, kommt über die Navigation zur Registrierung.
- **Designentscheidungen:**
  - **Dunkles «Glas»-Design** mit Farbverlauf und sanft schwebenden Emoji im Hintergrund: spielerisch, originell und trotzdem gut lesbar.
  - **Live-Filter**: Die Trefferliste reagiert sofort auf jede Eingabe, damit die Auswahl in unter einer Minute gelingt.
  - **Zufalls-Generator** mit kurzer Drehanimation als Überraschungsmoment gegen Entscheidungsträgheit.
  - **Anleitung in Schritten** (nummerierte Vorbereitung und Ablauf, Spielende als Fliesstext), damit auch Helga die Regeln schnell versteht.
  - **Geführter Ablauf** in der Detailansicht (Spiel starten → Anleitung → Spiel beenden), entsprechend der User Journey Map.
  - **Bilder pro Spiel:** eigene Genre-Illustrationen als Fallback, individuelle Bilder werden automatisch aus `static/games/` zugeordnet.
  - **Spielerzahl-Anzeige:** Bei fester Spielerzahl steht «2» statt «2–2».
  - **Bootstrap 5** für Raster, Formulare und Schaltflächen (responsive für Smartphone, Tablet und Laptop).

#### 3.4.2. Umsetzung (Technik)

- **Technologie-Stack:** SvelteKit 3 (verbindliche Vorgabe) mit Svelte 5 (Runes), JavaScript. Zusätzlich: Bootstrap 5 (UI), MongoDB Atlas mit dem offiziellen `mongodb`-Treiber (Datenbank), `adapter-netlify` (Deployment auf Netlify).
- **Tooling:** Visual Studio Code, Git und GitHub, MongoDB Compass (Dateneinsicht), Netlify (Hosting). Der Einsatz von KI wird im Kapitel [KI-Deklaration](#6-ki-deklaration) beschrieben.
- **Vorgehen bei der Implementierung:**
  1. Projekt mit `sv create` aufgesetzt (ohne Drizzle/Better Auth, da MongoDB statt SQL verwendet wird), GitHub-Repository und Netlify-Deployment eingerichtet.
  2. MongoDB-Atlas-Datenbank erstellt, Verbindung über `DB_URI` (`.env`) getestet.
  3. Spielsuche, Detailablauf, Historie sowie Anmeldung und Rollen mit KI-Unterstützung implementiert, schrittweise im Projekt eingefügt und im Browser geprüft.
  4. Rückmeldungen aus dem Testen (z. B. schlecht lesbare Texte, fehlende Bilder, zu kurze Anleitungen, Aufzählungszeichen beim Spielende, «2–2») wurden iterativ eingearbeitet.
  5. Beispieldaten (42 Spiele) über ein Seed-Skript eingespielt, damit die App getestet werden kann.

  Für Details zum Zusammenspiel von eigener Arbeit und KI siehe Kapitel [6](#6-ki-deklaration).
- **Struktur & Komponenten:** Die App besteht aus fünf Seiten, einer gemeinsamen Hilfsbibliothek und einem Skript für die Beispieldaten.

  | Datei / Ordner | Aufgabe |
  |---|---|
  | `src/routes/+page.svelte` und `+page.server.js` | **Spielsuche** (Startseite): Filter, Zufalls-Generator, Spielkarten. Admin: Spiele hinzufügen, bearbeiten, löschen |
  | `src/routes/spiel/[id]/` | **Spielablauf**: Spiel starten, Anleitung, Spiel beenden (Gewinner, Bewertung, Notiz speichern) |
  | `src/routes/historie/` | **Historie & Gewinner**: Rangliste, meistgespielte Spiele, Verlauf |
  | `src/routes/login/`, `register/`, `logout/` | **Anmeldung**, Registrierung, Abmeldung |
  | `src/routes/+layout.svelte` und `+layout.server.js` | Navigation, Hintergrund und Stile für alle Seiten. Übergibt den angemeldeten Benutzer |
  | `src/hooks.server.js` | Liest bei jeder Anfrage das Sitzungs-Cookie und setzt den angemeldeten Benutzer |
  | `src/lib/games.js` | Hilfsfunktionen: Spielbilder, Spielerzahl-Anzeige, Anleitung aufbereiten, Bewertungen |
  | `src/lib/server/db.js` | Verbindung zur MongoDB-Datenbank |
  | `src/lib/server/auth.js` | Passwort-Hash (scrypt) und Sitzungen |
  | `static/genres/` | 14 eigene Genre-Illustrationen (SVG) |
  | `static/games/` | Spielbilder (`<spielname>.png`), werden automatisch zugeordnet |
  | `scripts/seed.mjs`, `games-extra.mjs` | Beispieldaten in die Datenbank einspielen: 42 Spiele und Beispiel-Runden für die Historie |



  Zustand wird mit Svelte-5-Runes (`$state`, `$derived`) verwaltet, Formulare laufen über SvelteKit Form Actions mit `use:enhance`.
- **Daten & Schnittstellen:** Die Daten liegen in MongoDB Atlas (Datenbank `GameNight`) und werden serverseitig über `load`-Funktionen gelesen und über Form Actions geschrieben. Es gibt keine separate REST-API.

  | Collection | Inhalt |
  |---|---|
  | `games` | Titel, Spieler (min/max), Dauer, Genre, Beschreibung, Anleitung, optional Bild |
  | `users` | Benutzername, Passwort-Hash und Salt, Rolle (`member` oder `admin`) |
  | `sessions` | Sitzungs-Token, Benutzer, Ablaufdatum (7 Tage) |
  | `rounds` | gespielte Runden: Spiel, Gewinner, Bewertung, Notiz, Benutzer, Datum |

  **Anmeldung und Rollen:** Eigene Umsetzung. Das Passwort wird mit scrypt und Salt gehasht, die Sitzung als `httpOnly`-Cookie (`sameSite=lax`) gespeichert. Die Rolle wird bei jeder Anfrage frisch aus der Datenbank gelesen. Alle Schreibaktionen prüfen die Berechtigung **serverseitig** (nicht nur durch ausgeblendete Schaltflächen). Die Rolle `admin` wird bewusst nicht über die Registrierung vergeben, sondern direkt in der Datenbank gesetzt.
- **Deployment:** Link siehe «Aktuelle App» in der [Projektübersicht](#projektübersicht--zugänge). Das Deployment erfolgt automatisch aus dem GitHub-Repository über Netlify (`adapter-netlify`). Die Umgebungsvariable `DB_URI` ist in Netlify hinterlegt, in Atlas ist der Netzwerkzugriff für Netlify freigegeben. Die `.env`-Datei ist über `.gitignore` vom Repository ausgeschlossen.
- **Besondere Entscheidungen:**
  - **MongoDB statt SQL**, daher kein Drizzle und kein Better Auth. Die Anmeldung wurde stattdessen selbst umgesetzt, da sie zur Collection-Struktur passt und die Rollenlogik einfach bleibt.
  - **Eigene Illustrationen statt Spielschachtel-Bildern** (Urheberrecht). Eigene Bilder können mit dem Spielnamen als Dateiname in `static/games/` abgelegt werden.
  - **Spielbeschreibungen und Anleitungen in eigenen Worten** (keine Übernahme von Original-Regelheften).
  - **Seed-Skript** statt manueller Dateneingabe, damit die App sofort testbar ist.
  - **Vereinfachungen:** Der Benutzername ist über die Anwendungslogik eindeutig (nicht über einen Datenbank-Index). Kein «Passwort vergessen».

### 3.5 Validate

- **Getestete Version:** Commit [04b5708](https://github.com/buechno1/GameNight/tree/04b5708), siehe auch «Getestete Version» in der [Projektübersicht](#projektübersicht--zugänge).
- **Ziele der Prüfung:**
  1. Finden Nutzende mit den Filtern oder dem Zufalls-Generator in unter einer Minute ein passendes Spiel?
  2. Ist die Anleitung so verständlich, dass man ohne fremde Hilfe mit dem Spiel beginnen kann?
  3. Ist das Festhalten des Ergebnisses (Gewinner, Bewertung, Notiz) schnell und klar?
  4. Finden sich Nutzende in der Navigation zurecht (Registrierung, Spielsuche, Historie)?
- **Vorgehen:** Moderierter Usability-Test vor Ort (on-site) in der Kleinklasse, ca. 10 Minuten pro Person. Die Testperson arbeitete am Laptop in der deployten App und dachte laut (Think-aloud). Gestartet wurde abgemeldet als Gast. Die Aufgaben lagen schriftlich vor und wurden einzeln gestellt. Pro Aufgabe wurden Erfolg und Zeit protokolliert, Beobachtungen im Feedback Grid festgehalten. Im Anschluss folgten kurze Fragen zum Gesamteindruck.
- **Stichprobe:** 2 Mitstudierende aus der Kleinklasse Prototyping, die den Prototyp vorher nicht kannten.
- **Aufgaben/Szenarien:** Ausformuliert nach dem Schema Ausgangslage und Ziel. Die Aufgaben nennen bewusst keine Begriffe der Lösung (z. B. «Filter», «Historie»).

  | Nr. | Aufgabe | Ausgangslage | Ziel |
  |---|---|---|---|
  | 1 | Sie möchten für heute Abend ein passendes Spiel finden. | Sie sind mit drei Freundinnen und Freunden zu Hause, also zu viert, und haben höchstens 45 Minuten Zeit. | Finden Sie in der App ein Spiel, das für 4 Personen geeignet ist und nicht länger als 45 Minuten dauert. Sagen Sie laut, welches Spiel Sie wählen würden. |
  | 2 | Sie möchten sich ein Spiel vorschlagen lassen. | Es kommen immer noch mehrere Spiele in Frage, und die Gruppe kann sich nicht einigen. | Lassen Sie die App ein Spiel für Ihre Runde (4 Personen, höchstens 45 Minuten) auswählen und öffnen Sie dieses Spiel. |
  | 3 | Sie möchten das Spiel beginnen und die Regeln nachlesen. | Sie bleiben beim vorgeschlagenen Spiel, aber niemand in der Runde kennt die Regeln. | Beginnen Sie das Spiel in der App und finden Sie heraus, was man vor dem Spielen vorbereiten muss. Nennen Sie laut einen Schritt der Vorbereitung. |
  | 4 | Sie möchten festhalten, wie die Runde ausgegangen ist. | Das Spiel ist vorbei. Anna hat gewonnen, und allen hat es sehr gut gefallen. Sie haben in der App noch kein Benutzerkonto. | Speichern Sie in der App, dass Anna gewonnen hat und wie gut das Spiel war, und fügen Sie eine kurze Notiz hinzu. |
  | 5 | Sie möchten wissen, wer am häufigsten gewinnt. | In Ihrer Runde wird oft darüber diskutiert, wer die beste Spielerin oder der beste Spieler ist. | Finden Sie heraus, wer bisher am meisten Spiele gewonnen hat und welches Spiel am häufigsten gespielt wurde. Nennen Sie beides laut. |

- **Kennzahlen & Beobachtungen:**

  | Kennzahl | Ergebnis |
  |---|---|
  | Erfolgsquote | 10 von 10 Aufgaben gelöst (100 %), ohne Hilfe |
  | Zeitbedarf pro Aufgabe | ca. 20–30 Sekunden (TP1) bzw. ca. 20 Sekunden (TP2) |
  | Ziel «Spiel in unter 1 Minute finden» | erreicht (beide Testpersonen) |

  Qualitative Findings:
  - **Positiv:** Die Filter vor dem Zufalls-Generator, der Zufalls-Generator selbst, die vorhandene Anleitung, die bereits erfassten Spiele und das Design wurden gelobt.
  - **Anmeldung unterbricht den Ablauf (beide):** Wer beim Speichern des Ergebnisses noch nicht angemeldet war, landete nach der Anmeldung nicht wieder beim Ergebnis, sondern auf der Startseite (TP1) bzw. beim Schritt «Spiel starten» (TP2).
  - **Spielkarte nicht antippbar (beide):** Beide wollten die Spielkarte selbst antippen, um das Spiel zu öffnen.
  - **Bezeichnung «Spiel starten» (TP2):** Passt nicht, weil man zuerst die Anleitung lesen und noch nicht spielen möchte.
  - **Idee (TP1):** Rangliste nach Spiel filtern.
- **Nachweise:** Anonymisierte Testprotokolle, Feedback Grids und Issue Map: [docs/usability-evaluation.md](docs/usability-evaluation.md). Testaufgaben, Leitfaden und Vorlagen für Protokoll und Feedback Grid: [docs/usability-test-unterlagen.pdf](docs/usability-test-unterlagen.pdf).
- **Zusammenfassung der Resultate:** Das Kernziel ist erreicht: Beide Testpersonen haben alle Aufgaben ohne Hilfe gelöst und jeweils in rund 20–30 Sekunden ein passendes Spiel gefunden. Filter, Zufalls-Generator und Anleitung kamen gut an, das Konzept muss also nicht grundsätzlich angepasst werden. Das grösste Problem ist die Anmeldung mitten im Ablauf, nach der man nicht zum Ergebnis zurückkehrt. Daneben gibt es kleinere Probleme bei der Bedienung der Spielkarten und bei der Bezeichnung «Spiel starten».
- **Abgeleitete Verbesserungen:** (priorisiert, Schweregrad nach Nielsen 0–4)

  | Prio | Verbesserung | Begründung |
  |---|---|---|
  | 1 – hoch | Nach Anmeldung oder Registrierung direkt zum Schritt «Ergebnis» des gleichen Spiels zurückleiten | Schweregrad 3, bei beiden Testpersonen. Bricht den wichtigsten Ablauf (Ergebnis festhalten) und kostet Zeit. |
  | 2 – mittel | Ganze Spielkarte als Link zur Spielseite | Schweregrad 2, bei beiden Testpersonen. Erwartetes Verhalten, besonders auf Smartphone und Tablet. |
  | 3 – mittel | Schaltfläche «Spiel starten» umbenennen (z. B. «Anleitung anzeigen») | Schweregrad 2. Die Bezeichnung weckt eine falsche Erwartung. |
  | 4 – tief | Rangliste nach Spiel filtern | Neue Anforderung (TP1). Ergänzt die Statistik, kein Usability-Problem. |
  | 5 – tief | Bild-Upload per Drag & Drop für Admins | Eigene Idee aus der Pflege der Spiele. Erleichtert die Verwaltung, betrifft normale Nutzende nicht. |

- **Umgesetzte Verbesserungen nach dem Test:** Nach der Evaluation wurden Prio 1 und 2 umgesetzt (nach Commit 04b5708):
  - **Prio 1 – Rücksprung nach der Anmeldung:** «Anmelden» und «Registrieren» im Schritt «Ergebnis» merken sich das Spiel. Nach der Anmeldung oder Registrierung landet man direkt wieder beim Schritt «Ergebnis» des gleichen Spiels und kann das Resultat sofort speichern. Codestellen: [`src/routes/spiel/[id]/+page.svelte`](https://github.com/buechno1/GameNight/blob/main/src/routes/spiel/%5Bid%5D/%2Bpage.svelte#L121-L122), [`src/routes/spiel/[id]/+page.server.js`](https://github.com/buechno1/GameNight/blob/main/src/routes/spiel/%5Bid%5D/+page.server.js#L54-L56), [`src/routes/register/+page.server.js`](https://github.com/buechno1/GameNight/blob/main/src/routes/register/+page.server.js#L45).
  - **Prio 2 – Ganze Spielkarte klickbar:** Ein Klick irgendwo auf die Spielkarte öffnet das Spiel (Bootstrap `stretched-link`). Die Schaltflächen «Bearbeiten» und «Löschen» für Admins bleiben separat klickbar. Codestelle: [`src/routes/+page.svelte`](https://github.com/buechno1/GameNight/blob/main/src/routes/%2Bpage.svelte#L265-L268).
  - **Nicht umgesetzt:** Prio 3 (Bezeichnung «Spiel starten») und Prio 4 (Rangliste nach Spiel filtern) würden das Aussehen der Spielseite bzw. der Historie verändern. Dann müssten alle Screenshots und die betroffenen Beschreibungen in der Dokumentation (Kap. 2, 3.3, 3.4 und 4) neu erstellt werden. Prio 5 (Bild-Upload per Drag & Drop) wäre zu aufwendig: Die App läuft auf Netlify, wo hochgeladene Dateien nicht dauerhaft gespeichert werden können. Dafür bräuchte es einen zusätzlichen Speicherdienst.

## 4. Erweiterungen

Codeverweise beziehen sich auf den Hauptzweig des [Repositories](https://github.com/buechno1/GameNight). Die Zeilennummern gelten für den Stand dieser Dokumentation.

### 4.1 Software-Erweiterungen

#### 4.1.1 Anmeldung, Registrierung und Rollenkonzept

- **Beschreibung & Nutzen:** Registrierung, Anmeldung und Abmeldung mit Rollen (Gast, Mitglied, Admin). Schützt die Spielesammlung vor unbefugten Änderungen und trennt persönliche Einträge von der Suche.
- **Abgrenzung zum Mindestumfang:** Der Mindestumfang verlangt Daten erfassen und bearbeiten. Ein eigenes Rollen- und Sitzungssystem mit gehashten Passwörtern geht darüber hinaus.
- **Umsetzung:** Die Passwörter werden nie im Klartext gespeichert, sondern mit scrypt und Salt gehasht. Nach der Anmeldung erhält der Browser ein zufälliges Sitzungs-Token als `httpOnly`-Cookie. Bei jeder Anfrage liest der Server das Token, sucht die Sitzung in MongoDB und lädt den Benutzer samt aktueller Rolle. Alle Schreibaktionen prüfen die Rolle serverseitig, die ausgeblendeten Schaltflächen sind nur eine Ergänzung. Neue Konten erhalten immer die Rolle «Mitglied». Die Rolle «Admin» wird direkt in der Datenbank vergeben.
- **Nachweise:**

  Codestellen:
  - Sitzung und Benutzer pro Anfrage laden: [`src/hooks.server.js`, Funktion `handle`](https://github.com/buechno1/GameNight/blob/main/src/hooks.server.js#L9-L31)
  - Passwort-Hash, Passwort prüfen, Sitzung anlegen: [`src/lib/server/auth.js`](https://github.com/buechno1/GameNight/blob/main/src/lib/server/auth.js#L9-L44)
  - Registrierung mit eindeutigem Benutzernamen und Rolle `member`: [`src/routes/register/+page.server.js`](https://github.com/buechno1/GameNight/blob/main/src/routes/register/+page.server.js#L10-L47)
  - Anmeldung: [`src/routes/login/+page.server.js`](https://github.com/buechno1/GameNight/blob/main/src/routes/login/+page.server.js#L10-L26)
  - Abmeldung: [`src/routes/logout/+server.js`](https://github.com/buechno1/GameNight/blob/main/src/routes/logout/+server.js#L4-L9)
  - Admin-Prüfung für Hinzufügen, Ändern, Löschen von Spielen: [`src/routes/+page.server.js`, `isAdmin` und Actions](https://github.com/buechno1/GameNight/blob/main/src/routes/+page.server.js#L47-L127)
  - Admin-Prüfung für Historie-Einträge löschen: [`src/routes/historie/+page.server.js`, Action `deleteRound`](https://github.com/buechno1/GameNight/blob/main/src/routes/historie/+page.server.js#L44-L57)
  - Nur Mitglieder dürfen Runden speichern: [`src/routes/spiel/[id]/+page.server.js`, Action `finish`](https://github.com/buechno1/GameNight/blob/main/src/routes/spiel/%5Bid%5D/+page.server.js#L60-L90)

  Screenshots:

  ![Registrierung](docs/erweiterung-1-registrierung.png)

  Registrierung mit Passwortstärke-Anzeige und Prüfung, ob beide Passwörter übereinstimmen. Neue Konten erhalten die Rolle «Mitglied».

  **Gast (nicht angemeldet):**

  ![Spielsuche als Gast](docs/erweiterung-1-gast.png)

  Als Gast kann man Spiele suchen und filtern. Oben steht «Gast-Ansicht», und ein Hinweis fordert zur Anmeldung auf, um Ergebnisse und Notizen zu speichern. Es gibt keine Schaltflächen zum Ändern von Spielen.

  ![Historie für Gäste gesperrt](docs/erweiterung-1-gast_2.png)

  Ruft ein Gast die Historie auf, wird er zur Anmeldung weitergeleitet («Bitte melde dich an, um diese Seite zu sehen.»).

  ![Ergebnis speichern als Gast](docs/erweiterung-1-gast_3.png)

  Auch beim Beenden eines Spiels kann ein Gast nichts speichern. Statt des Formulars erscheint der Hinweis «Um Gewinner, Bewertung und Notiz zu speichern, brauchst du ein Konto.» mit den Schaltflächen «Anmelden», «Registrieren» und «Zurück». Der Server lehnt das Speichern ohne Konto zusätzlich ab (Action `finish`).

  **Admin:**

  ![Spielsuche als Admin](docs/erweiterung-1-admin.png)

  Als Admin steht oben rechts der Benutzername mit der Rolle. Zusätzlich erscheint die Schaltfläche «Spiel hinzufügen».

  ![Spielkarten mit Bearbeiten und Löschen](docs/erweiterung-1-admin_2.png)

  Jede Spielkarte hat für Admins die Schaltflächen «Bearbeiten» und «Löschen».

  ![Spiel bearbeiten](docs/erweiterung-1-admin_3.png)

  Das Formular zum Bearbeiten eines Spiels (Titel, Spieler, Dauer, Genre, Bild, Beschreibung, Anleitung).

  ![Historie als Admin](docs/erweiterung-1-admin_4.png)

  In der Historie sieht ein Admin bei jedem Eintrag eine Schaltfläche zum Löschen.
- **Bezug zur Evaluation:** Nein. Abgeleitet aus dem Kommentar zur Skizze (fehlende Anmeldung und Rollenvergabe).

#### 4.1.2 Historie & Gewinner-Statistik

- **Beschreibung & Nutzen:** Rangliste der Gewinner, meistgespielte Spiele und durchsuchbarer Verlauf mit Bewertung und Notiz. Deckt den Wunsch von Lukas nach Statistiken und Rivalitäten ab.
- **Abgrenzung zum Mindestumfang:** Auswertung der gespeicherten Daten (Aggregation, Balkendiagramme) über das reine Erfassen hinaus.
- **Umsetzung:** Beim Beenden eines Spiels wird eine Runde (Gewinner, Bewertung, Notiz) in der Collection `rounds` gespeichert. Die Historie-Seite liest die letzten Runden, zählt die Siege pro Person (ohne Rücksicht auf Gross- und Kleinschreibung) und die Anzahl Runden pro Spiel. Das Ergebnis wird als Balken dargestellt. Der Verlauf lässt sich live durchsuchen. Die Seite ist nur für angemeldete Benutzer zugänglich.
- **Nachweise:**

  Codestellen:
  - Runde speichern: [`src/routes/spiel/[id]/+page.server.js`, Action `finish`](https://github.com/buechno1/GameNight/blob/main/src/routes/spiel/%5Bid%5D/+page.server.js#L60-L90)
  - Rangliste und Meistgespielt berechnen: [`src/routes/historie/+page.server.js`, Funktion `load`](https://github.com/buechno1/GameNight/blob/main/src/routes/historie/+page.server.js#L5-L41)
  - Darstellung von Rangliste und Meistgespielt mit Balken: [`src/routes/historie/+page.svelte`](https://github.com/buechno1/GameNight/blob/main/src/routes/historie/+page.svelte#L52-L76)
  - Live-Suche im Verlauf: [`src/routes/historie/+page.svelte`](https://github.com/buechno1/GameNight/blob/main/src/routes/historie/+page.svelte#L8-L14)

  Screenshots:

  ![Spiel beenden](docs/erweiterung-2-runde-speichern.png)

  Beim Beenden eines Spiels trägt man den Gewinner ein (mit Namensvorschlägen), wählt die Bewertung (Super / Gut / Schlecht) und kann eine Notiz hinzufügen.

  ![Historie und Gewinner](docs/erweiterung-2-historie.png)

  Links die Rangliste mit Balken (Siege pro Person), rechts der durchsuchbare Verlauf der gespielten Runden mit Gewinner, Bewertung und Notiz.

  ![Meistgespielte Spiele](docs/erweiterung-2-historie_2.png)

  Weiter unten die Auswertung «Meistgespielt» mit der Anzahl gespielter Runden pro Spiel und die weiteren Einträge im Verlauf.
- **Bezug zur Evaluation:** Nein. Abgeleitet aus den Personas und dem Kommentar «Gewinner eintragen».

#### 4.1.3 Automatische Spielbilder und Genre-Illustrationen

- **Beschreibung & Nutzen:** Jedes Spiel zeigt ein Bild. Liegt unter `static/games/<spielname>.png` eine Datei, wird sie automatisch verwendet, sonst eine eigene Genre-Illustration. Das macht die Auswahl anschaulicher und vermeidet Urheberrechtsprobleme.
- **Abgrenzung zum Mindestumfang:** Visuelle Aufwertung und automatische Zuordnung ohne manuelles Hinterlegen jedes Bildpfads.
- **Umsetzung:** Aus dem Spieltitel wird eine Liste möglicher Bildadressen erzeugt (Kleinbuchstaben, Leerzeichen als `_` oder `-`, Sonderzeichen entfernt, Umlaute umgeschrieben). Der Browser probiert sie der Reihe nach aus. Findet er keine Datei, greift das `onerror`-Ereignis und die nächste Adresse wird geladen. Zuletzt erscheint die Illustration des Genres.
- **Nachweise:**

  Codestellen:
  - Liste möglicher Bildadressen: [`src/lib/games.js`, Funktion `imageCandidates`](https://github.com/buechno1/GameNight/blob/main/src/lib/games.js#L73-L101)
  - Nächste Adresse bei Fehler laden: [`src/lib/games.js`, Funktion `nextImage`](https://github.com/buechno1/GameNight/blob/main/src/lib/games.js#L103-L114)
  - Genre-Illustration als Ersatz: [`src/lib/games.js`, Funktion `imageFor`](https://github.com/buechno1/GameNight/blob/main/src/lib/games.js#L60-L71)
  - Einbindung auf der Spielsuche: [`src/routes/+page.svelte`](https://github.com/buechno1/GameNight/blob/main/src/routes/%2Bpage.svelte#L228-L232)
  - Einbindung auf der Spielseite: [`src/routes/spiel/[id]/+page.svelte`](https://github.com/buechno1/GameNight/blob/main/src/routes/spiel/%5Bid%5D/%2Bpage.svelte#L45)
  - Eigene Illustrationen: [`static/genres/`](https://github.com/buechno1/GameNight/tree/main/static/genres)

  Screenshots:

  ![Spielkarten mit Bildern](docs/erweiterung-3-spielkarten.png)

  Spielsuche mit Spielkarten. Jede Karte zeigt ein Bild. Spiele ohne Bilddatei erhalten die Illustration ihres Genres.

  ![Spielseite mit Bild](docs/erweiterung-3-spielkarten_2.png)

  Auf der Spielseite erscheint dasselbe Bild als Kopfbild mit dem Titel. Die Spielerzahl wird bei fester Anzahl als «2 Spieler» angezeigt.
- **Bezug zur Evaluation:** Nein.

#### 4.1.4 Zufalls-Generator

- **Beschreibung & Nutzen:** Ein Knopf wählt aus den aktuell gefilterten Spielen zufällig eines aus und zeigt es als Vorschlag an. Das bricht die Entscheidungsträgheit, wenn mehrere Spiele passen (Wunsch von Sarah und Erkenntnis aus der Recherche: Mischung aus Filtern und Überraschungsmoment).
- **Abgrenzung zum Mindestumfang:** Der Mindestumfang verlangt, Daten aus der Datenbank anzuzeigen, zu erfassen und zu bearbeiten. Der Zufalls-Generator geht darüber hinaus: Er kombiniert die Live-Filter mit einer Zufallsauswahl, zeigt eine kurze Würfel-Animation und bietet direkt «Spiel öffnen», «Nochmal» und «Schliessen».
- **Umsetzung:** Die Spiele werden im Browser nach Stichwort, Spieleranzahl, maximaler Dauer und Genre gefiltert. Beim Klick auf «Zufalls-Generator» wird aus genau dieser gefilterten Liste während 1,4 Sekunden alle 90 Millisekunden ein anderes Spiel angezeigt (die Animation), danach bleibt das letzte stehen. Gibt es keine Treffer, ist der Knopf deaktiviert. «Nochmal» zieht erneut, «Spiel öffnen» führt direkt zur Spielseite.
- **Nachweise:**

  Codestellen:
  - Live-Filter, aus dem der Zufall zieht: [`src/routes/+page.svelte`, `filtered`](https://github.com/buechno1/GameNight/blob/main/src/routes/%2Bpage.svelte#L34-L45)
  - Zufallsauswahl mit Animation: [`src/routes/+page.svelte`, Funktion `randomPick`](https://github.com/buechno1/GameNight/blob/main/src/routes/%2Bpage.svelte#L56-L68)
  - Anzeige des Vorschlags mit den Schaltflächen «Spiel öffnen», «Nochmal», «Schliessen»: [`src/routes/+page.svelte`](https://github.com/buechno1/GameNight/blob/main/src/routes/%2Bpage.svelte#L170-L190)
  - Drehende Animation: [`src/routes/+page.svelte`, Stil `gn-spin`](https://github.com/buechno1/GameNight/blob/main/src/routes/%2Bpage.svelte#L356-L378)

  Screenshots:

  ![Zufallsvorschlag mit gesetzten Filtern](docs/erweiterung-4-zufall.png)

  Mit gesetzten Filtern (hier: Spieleranzahl und maximale Dauer) schlägt der Zufalls-Generator ein passendes Spiel vor. Darunter stehen «Spiel öffnen», «Nochmal» und «Schliessen».
- **Bezug zur Evaluation:** Nein. Abgeleitet aus Persona Sarah und den Erkenntnissen der Recherche (Abschnitt 3.1).


## 5. Projektorganisation

- **Repository & Struktur:** Repository-Link siehe [Projektübersicht](#projektübersicht--zugänge).

  | Ordner / Datei | Inhalt |
  |---|---|
  | `src/routes/` | Seiten der App (Spielsuche, Spielablauf, Historie, Anmeldung, Registrierung) |
  | `src/lib/` | Gemeinsame Hilfsfunktionen sowie Datenbankverbindung und Anmeldung (`server/`) |
  | `static/` | Spielbilder (`games/`) und Genre-Illustrationen (`genres/`) |
  | `scripts/` | Seed-Skript für die Beispieldaten |
  | `docs/` | Artefakte der Dokumentation: Skizzen, User Journey Map, Mockup- und App-Screenshots, Unterlagen und Auswertung der Usability-Tests |
  | `README.md` | Projektdokumentation |

- **Commit-Praxis:** Änderungen wurden in kleinen Schritten mit sprechenden Commit-Nachrichten festgehalten, die beschreiben, was geändert wurde und teilweise auch warum, z. B. «Bildqualität war schlecht -> Bild ersetzt», «Spieleranzahl wenn keine Range korrigiert» oder «Umsetzung Verbesserungen Prio 1 & 2». So lässt sich die Entwicklung von der ersten Version bis zur Überarbeitung nach der Evaluation in der [Commit-Historie](https://github.com/buechno1/GameNight/commits/main) nachvollziehen.

## 6. KI-Deklaration

Im Projekt wurde KI eingesetzt. Die Arbeitsweise ist nachfolgend beschrieben.

### 6.1 KI-Tools

- **Eingesetzte Tools:** Claude (Anthropic), im Chat mit Dateizugriff und Codeausführung sowie gegen Ende in der Claude-Desktop-App; Modelle: Claude Sonnet 5.5 und Claude Opus 5.5
- **Zweck & Umfang:**
  - **Dokumentation:** Gestaltung und Layout der PDF-Projektdokumentation (Personas, Skizzen, Kommentare, User Journey Map) sowie dieser README aus meinen Unterlagen.
  - **Code:** Erstellung des Grossteils des Quellcodes der App (Seiten, Server-Logik, Anmeldung und Rollen, Hilfsfunktionen, Stile) auf Basis meiner Anforderungen.
  - **Inhalte:** Beschreibungen und Anleitungen der Beispiel-Spiele, Seed-Skript und die Genre-Illustrationen (SVG).
  - **Beratung:** Hilfe beim Projekt-Setup (SvelteKit-Optionen, MongoDB-Anbindung, `.env`, Netlify) und bei Fehlermeldungen.
- **Eigene Leistung (Abgrenzung):** Ideenfindung, Problemraum, Personas, Skizzen, Mockups und die Entscheidung für den Ablauf, Einarbeitung der Kommentare, Einrichtung von Projekt, MongoDB Atlas, GitHub und Netlify, Einfügen und Testen des Codes im Browser, Rückmeldungen und Korrekturwünsche, Auswahl der 42 Spiele, Prüfung der Anleitungen gegen die Originalregeln, Bereitstellung der Spielbilder, Vorgaben für das Aussehen (dunkles Design, bewegter Hintergrund, Lesbarkeit) und das Verhalten (Gast, Mitglied, Admin)

### 6.2 Vorgehen mit KI

- **Arbeitsablauf & Aufgabenverteilung:** Ich habe Anforderungen und Unterlagen im Chat bereitgestellt. Die KI erzeugte Code und Dokumente, ich fügte sie ins VS-Code-Projekt ein, testete lokal und auf Netlify und meldete Fehler oder Änderungswünsche mit Screenshots zurück. Es wurde in kleinen Schritten iteriert (Updates mit jeweils wenigen geänderten Dateien). Gegen Ende des Projekts habe ich der KI über die Claude-Desktop-App Zugriff auf meinen lokalen Projektordner gegeben. So konnte sie kleinere Anpassungen direkt in den Dateien vornehmen, z. B. die zwei Verbesserungen aus der Evaluation und Ergänzungen im README. Die Änderungen habe ich danach geprüft und selbst committet. Auf die Datenbank hatte die KI keinen Zugriff.
- **Prompt-Vorgehen & Kontext:** Kontext bestand aus meinen Dokumenten (Ideenfindung, PDF-Vorlagen, Anforderungen, Skizzen, Mockups), Screenshots von Fehlern und der App sowie kurzen Änderungswünschen. Beispiel: «Ich möchte, dass man ohne Anmeldung nur Spiele suchen kann, aber keine Notizen hinzufügen oder Spiele ändern kann.»
- **Konfiguration & Werkzeuge:** Keine projektspezifische Agenten-Konfiguration und keine Kontextdateien im Repository. Gegen Ende wurde die Claude-Desktop-App mit Zugriff auf den lokalen Projektordner verwendet, zudem die Figma-Anbindung, um das Mockup einzusehen.
- **Prüfung & Überarbeitung:** Der Code wurde von mir im Browser getestet (Gast, Mitglied, Admin). Fehler (z. B. nicht mehr unterstütztes `$lib`, schlecht lesbarer Text, falsche Darstellung «2–2») wurden gemeldet und korrigiert. Spielregeln und Beschreibungen sind in eigenen Worten formuliert; Ich habe die Anleitungen der Spiele mit den Originalregeln verglichen. Diese stimmen überein, sind jedoch etwas gekürzt da sonst die ganze Seite zu unübersichtlich werden würde. Original-Spielbilder wurden aus Urheberrechtsgründen nicht von der KI erzeugt oder kopiert.

### 6.3 Reflexion

- **Nutzen:** Die KI hat mir vor allem Zeit gespart. Code, Dokumentationsstruktur, Testunterlagen (Testaufgaben, Protokoll, Feedback Grids) und die Auswertung der Usability-Tests als Issue Map entstanden deutlich schneller, als ich es allein geschafft hätte. Hilfreich war auch, dass die KI den Aufwand von Verbesserungen einschätzen konnte. So habe ich nach dem Test bewusst nur Prio 1 und 2 umgesetzt, weil sie wenig Code betreffen und die Dokumentation konsistent bleibt.
- **Grenzen:** Die KI kennt meine App und meine Absichten nur so weit, wie ich sie beschreibe. Mehrmals hat sie Annahmen getroffen, die ich korrigieren musste, z. B. «Spieleabend eintragen» statt «Spiel eintragen» oder zu ausführliche und unpassend formulierte Texte. Den Code konnte die KI nicht selbst im Browser testen, und Screenshots aus Figma musste ich selbst exportieren. Die wichtigsten Erkenntnisse kamen nicht von der KI, sondern aus den Usability-Tests: Dass die Spielkarte nicht klickbar ist oder man nach der Anmeldung den Ablauf verliert, hat erst das Verhalten echter Testpersonen gezeigt.
- **Risiken & Qualitätssicherung:** Das grösste Risiko ist, Code und Texte zu übernehmen, ohne sie zu verstehen oder zu prüfen. Deshalb habe ich alle Änderungen selbst in der App getestet (als Gast, Mitglied und Admin), die Anleitungen mit den Originalregeln verglichen und die Codeverweise in der Dokumentation kontrolliert. Zugangsdaten wie die `.env`-Datei und das Admin-Passwort stehen weder im Repository noch in der Dokumentation. Die Testpersonen sind anonymisiert. Die Verantwortung für das Ergebnis liegt bei mir.
- **Fazit & Learnings:** KI ist für mich ein starkes Werkzeug zum Umsetzen und Strukturieren, ersetzt aber weder eigenes Testen noch das Feedback echter Nutzender. Beim nächsten Projekt würde ich das Mockup früher erstellen. Hier entstand es erst nach einem grossen Teil der Umsetzung. Zudem würde ich früher mit Testpersonen testen, damit Verbesserungen noch ohne grosse Anpassungen an der Dokumentation umgesetzt werden können.

## 7. Anhang

**Quellen und Lizenzen**

| Inhalt | Quelle / Link | Lizenz bzw. Nutzungsbedingungen |
|---|---|---|
| SvelteKit / Svelte | https://svelte.dev | MIT |
| Bootstrap 5 | https://getbootstrap.com | MIT |
| MongoDB Node.js Driver | https://www.mongodb.com | Apache 2.0 |
| Genre-Illustrationen (`static/genres/*.svg`) | Eigene Erstellung (mit KI-Unterstützung) | eigene Arbeit |
| Spielbilder (`static/games/*.png`) | https://pixabay.com/images/search/ | Pixabay-Lizenz, ohne Namensnennung nutzbar |
| Spieltitel | Nur als Titel genannt. Die Marken gehören den jeweiligen Rechteinhabern. Beschreibungen und Anleitungen sind in eigenen Worten verfasst. | – |
| Emoji | Darstellung durch das System des Endgeräts | – |


