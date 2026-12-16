# Stimmzettel & Wahlkommission · Die Linke

Offline-Werkzeug für Wahlen nach der **Wahlordnung der Partei Die Linke** (Fassung Oktober 2024).

## Nutzung
`index.html` im Browser öffnen (Download oder GitHub Pages). Keine Installation, kein Internet nötig.

### 1. Ausfüllbaren Druck erstellen
Muster-Stimmzettel zum Ausfüllen (z. B. Druck vor der Sitzung): Wahl wählen oder offen lassen, Anzahl potentieller Bewerber (3/5/10 oder frei bis 20), Anzahl Stimmzettel. Leere Angaben werden als Linien gedruckt.
Querformat: 4 Stimmzettel pro A4-Seite (A6 quer) bis 10 Namen, 11–14 Namen 2 pro Seite, darüber 1 pro Seite.

### 2. Wahlprotokoll-Muster
Leeres Wahlprotokoll zum Vorab-Drucken: Wahlgänge (2–8) und Bewerberzeilen wählbar, Ankreuzfelder, Unterschriftsfelder.

### 3. Wahl live (für die Wahlkommission)
Einrichtung als Fragen Seite für Seite (Versammlung → Welche Wahl? → Plätze → Quotierung → Bewerber → Quorum Standard/Alternative → „Das braucht es zur Wahl“ → Prüfung) → je Wahlgang: Bewerber → Stimmzettel → Stimmabgabe → Auszählung → Ergebnis → Protokoll
- Stimmzettel mit Namen drucken **oder** vorhandene Vordrucke nutzen (dann Ausfüll-Anleitung statt Druck)
- Nein-Spalte nach § 8 Abs. 5, Ja-Stimmen-Grenze nach § 8 Abs. 4
- Auszählung jedes Stimmzettels mit automatischer Ungültig-Erkennung (§ 9 Abs. 2) oder Summen-Eingabe mit Plausibilitätsprüfung
- Mehrheiten nach § 10 (absolut, einfach, Viertel-Quorum, erhöhtes Quorum); Änderung per GO-Antrag je Wahlgang (§ 2 Abs. 3, nur vor der Stimmabgabe)
- Stimmengleichheit → Stichwahl, in der Stichwahl → Los (§ 11 Abs. 3); unbesetzte Plätze → Optionen nach § 12
- Quotierung: Wahlgang Frauen-Plätze, dann verbleibende Plätze (§ 6)
- Ersatzdelegierte (§ 11 Abs. 2), Annahme der Wahl (§ 13 Abs. 1), Protokoll mit Unterschriftsfeldern (§ 13 Abs. 2)

Zusätzlich berücksichtigt (abschaltbar in den Einstellungen): Kreissatzung KV Emsland (2025) – Einladungsfrist 14 Tage, Beschlussfähigkeit ab 5 Stimmberechtigten, GO-Anträge mit einfacher Mehrheit, Hinweise zu Vorstand und Rechnungsprüfung.

Nicht automatisch geprüft: Mandatsträger-Höchstzahl bei Partei-/Landesvorstand (§ 11 Abs. 4, § 12 Abs. 3).

## Datenschutz
Alles läuft lokal im Browser, keine Datenübertragung. Eine laufende Wahl wird im Browser zwischengespeichert – nach der Wahl im Startmenü „Alle Wahldaten löschen“.
**Keine Wahldateien (JSON) oder PDFs mit Namen ins Repository committen.**

## Hinweis
Das Programm unterstützt die Wahlkommission, ersetzt aber nicht ihre Verantwortung. Satzung und Versammlungsbeschlüsse gehen vor.
