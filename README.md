# BohnenWerk GmbH – Website und Vertriebs-Dashboard

Erfundene Firma für den Kurs Prozessautomatisierung und KI-Integration (PKI), Franklin Institut.

Veröffentlicht mit GitHub Pages: https://stefan627932.github.io/Bohnenwerk-Dashboard/

## Was ist was?

| Datei | Was es ist | Wer sieht sie? |
|---|---|---|
| `index.html` | **Startseite** der BohnenWerk GmbH mit Lieferversprechen, Link zu den Preisen und zum Dashboard | Kunden |
| `preise.html` | **Preisseite** mit den drei Abo-Größen Klein, Mittel, Groß (Beispielpreise) | Kunden |
| `dashboard.html` | **Vertriebs-Dashboard** mit den Kacheln Leads offen, Wert offen und Angebote | Vertriebsleitung |
| `daten.json` | **Daten für das Dashboard** (Stand und Anzahl/Summe je Status). Nur diese Datei ändern, wenn sich die Zahlen ändern | Dashboard liest sie |
| `README.md` | Diese Übersicht | Nur im Repository sichtbar |

## Wichtig

- Die Dateinamen nicht ändern: Die Seiten verlinken einander über genau diese Namen.
- `index.html` muss so heißen, sonst ist die Startseite nicht erreichbar.
- `dashboard.html` und `daten.json` müssen im selben Ordner liegen.
