# Methodik und Qualitätsprüfung

## 1. Historische Daten (2023–2025)
2023 und 2024 wurden der GuV 2024 entnommen, 2025 der GuV 2025. Die Vorjahresspalten sind zur Kontrolle heranzuziehen. Die Werte werden in T€ und Aufwand als positiver Betrag geführt. Die hier definierten Gesamterträge und Gesamtaufwendungen sind eigene Bruttoaggregate, nicht die GuV-Position „Gesamtleistung“.

- Erträge: Umsatzerlöse, Sozialbeiträge, Zuschüsse, sonstige betriebliche Erträge plus Finanzerträge, Auflösung von Sonderposten.
- Aufwendungen: Personal, Material und bezogene Leistungen, Bruttoabschreibungen, übrige betriebliche Aufwendungen, Zinsen und Steuern.
- Jahresüberschuss = Gesamterträge − Gesamtaufwendungen. Die Einstellung in Gewinnrücklagen erfolgt erst danach; Bilanzgewinn und Jahresüberschuss sind nicht gleich.
- Durchschnittliche jährliche absolute Veränderung = (2025 − 2023)/2. Prozentuale Veränderung = arithmetisches Mittel der beiden jährlichen Wachstumsraten, kein CAGR.

**Vergleichbarkeit 2024:** Im Bericht 2024 ergeben sich 345 T€ sonstige betriebliche Erträge und 1.393 T€ sonstige betriebliche Aufwendungen. Der Bericht 2025 weist für das Vorjahr 351 bzw. 1.399 T€ aus. Der Unterschied beträgt je 6 T€ und ändert den Jahresüberschuss nicht. Die Datenbasis nutzt für 2024 die ursprüngliche Darstellung des Geschäftsberichts 2024.

## 2. Basisszenario 2026
Die Prognose wurde als eigene treiberbasierte Schätzung erstellt, nicht als statistisch validiertes Vorhersagemodell. Historische Veränderungen dienen der Orientierung. Annahmen sind feste Szenariowerte; die Summen und das Ergebnis werden in der XLSX berechnet.

| Position | 2025 T€ | 2026 T€ | Änderung | Annahme |
|---|---:|---:|---:|---|
| Umsatzerlöse | 12.989 | 13.046 | +0,44 % | Mehr Mieteinnahmen, leicht geringere Gastronomieerlöse |
| Sozialbeiträge | 4.608 | 4.776 | +3,65 % | Ganzjähriger Beitragseffekt, rückläufige Studierendenzahl |
| Zuschüsse | 6.275 | 6.275 | 0,00 % | Konstante Summe als Modellannahme |
| Sonstige Erträge und Zinsen | 782 | 782 | 0,00 % | Konstanter Ansatz bei unsicherer Zins- und Liquiditätsentwicklung |
| Sonderpostenauflösung | 1.328 | 1.328 | 0,00 % | Konstanter Ansatz mangels Detailplanung |
| Personalaufwand | 10.481 | 10.795 | +3,00 % | Tarif- und Abgabeneffekte |
| Material und Leistungen | 9.003 | 9.078 | +0,83 % | Kostendruck, teilweise durch günstigere Gasbeschaffung kompensiert |
| Abschreibungen | 3.352 | 3.369 | +0,51 % | Möglicher Investitionseffekt |
| Übrige Aufwendungen, Zinsen, Steuern | 2.065 | 2.103 | +1,84 % | Allgemeine Kostensteigerung |

Der Ansatz von +0,50 % für Abschreibungen wurde auf ganze T€ gerundet; aus den gerundeten Beträgen ergeben sich +0,51 %. Die Originaldatei bleibt unverändert. Die XLSX rekonstruiert Tabellen und Formeln aus den gelieferten Daten. Die im Original enthaltenen Begründungstexte sind Annahmen; dort genannte spezifische Mietanpassungen, HSHL-Zuwächse und Zinsentwicklungen wurden nicht vollständig anhand externer Belege geprüft.

Die offizielle Einschätzung im Lagebericht 2025 (S. 48–49) erwartet u. a. weniger Studierende infolge G8/G9, ungefähr gleichbleibende Gastronomie- und Wohnerlöse, allgemeine Kostensteigerungen, günstigere Gasbeschaffung und ein merklich geringeres Ergebnis. Das eigene Szenario weicht in Einzelannahmen bewusst davon ab. Der Bericht nennt keine Bestätigung der hier errechneten 862 T€.

## 3. Sensitivität (isolierte Beispiele, keine weiteren Prognosen)
- 1 % geringere Umsatzerlöse gegenüber dem Modell: etwa −130 T€ Ergebnis.
- 1 % höhere Personalaufwendungen: etwa −108 T€ Ergebnis.
- 5 % geringere Zuschüsse: etwa −314 T€ Ergebnis.
Alle übrigen Größen bleiben rechnerisch unverändert; Effekte können in Wirklichkeit zusammenhängen.

## 4. Technische Modellprüfung
Die gelieferte PBIT enthält acht Tabellen, darunter Dim_Jahr, Erträge Gesamt, Aufwendungen Gesamt und Jahresabschluss. Drei Beziehungen verbinden die aggregierten Faktentabellen bzw. Jahresabschluss mit Dim_Jahr über Jahr. Die Abfragen entfernen Summenzeilen vor dem Append. Die Vorlage enthält eine Seite „Übersicht“ (1920 × 1080) und konfigurierte Slicer-Interaktionen: KPIs und Aufwandstruktur reagieren auf die Auswahl; historische Säulen bleiben ungefiltert.

Die Beträge und Summen wurden anhand der bereitgestellten ODS sowie der beiden GuV-Tabellen nachgerechnet. Kein Ausführungstest in Power BI Desktop, keine Bestätigung der Aktualität des Logos und keine vollständige Prüfung aller Forecast-Einflussfaktoren. Die in der Vorlage gespeicherten lokalen Quellpfade müssen vor einem öffentlichen Release neutralisiert werden.
