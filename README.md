# Snob Scanner

Eigen muziek-tijdlijnspel met een eigen QR-scanner, zonder trackers.
Live: https://manzana020.github.io/snob-scanner/

## Stapels

| Stapel | Kaarten | Bestand |
|---|---|---|
| Snob 2000 (editie 2025, top 100) | 98 | `kaartjes.pdf` (QR = Spotify-zoeklink) |
| Rock 1964–2025 | 108 | `kaartjes-rock.pdf` |
| House 1986–2023 | 86 | `kaartjes-house.pdf` |
| Top 2000 (selectie uit editie 2025) | 103 | `kaartjes-top2000.pdf` |
| Disco · italo · space · nu-disco | 89 | `kaartjes-disco.pdf` |

Genrekaartjes hebben een QR-link naar de app (`#rock-12`), dus ook de gewone
telefooncamera start het nummer. Achterkant: ● voor iedereen, ●● liefhebbers,
●●● kenners. Jaartal = jaar van eerste release.

Printen: dubbelzijdig, spiegelen langs de lange zijde, op 100%.

## App

- Scan kaartje of Trek zonder kaartje (per stapel of alles door elkaar,
  optioneel alleen bekende nummers).
- Vastgelegde Spotify-tracks voor 307 kaarten: afspelen zonder zoeken, dus
  snel en zuinig met de Spotify-limiet. De overige kaarten worden live gezocht.
- Spelmodus: spelers, beurten, fiches (start 2, +1 voor artiest én titel,
  1 fiche = overslaan, 3 fiches = kaart kopen), vorige beurt herstellen, winnaar.
- Start ergens in het nummer, aftelring met automatische stop, Spoel door.
- Automatische update: de app ziet zelf dat er een nieuwe versie is.
- Noodmodus: als Spotify de app tijdelijk blokkeert (limiet), opent de app
  nummers in de Spotify-app zodat je door kunt spelen met een DJ.

## Spotify

App "Snob Scanner" in het Spotify-dashboard (Development Mode).
Redirect URI: https://manzana020.github.io/snob-scanner/
Premium nodig. Apps in Development Mode hebben een gedeelde limiet per account;
bij overschrijding blokkeert Spotify een tijd (soms uren).

## Bestanden in tools/

- `songs.py`, `decks.py`: kaartlijsten
- `pins.json`: vastgelegde Spotify-track-ID's per kaart
- `app-source.html` + `build_app.py`: broncode en bouwscript voor `index.html`
- `make_pdf.py` (Snob), `make_decks.py` (genres), `pdf_common.py`: PDF-generators
