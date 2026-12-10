# Inspiratieboom TPZ Midden-Nederland, versie voor de website

Opgesteld door Anneloes Bork.

Deze versie toont alleen de boom met alle blaadjes. Er is geen invoerscherm en er is geen server nodig. De blaadjes staan in het bestand `blaadjes.xlsx`.

## Wat zit erin
- `index.html` de boom
- `blaadjes.xlsx` de blaadjes, nu leeg (alleen de kopregel)
- `.nojekyll` een leeg bestand dat GitHub Pages nodig heeft, niet weggooien

## Eenmalig op GitHub zetten
1. Maak op github.com een nieuwe repository, met de naam `inspiratieboom`, op Public.
2. Kies Add file, Upload files. Sleep alle bestanden uit deze map erin (ook `.nojekyll`, als je computer die laat zien) en kies Commit changes.
3. Ga naar Settings, Pages. Kies bij Source: Deploy from a branch, branch `main`, map `/ (root)`, en Save.
4. Na ongeveer een minuut staat de boom op `https://JOUW-GEBRUIKERSNAAM.github.io/inspiratieboom/`.

## Op tpz-midden.nl zetten
Link naar het adres hierboven, of zet in WordPress een Aangepaste HTML blok met:

    <iframe src="https://JOUW-GEBRUIKERSNAAM.github.io/inspiratieboom/" title="Inspiratieboom" style="width:100%;height:900px;border:0" loading="lazy" allowfullscreen></iframe>

## Elke maand bijwerken
1. Open `blaadjes.xlsx`, vul onderaan nieuwe regels in (Tak, Wat is er verbeterd?, Datum, Organisatie, Toelichting) en sla op. Voeg nieuwe blaadjes altijd onderaan toe, dan blijven bestaande blaadjes op hun plek zitten.
2. Op GitHub: Add file, Upload files, sleep het nieuwe `blaadjes.xlsx` erin (zelfde bestandsnaam) en kies Commit changes.
3. Na een paar minuten is de boom bijgewerkt. Soms duurt het tot 10 minuten voordat GitHub het doorgeeft.

Kolom Tak: kies uit de keuzelijst (Markeren, Proactieve zorgplanning, Coördinatie en continuïteit van zorg, Ondersteuning complexe casuistiek). De kolom Al gegroeid? wordt hier niet gebruikt, alle blaadjes staan in de boom.

## Let op
- Alleen de tekst die je in het Excelbestand zet, komt openbaar op internet. Zet er dus geen namen van patiënten of andere persoonsgegevens in.
- Het bestand openen door erop te dubbelklikken op je eigen computer werkt niet. Open de boom via het GitHub-adres.
- De pagina leest het Excelbestand met een bibliotheek van cdnjs.cloudflare.com en gebruikt lettertypen van Google Fonts. Dat is bij de meeste websites geen probleem.
- Getest met een nagebootste Excel-bibliotheek, niet met de echte. Controleer na het eerste keer live zetten of de blaadjes verschijnen.
- Als Excel niet wilt, kan het ook met `blaadjes.json` (het bestand dat Exporteer blaadjes in de Groeiboom-tool maakt). Het Excelbestand heeft voorrang.

## Naam later wijzigen
- Alleen de titel op de pagina: pas in `index.html` het woord Inspiratieboom aan (staat bovenaan in de kop). Het webadres blijft hetzelfde.
- Ook het webadres: hernoem de repository via Settings, General. Het oude adres stuurt dan niet door, dus pas de link of iframe op tpz-midden.nl aan.
