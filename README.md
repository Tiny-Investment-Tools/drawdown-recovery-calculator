# Drawdown Recovery Calculator

Day 6 of [Tiny Investment Tools](https://tinyinvestmenttools.xyz/). Put in what
an investment was worth at its high and what it's worth now, and see the gain
you need to get back to even and how long it might take.

Live at <https://tinyinvestmenttools.xyz/tools/recovery/>.

Losses and gains aren't mirror images: after a 50% fall, what's left has to
double. The calculator works the time out month by month at a steady return,
with optional monthly additions or withdrawals and inflation, and puts the
answer next to how long famous falls really took. All the maths runs in your
browser, and every input goes in the page address, so a link reproduces
exactly what you ran (`?d=50` works too, for a quick fall).

## What's here

- `web/index.html`, `web/app.js`, `web/app.css`: the whole calculator. Plain
  HTML, CSS and JavaScript, no framework, no libraries, no build step.
- The famous falls (`HISTORY` in `web/app.js`) are closing prices, month of the
  high, the low and the first close back above the high. Check a date there
  before changing it: the footnotes and comparisons read from that list.

## How it's published

The site lives in the
[umbrella](https://github.com/Tiny-Investment-Tools/umbrella) repo. Its deploy
workflow checks out this repo and copies `web/` to `/tools/recovery/`. The
umbrella site deploys on every push to its `main` branch and every night, so a
change here goes live at the next umbrella deploy. To publish it sooner, run the
umbrella "Publish site" workflow by hand.

The page borrows the site's shared `style.css` (`../../style.css`) and links
back to the site's tool page (`../recovery-about/`). The X preview picture
(`/cards/recovery.png`) is made and kept in umbrella too. So the page looks
right only inside the built site.

## Preview locally

Clone this repo inside your umbrella checkout, then build the site:

```
cd umbrella
git clone https://github.com/Tiny-Investment-Tools/drawdown-recovery-calculator.git
python3 build.py
python3 -m http.server -d public 8000
```

Then open http://localhost:8000/tools/recovery/.
