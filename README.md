# Stimmzettel & Wahlkommission · Die Linke

Offline-Werkzeug für Wahlen nach der **Wahlordnung der Partei Die Linke** (Fassung Oktober 2024).

## Nutzung
`index.html` im Browser öffnen (Download oder GitHub Pages). Keine Installation, kein Internet nötig.

### 1. Ausfüllbaren Druck erstellen
Blanko-Stimmzettel auf Vorrat: Wahl wählen, Anzahl potentieller Bewerber (3/5/10 oder frei bis 20), Anzahl Stimmzettel.
4 Stimmzettel pro A4-Seite (A6), ab 11 Zeilen 2 pro Seite (A4 quer).

### 2. Wahl live (für die Wahlkommission)
Einrichtung → je Wahlgang: Bewerber → Stimmzettel → Stimmabgabe → Auszählung → Ergebnis → Protokoll
- Stimmzettel mit Namen drucken **oder** vorhandene Vordrucke nutzen (dann Ausfüll-Anleitung statt Druck)
- Nein-Spalte nach § 8 Abs. 5, Ja-Stimmen-Grenze nach § 8 Abs. 4
- Auszählung jedes Stimmzettels mit automatischer Ungültig-Erkennung (§ 9 Abs. 2) oder Summen-Eingabe mit Plausibilitätsprüfung
- Mehrheiten nach § 10 (absolut, einfach, Viertel-Quorum, erhöhtes Quorum); Änderung per GO-Antrag je Wahlgang (§ 2 Abs. 3, nur vor der Stimmabgabe)
- Stimmengleichheit → Stichwahl, in der Stichwahl → Los (§ 11 Abs. 3); unbesetzte Plätze → Optionen nach § 12
- Quotierung: Wahlgang Frauen-Plätze, dann verbleibende Plätze (§ 6)
- Ersatzdelegierte (§ 11 Abs. 2), Annahme der Wahl (§ 13 Abs. 1), Protokoll mit Unterschriftsfeldern (§ 13 Abs. 2)

Nicht automatisch geprüft: Mandatsträger-Höchstzahl bei Partei-/Landesvorstand (§ 11 Abs. 4, § 12 Abs. 3).

## Datenschutz
Alles läuft lokal im Browser, keine Datenübertragung. Eine laufende Wahl wird im Browser zwischengespeichert – nach der Wahl im Startmenü „Alle Wahldaten löschen“.
**Keine Wahldateien (JSON) oder PDFs mit Namen ins Repository committen.**

## Hinweis
Das Programm unterstützt die Wahlkommission, ersetzt aber nicht ihre Verantwortung. Satzung und Versammlungsbeschlüsse gehen vor.
