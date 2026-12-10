# Studierendenwerk Paderborn – Finanzanalyse & Forecast 2026

**Eigenständiges Portfolio-Projekt | Financial Controlling · Business Intelligence · 2023–2026**

Analyse der Ertrags- und Aufwandsentwicklung des Studierendenwerks Paderborn anhand veröffentlichter Geschäftsberichte. Ein eigenes Basisszenario für 2026 ergänzt die historischen Ist-Daten. Das interaktive Power-BI-Dashboard verbindet finanzielle Kennzahlen mit einer strukturierten Datenaufbereitung.

## Ergebnisse

Alle Beträge in T€ (1 T€ = 1.000 €).

| Jahr | Gesamterträge | Gesamtaufwendungen | Jahresüberschuss | Status |
|---|---:|---:|---:|---|
| 2023 | 26.499 | 23.481 | 3.018 | Ist |
| 2024 | 26.033 | 24.804 | 1.229 | Ist |
| 2025 | 25.982 | 24.901 | 1.081 | Ist |
| 2026 | 26.207 | 25.345 | 862 | Eigene Prognose |

Im Basisszenario 2026 steigen die Erträge gegenüber 2025 um 225 T€ (+0,87 %), die Aufwendungen um 444 T€ (+1,78 %). Der Jahresüberschuss sinkt dadurch um 219 T€ (−20,26 %). Die prognostizierten Personalaufwendungen bilden mit rund 42,6 % den größten Aufwandsblock.

## Vorgehen und Kompetenzen

- Auswertung veröffentlichter Gewinn- und Verlustrechnungen sowie Lageberichte
- Aggregation und Vergleich von Finanzkennzahlen; Analyse wesentlicher Einflussfaktoren
- Treiberbasierte Ergebnisprognose auf Basis expliziter Annahmen
- Tabellenaufbereitung mit Excel-kompatiblen Tabellen und Power Query: Datentypen, Unpivot, Append, Ausschluss von Summenzeilen
- Datenmodellierung mit einer Jahresdimension und 1:n-Beziehungen
- Interaktives Power-BI-Reporting mit KPI-Karten, Säulendiagrammen, Donut-Chart und Jahres-Slicer
- Trennung historischer Daten und Prognose durch Status und Farben

## Dateien

| Datei | Inhalt |
|---|---|
| [Excel-Datenbasis](data/STWPB%20ANALYSE%20JAHRESABSCHLUSS.xlsx) | Aufbereitete Daten und Formeln; Excel-Tabellen für Power BI |
| [Original.ods](data/Original.ods) | Unveränderte übermittelte Arbeitsdatei |
| [Power-BI-Vorlage](power-bi/STWPB%202026%20PROGNOSE.pbit) | Einseitiges interaktives Dashboard und Datenmodell |
| [Methodik](docs/Methodik.md) | Aggregationslogik, Prognoseannahmen, Qualitätssicherung |
| [Datenquellen](docs/Datenquellen.md) | Geschäftsberichte, Seitenangaben und Quellenabgrenzung |
| [Power-BI-Anleitung](docs/Power-BI-Anleitung.md) | Lokale Einrichtung und Veröffentlichungshinweise |

## Power BI öffnen

Excel-Datei lokal speichern, PBIT in Power BI Desktop öffnen und den ursprünglichen Dateipfad auf die mitgelieferte XLSX-Datei ändern (siehe Anleitung). Eine PBIT-Datei enthält die Vorlage, nicht die importierten Daten. Die Einrichtung wurde anhand des gespeicherten Modells vorbereitet; ein vollständiger Refresh in Power BI Desktop konnte hier nicht ausgeführt werden.

## Abgrenzung

Unabhängiges Lern- und Portfolio-Projekt, nicht im Auftrag des Studierendenwerks erstellt. Keine offizielle Wirtschaftsplanung; die 2026-Werte sind eigene Schätzungen. Die Organisation erfüllt einen sozialen Auftrag, daher ist der Jahresüberschuss nicht alleiniger Maßstab ihrer Leistung. Alle Rechte an fremden Berichten und Kennzeichen verbleiben bei den jeweiligen Rechteinhabern. Vor öffentlicher Freigabe müssen Logo, Bildmaterial und lokale Pfadangaben in der PBIT geprüft bzw. entfernt werden.
