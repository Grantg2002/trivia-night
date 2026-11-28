# Throwback Trivia

Kahoot-style couples trivia for game night. One file, `index.html`, served by GitHub Pages.

- Play: https://grantg2002.github.io/trivia-night/
- Preview against bots: add `?demo=1` to the link.
- Backend: three functions in the Construction Companion Supabase project (`trivia_get`, `trivia_patch`, `trivia_cas_meta`) over a private `trivia` schema. To remove it: `drop schema trivia cascade;` and drop those three functions.

## Run a game

1. Open the site on the host phone, tap Host a game, then Create game. That phone is the big screen. Mirror it to the TV.
2. Tap Share invite link and send it to the group. Each couple joins on one phone with a team name.
3. Tap Start now. Tap Next question after each reveal.

## Scoring

- Right answer: 1000 points at the instant the question opens, sliding to 500 at the buzzer. Wrong or no answer: 0.
- The last question is worth double.

## Editing questions

Edit `QUESTIONS` in `index.html`. Correct answers are in `KEY`, one digit per question (0 = first choice listed), base64 encoded. Run `btoa("...")` in a browser console to make a new one.
