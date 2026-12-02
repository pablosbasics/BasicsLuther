# Martin Luthers Predigten – Datenbank und Website

252 Predigten Martin Luthers (77 deutsch, 175 englisch), 1518–1546, nach Datum geordnet.
Jede Predigt als PDF, im Browser lesbar und mit Vorlese-Funktion.

## Inhalt des Pakets

```
index.html                     die Website (eine Datei, keine Installation nötig)
pdf/                           ein PDF je Predigt, Dateiname = Nr_Datum_Sprache_Titel.pdf
daten/predigten.json           Register aller Predigten (Metadaten)
daten/predigten.csv            dasselbe als Tabelle (Semikolon-getrennt, öffnet in Excel)
daten/texte/teil-01…12.json    Volltexte, in 12 Teilen
daten/volltext.json            Volltext für die Suche
daten/nicht_aufgenommen.json   Einträge der Quellen, die bewusst nicht aufgenommen wurden (mit Grund)
daten/luther_predigten.sqlite  relationale Datenbank (Tabellen: predigten, absaetze,
                               sammlungen, quellen, kirchenjahr, Volltextindex "volltext")
```

## Als eigene Website online stellen (kostenlos)

**Am einfachsten – Netlify Drop**
1. ZIP entpacken.
2. https://app.netlify.com/drop im Browser öffnen.
3. Den entpackten Ordner (der `index.html` enthält) auf die Seite ziehen.
4. Netlify zeigt sofort eine Adresse wie `https://…netlify.app` – diesen Link an Freunde schicken.
   Mit einem kostenlosen Konto bleibt die Seite dauerhaft bestehen und bekommt einen eigenen Namen.

**GitHub Pages**
1. Neues öffentliches Repository anlegen, alle Dateien dieses Ordners hochladen.
2. Settings → Pages → Branch „main“, Ordner „/ (root)“ → Save.
3. Nach ein bis zwei Minuten ist die Seite unter `https://<name>.github.io/<repo>/` erreichbar.

## Lokal ansehen

Ein Doppelklick auf `index.html` reicht nicht, weil der Browser Dateien vom eigenen Rechner
nicht nachladen darf. Stattdessen im Ordner ein Terminal öffnen und

```
python -m http.server 8000
```

starten, dann http://localhost:8000 öffnen.

## Vorlesen

Die Website nutzt die Sprachausgabe des Geräts (Windows: z. B. „Microsoft Katja“, Edge: „Natural“-Stimmen,
Mac/iPhone: „Anna“). Ein Klick auf einen Absatz liest ab dort vor. Innerhalb von Claude steht zusätzlich
eine Claude-Stimme zur Verfügung.

## Quellen

- J. N. Lenker (Hg.), Luther’s Church Postil, 8 Bde., Minneapolis 1904–1909 (gemeinfrei),
  digital: lutheranlibrary.org, aufbereitet in github.com/josuevbroque/kirchenpostille
- Martin Luther, „Predigten durch ein Jahr“, Projekt Gutenberg-DE
- glaubensstimme.de (Texte nach Luthers Volksbibliothek, Lomler u. a.)

Jede Predigt nennt in der Website und im PDF ihre genaue Fundstelle.
