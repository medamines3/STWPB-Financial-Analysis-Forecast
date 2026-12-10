# Power BI Desktop – Einrichtung

1. ZIP entpacken. Die Datei `data/STWPB ANALYSE JAHRESABSCHLUSS.xlsx` lokal speichern.
2. `power-bi/STWPB 2026 PROGNOSE.pbit` mit Power BI Desktop öffnen.
3. Wenn der lokale Quellpfad nicht gefunden wird: **Transform data → Data source settings → Change Source**. Die bereitgestellte XLSX auswählen. Falls nötig, in den fünf Quellabfragen den Source-Schritt ändern (Ertrag, Aufwendungen, Ertragsprognose, Aufwendungsprognose, Jahresabschluss).
4. **Close & Apply** und Daten aktualisieren. Die erforderlichen Tabellen Tabelle3, Tabelle4 und Tabelle6 sowie die Blattnamen Einnahmen und Aufwendungen wurden rekonstruiert. Die Spaltenüberschriften entsprechen dem gespeicherten Power-Query-Schema.
5. Die Jahresauswahl 2023–2026 testen. Für 2026 müssen 26.207 T€ Erträge, 25.345 T€ Aufwendungen und 862 T€ Überschuss erscheinen. Die historischen Diagramme sollen alle vier Jahre zeigen.
6. Als PBIX speichern, falls ein Bericht mit importierten Daten gewünscht ist.

## Vor öffentlicher Freigabe
Die Vorlage ist das unveränderte Original; sie enthält den ursprünglichen lokalen Windows-Dateipfad und eingebettete Hintergrundbilder. Pfad auf einen neutralen, dokumentierten Datenquellenparameter umstellen, sichtbare und ausgeblendete Marken-/Bildressourcen überprüfen und ggf. durch eigene neutrale Gestaltung ersetzen. Danach erneut als PBIT exportieren. Die bereitgestellten Geschäftsberichte werden lediglich verlinkt. Kein öffentlicher Upload der Vorlage vor dieser Prüfung.

Die PBIT-Struktur wurde geprüft, aber der Refresh konnte hier nicht mit Power BI Desktop getestet werden.
