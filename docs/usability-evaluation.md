# Usability-Evaluation – Protokolle und Issue Map

Getestete Version: Commit [04b5708](https://github.com/buechno1/GameNight/tree/04b5708) · Datum: 16.12.2026 · Vorgehen: moderiert, on-site, Think-aloud · Testpersonen anonymisiert (TP1, TP2)

Die Testaufgaben sind im [README, Kapitel 3.5](../README.md#35-validate) ausformuliert.

## Testperson 1 (TP1)

| Aufgabe | Gelöst | Zeit | Bemerkungen |
|---|---|---|---|
| 1 Spiel finden | ja | ca. 20–30 s | – |
| 2 Vorschlag lassen | ja | ca. 20–30 s | – |
| 3 Anleitung | ja | ca. 20–30 s | – |
| 4 Ergebnis speichern | ja | ca. 20–30 s | War nicht angemeldet. Nach der Anmeldung landete er auf der Startseite statt wieder beim Spiel. Hat das Spiel wieder gefunden und das Ergebnis gespeichert. |
| 5 Gewinner / Meistgespielt | ja | ca. 20–30 s | – |

**Feedback Grid**

| + Was hat gut funktioniert / gefallen? | – Was hat nicht funktioniert / gestört / gefehlt? |
|---|---|
| Filtern vor dem Zufalls-Generator. Das UI («cool»). Alle Aufgaben schnell gelöst. | Nach der Anmeldung beim Ergebnis-Erfassen Weiterleitung auf die Startseite, Spiel und Schritt «Ergebnis» gehen verloren. |
| **! Neue Ideen / Anforderungen** | **? Was war unklar?** |
| Rangliste nach Spiel filtern. Ganze Spielkarte antippen, um das Spiel zu öffnen. | – |

## Testperson 2 (TP2)

| Aufgabe | Gelöst | Zeit | Bemerkungen |
|---|---|---|---|
| 1 Spiel finden | ja | ca. 20 s | – |
| 2 Vorschlag lassen | ja | ca. 20 s | Wollte die Spielkarte antippen, um das Spiel zu öffnen. |
| 3 Anleitung | ja | ca. 20 s | «Spiel starten» passt nicht: wollte zuerst die Erklärung lesen. |
| 4 Ergebnis speichern | ja | ca. 20 s | Nach der Anmeldung zurück auf die Spielseite, aber nur zum Schritt «Spiel starten», nicht zum Ergebnis. |
| 5 Gewinner / Meistgespielt | ja | ca. 20 s | – |

**Feedback Grid**

| + Was hat gut funktioniert / gefallen? | – Was hat nicht funktioniert / gestört / gefehlt? |
|---|---|
| Filter. Dass bereits einige Spiele vorhanden sind. Zufalls-Generator (sehr gefallen). Dass eine Anleitung enthalten ist. | Spielkarte nicht antippbar. Bezeichnung «Spiel starten», obwohl man zuerst die Anleitung lesen möchte. Nach der Anmeldung zurück zu «Spiel starten» statt zum Ergebnis. |
| **! Neue Ideen / Anforderungen** | **? Was war unklar?** |
| Spielkarte antippen, um das Spiel zu öffnen. | nichts |

## Eigene Beobachtung (Testleiter)

- Idee: Als Admin Spielbilder direkt auf der Website per Drag & Drop hochladen, statt sie im Projektordner `static/games/` abzulegen.

## Issue Map

Schweregrad: 0 = kein Problem, 1 = kosmetisch, 2 = klein, 3 = gross, 4 = Katastrophe.

| Arbeitsschritt | Fragestellung | Issue | Quelle | Schweregrad | Bewertung | Handlungsempfehlung |
|---|---|---|---|---|---|---|
| Spielsuche → Spiel öffnen | Spiel in unter 1 Minute finden? | Spielkarte ist nicht als Ganzes antippbar, nur über die Schaltfläche. | TP1, TP2 | 2 | Ändern, mittlere Priorität | Ganze Karte als Link zur Spielseite. |
| Spielseite → Anleitung | Anleitung verständlich? | Bezeichnung «Spiel starten» passt nicht, man will zuerst die Anleitung lesen. | TP2 | 2 | Ändern, mittlere Priorität | Umbenennen, z. B. «Anleitung anzeigen». |
| Spiel beenden → Anmelden | Ergebnis schnell und klar festhalten? | Nach der Anmeldung kein Rücksprung zum Schritt «Ergebnis» (TP1: Startseite, TP2: Schritt «Spiel starten»). | TP1, TP2 | 3 | Ändern, hohe Priorität | Rücksprung-Adresse inkl. Schritt an die Anmeldung übergeben und danach direkt zum Ergebnis des gleichen Spiels leiten. |
| Historie → Rangliste | Navigation / Statistik | Rangliste lässt sich nicht nach Spiel filtern. | TP1 | – (neue Anforderung) | Später umsetzen | Auswahl «Spiel» über der Rangliste. |
| Admin → Spiel bearbeiten | – | Bilder nur über den Projektordner hochladbar. | Testleiter | – (neue Anforderung) | Später umsetzen | Bild-Upload per Drag & Drop im Formular. |
