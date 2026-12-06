# Herold — Architektur (arc42)

Architekturdokumentation von Herold, gegliedert nach der **arc42**-Vorlage (Version 9.0, Juli 2025). Jedes Kapitel steht in einer eigenen Datei; dieses Dokument ist der Einstiegspunkt: Es stellt die Struktur vor und verzeichnet alle Kapitel.

Referenzvorlage: <https://arc42.org/>. Eine lokale Markdown-Kopie der Vorlage liegt unter [`arc42-template-EN-withhelp-gitHubMarkdown/`](arc42-template-EN-withhelp-gitHubMarkdown/) (per gitignore ausgeschlossen); sie bleibt in der englischen Originalfassung. Hintergrundlektüre: Hruschka & Starke, *SW-Arch kompakt* (lokales PDF in diesem Verzeichnis).

> Hinweis zur Kapitelzuordnung: In arc42 9.0 sind die älteren Kapitel *Technische Konzepte* und *Typische Strukturen, Muster und Abläufe* früherer Ausgaben in **Kapitel 8 — Querschnittliche Konzepte** zusammengeführt.

---

## Konventionen

- Eine Datei je arc42-Kapitel, benannt nach dem Muster `A<NN>-<title>.md` (`A01` … `A12`). Das Präfix `A` kennzeichnet die Datei als Teil der Architekturdokumentation, analog zu den Bausteincodes in [`../spec/`](../spec/) (`P1`, `F2`, …).
- Überschriften innerhalb der Dateien verwenden die schlichte arc42-Nummerierung (`# 1`, `## 1.1`, …), nicht das Dateipräfix.
- Sprache: Deutsch; Code, Code-Kommentare und UI-Texte bleiben Englisch. Details auf Implementierungsebene (Dateipfade, Klassennamen, Bibliotheks-APIs, SQL, Codecs) gehören hierher — im Gegensatz zu [`../spec/`](../spec/), das implementierungsfrei ist.

## Statuslegende

| Symbol | Bedeutung |
|--------|---------|
| 🛠 | Gerüst — nur Überschriften, noch kein Inhalt. |
| 🟡 | Teilweise — Inhalt übernommen oder in Arbeit. |
| ✅ | Ausgearbeitet. |

---

## Kapitelverzeichnis

| # | Titel | Status | Datei |
|---|-------|--------|------|
| 1 | Einführung und Ziele | ✅ | [`A01-einfuehrung-und-ziele.md`](A01-einfuehrung-und-ziele.md) |
| 2 | Randbedingungen | ✅ | [`A02-randbedingungen.md`](A02-randbedingungen.md) |
| 3 | Kontextabgrenzung | ✅ | [`A03-kontextabgrenzung.md`](A03-kontextabgrenzung.md) |
| 4 | Lösungsstrategie | ✅ | [`A04-loesungsstrategie.md`](A04-loesungsstrategie.md) |
| 5 | Bausteinsicht | ✅ | [`A05-bausteinsicht.md`](A05-bausteinsicht.md) |
| 6 | Laufzeitsicht | ✅ | [`A06-laufzeitsicht.md`](A06-laufzeitsicht.md) |
| 7 | Verteilungssicht | ✅ | [`A07-verteilungssicht.md`](A07-verteilungssicht.md) |
| 8 | Querschnittliche Konzepte | ✅ | [`A08-querschnittliche-konzepte.md`](A08-querschnittliche-konzepte.md) |
| 9 | Architekturentscheidungen | ✅ | [`A09-architekturentscheidungen.md`](A09-architekturentscheidungen.md) |
| 10 | Qualitätsanforderungen | ✅ | [`A10-qualitaetsanforderungen.md`](A10-qualitaetsanforderungen.md) |
| 11 | Risiken und technische Schulden | ✅ | [`A11-risiken-und-technische-schulden.md`](A11-risiken-und-technische-schulden.md) |
| 12 | Glossar | ✅ | [`A12-glossar.md`](A12-glossar.md) |
