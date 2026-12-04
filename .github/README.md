# mm.api · CMD Breda

Haal live data van internet (het weer, de positie van het ruimtestation, luchtkwaliteit, aardbevingen…) en gebruik die getallen voor geluid, beeld of een servo op je Arduino. In **Max** of gewoon **in de browser**.

Deze repo is voor studenten van CMD Breda (Creative Technology). Het origineel is [dinggoo/mm.api](https://github.com/dinggoo/mm.api) van Mark Meeuwenoord.

## Begin hier

📄 **[Tutorial voor beginners (PDF)](tutorial/Tutorial_web-API_beginners_NL.pdf)**: stap voor stap, zonder voorkennis.

Liever op je scherm? Download de repo en open `tutorial/index.html` in je browser.

## Downloaden

1. Klik hierboven op de groene knop **Code** en daarna op **Download ZIP**.
2. **Pak het ZIP-bestand uit.** Werk nooit vanuit de ZIP zelf: dan kan Max of VS Code de bestanden niet vinden.
3. Zet de map `mm.api-main` op een vaste plek, bijvoorbeeld in *Documenten*.

Ken je Git? Dan kan ook: `git clone https://github.com/CMD-Breda-Avans/mm.api.git`

## Kies je route

| Route | Map | Wat doe je? | Nodig |
|---|---|---|---|
| **A · In Max** | [`mm.APIs/mm.v8_simple_starter`](mm.APIs/mm.v8_simple_starter) | Data ophalen in Max en de getallen gebruiken voor geluid, video of Jitter. Open `mm.v8_simple_starter_NL.maxpat`. | Max 9.2 of nieuwer |
| **A + Arduino** | [`mm.APIs/mm.issAPI`](mm.APIs/mm.issAPI) | De positie van het ISS naar een servo op je Arduino (hoofdstuk 3b van de tutorial). | Max 9+, Arduino |
| **B · In de browser** | [`mm.APIs/mm.web_API`](mm.APIs/mm.web_API) | Een webpagina die data ophaalt en een servo of led op je Arduino aanstuurt. Open `index_nl.html` via Live Server. | Chrome of Edge, VS Code |

Werkt dat? Dan kun je verder met de andere patches in [`mm.APIs/`](mm.APIs) (advanced, zie hoofdstuk 6 van de tutorial):
`mm.v8_API_NL` (de grote broer van de simple starter), `mm.v8_REST_starter` (ook data versturen), `mm.uvAPI` (werken met een API-key), `mm.moon_API` en `mm.NASA_FireballAPI`.

## Spelregels

- **API-keys nooit op GitHub.** Een API-key is een geheime code. Zet hem in een eigen `keys.json` naast de patch (kopie van `keys.example.json`). Dat bestand staat in `.gitignore` en gaat dus nooit mee.
- **Vraag niet te vaak.** Elke paar seconden is voor het ISS prima, voor het weer is elke minuut genoeg. Anders word je (tijdelijk) geblokkeerd.
- **Bedrading alleen met de USB-kabel los.** Een led altijd met een weerstand. Meer dan één kleine servo? Gebruik een aparte voeding.

## Vast?

Kijk eerst in hoofdstuk 5 van de tutorial (*Problemen oplossen*). Kom je er niet uit, maak dan een screenshot van wat je ziet (en van de Max Console of de browser-console, <kbd>F12</kbd>) en neem die mee naar je docent.

---

Deze fork wordt bijgewerkt vanuit [dinggoo/mm.api](https://github.com/dinggoo/mm.api). Daar staat ook de Engelse uitleg ([README](https://github.com/dinggoo/mm.api#readme)). Licentie: MIT.
