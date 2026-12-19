# Elevator pitch

A card game for groups where you pitch yourself. Each card shows a picture and a question. You either **describe yourself** as the picture, or **tell a situation** that fits it. An optional timer of 30 or 60 seconds turns it into an elevator ride.

It is a variant of [Icebreakers](https://github.com/MarcusMedina/icebreakers) with the same card engine and the same 45 pictures, but new questions: each picture has two questions, so there are 90 cards.

English is the default, and Swedish is one tap away: the language button in the top right switches at once, and your choice is remembered.

Play it: https://marcusmedina.github.io/Elevatorpitch/

☕ [Buy me a coffee](https://ko-fi.com/marcusmedina)

## Run it yourself

Open `index.html` in a browser. Everything is in one file with no build step. The game only fetches the Figtree and Lilita One fonts from Google Fonts; offline, fallback fonts are used.

It works as GitHub Pages: set Pages to branch `main`, folder `/ (root)`.

## Several phones

Pick the number of players and type the same word on every phone. The word decides how the cards are split, so nobody gets the same card. The language does not affect the split, so players can use different languages.

Add a ready-made link per player at the end of the address:

| Part | Meaning |
| --- | --- |
| `kod-pizza` | shared word (`kod` = code) |
| `spelare-3` | number of players, 2–4 |
| `plats-2` | this player's position |
| `omgang-1` | round after a reshuffle |
| `tva-kort` | two cards per draw |
| `eng` / `sve` | English / Swedish |

Example: `index.html#kod-pizza-spelare-3-plats-2-sve`

## På svenska

Ett kortspel för grupper där du pitchar dig själv. Varje kort har en bild och en fråga. Du beskriver dig själv enligt bilden, eller berättar en situation som matchar bilden. Valfri timer på 30 eller 60 sekunder gör det till en hissfärd. Engelska är standard, och språkknappen uppe till höger byter till svenska.

## Licence

MIT, see [LICENSE](LICENSE).
