# Branch Runner

A one-button route-switching game in a single HTML file.

A softly glowing circle travels along lines on a dark grid. At every branch point the line splits into 2–5 routes, but only one of them continues. The rest are fakes that dead-end before the next point. Switch routes before the circle reaches the point to keep it on the real line.

## Play

Open `index.html` in a browser. It has no dependencies and needs no build step.

| Input | Action |
| --- | --- |
| Space / Tap / ↓ | Switch to the next route |
| ↑ | Switch to the previous route |

- The route you have selected glows thick at its root.
- The circle speeds up the farther it goes.
- Distance is measured in grid cells. Your best score is saved in the browser.
