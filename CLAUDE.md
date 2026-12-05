# Leren: oefensite voor mijn zoon

Eén oefensite met een keuzemenu per onderwerp. Hij volgt mbo dierverzorging; de leerstof komt
uit de lessen (PowerPoint of Word van school). Nieuwe leerstof wordt een nieuw onderwerp of een
aanvulling op een bestaand onderwerp in dezelfde site.

## Opbouw

- `index.html` is de hele app: opmaak, gegevens (`SUBJECTS`) en logica in één bestand.
- `img/` honden (genummerd), `img/katten/` rassen, `img/kleuren/` vachtkleuren.
- Voortgang per onderwerp in de browser (`localStorage`, eigen sleutel per onderwerp) en, in de
  Claude-artifact, ook in de cloud. Verander een bestaande sleutel nooit: dan is zijn voortgang weg.
- Bronbestanden van de lessen staan in de vault: `Kennisbibliotheek/7-Persoonlijk/7b-Luke/`.

## Een onderwerp toevoegen

1. Lees de les uit (python-pptx voor tekst, tabellen en foto's met hun plek op de dia).
2. Foto's naar jpg, maximaal 720 px, witte achtergrond bij transparantie.
3. Voeg een blok toe aan `SUBJECTS`: titel, korte naam voor het tabblad, eigen sleutel, groepen en items.
4. Houd het simpel: één vraag per kaart, vier keuzes, foute kaarten komen terug.
5. Neem alleen op wat in de les staat; ontbreekt iets, meld het.

## Publiceren

- GitHub Pages: repository `hondenrassen-oefenen` (naam blijft, want de link is in gebruik).
- Claude-artifact "Hondenrassen oefenen": zelfde bestanden.

Schrijf Nederlands, kort en zonder gedachtestreepjes.
