# Snob Scanner

Eigen tijdlijnspel op basis van de Snob 2000 (editie 2025, top 100) met een
eigen QR-scanner zonder trackers.

## Bestanden

- `index.html`: de scanner-app. Scant een kaartje met de camera en speelt het
  nummer via Spotify af zonder titel te tonen. Praat alleen met Spotify.
- `kaartjes.pdf`: 98 printbare kaartjes (QR voorkant, jaartal achterkant).
  Dubbelzijdig printen, spiegelen langs de lange zijde, op 100%.
- `speelbord.html`: digitale versie van het spel met scoretafel (los te openen).
- `tools/songs.py` en `tools/make_pdf.py`: brondata en generator van de PDF
  (`pip install reportlab`, dan `python3 tools/make_pdf.py`).

## Hosting

De app draait op GitHub Pages (https is nodig voor camera en Spotify-login).
Redirect URI in het Spotify-dashboard moet exact gelijk zijn aan het adres van
de app, inclusief de slash aan het eind.

## Gebruik

1. Open de app op je telefoon, vul de Spotify Client ID in en log in
   (Spotify Premium nodig).
2. Open Spotify op het apparaat waarop je wilt afspelen en speel kort iets af.
3. Kies het apparaat, tik op "Scan kaartje" en richt op de QR-code.
