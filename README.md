# FloorUp: Build Your Business Tower

A Stage 1 business check-up played as a game. 25 questions, one at a time, across Revenue (9), Growth (8) and Recovery (8). Every answer adds a floor to a tower. One file, no build step.

## Before you share it

Open `index.html` and fill in `CONFIG` near the top:

- `brand`: your company name
- `whatsapp`: country code and number, digits only
- `email`: your email address

WhatsApp and email buttons appear on the result page only when these are filled in.

## Put it online with GitHub Pages

1. Upload `index.html` and `README.md` to a repository.
2. Go to Settings > Pages.
3. Choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. GitHub shows the link to send to clients.

## Scoring

Each answer is worth 0 to 3 points, shown as a percentage of the maximum.

| Score | Pop-up |
|---|---|
| Above 80% | WOW! |
| 60% to 80% | Good, but needs improvement |
| Below 60% | Oh sorry, need to work on this |

No score is shown until all 25 questions are answered. The overall score then pops up and the report opens with three buttons: Revenue, Growth and Recovery. Each button shows that level's score and comments and reads them aloud.

The voice is the one built into the client's phone or browser, so it sounds different on each device. If a device has none, the comments still show as text.

## Good to know

- Answers are saved only in the client's browser. You receive them when the client presses send.
- Stage 2 modules are names only. Do not put paid questions in this file: anyone can read a public page's source.
- Questions, points, comments and module names are in the editable section at the top of `index.html`.
