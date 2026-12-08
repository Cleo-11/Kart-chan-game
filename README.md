# Kart Chan Block Blast

A block puzzle game with chibi-covered blocks. Plain static site: no build step.

## Deploy to Vercel
Option A (no terminal): unzip, then drag the folder onto https://vercel.com/new (or push it to a GitHub repo and import it there). Framework preset: "Other". Leave the build command empty.

Option B (CLI):
    npm i -g vercel
    cd kart-chan-block-blast
    vercel --prod

## Play
Drag the three pieces onto the 8x8 board. Fill a full row or column to clear it. Clearing several lines at once, or in consecutive moves, scores combo points. The game ends when none of the remaining pieces fit. Best score is saved in the browser.

Tip: on a phone, open the site and choose "Add to Home Screen". It gets the chibi as its app icon.

## Customise
- chibi.png is the block overlay. Swap it for any square PNG with a transparent background.
- The COLORS array at the top of the script in index.html sets the block colours.
