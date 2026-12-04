# BMSIT Casino Night 🃏

A play-money casino platform for the BMSIT college fest. No real money, chips only, no cash value.

Built by **Team T13 · Teen Titans** for the hackathon (Round 2 theme: *Fest Casino Night*).

## Run it

It's a single self-contained page. No build step, no install.

- Open `index.html` in any modern browser, **or**
- Host it with GitHub Pages: repo **Settings → Pages → Deploy from a branch → `main` / root**. The site will be live at `https://<username>.github.io/<repo-name>/`.

On GitHub Pages, scores, seats and reviews are saved in each visitor's browser (device mode). When it's opened as a Claude artifact, they're shared live between signed-in players.

## The core platform

- **Sign-up with a starting balance.** Sign in with a BMSIT USN (`1BY` + year + branch + roll number). Every new player gets **1,000 chips**, plus one 500-chip rebuy if they go broke.
- **Game tables with simple rules:** Blackjack, Roulette (full betting board), Lucky Sevens (3D dice) and High or Low (with a chance meter). Each table has real-looking cards, clickable betting chips and a *How to play* guide.
- **Live table availability.** Each table has a seat limit and shows which seats are taken and by whom. Idle seats free up after 5 minutes.
- **Leaderboard** of the top chip holders, plus a **Branch battle** that totals chips by branch.

## Hackathon drops

| Drop | Feature |
|---|---|
| Mascot | **Jugaadu Joker**, a sarcastic joker card with a bell hat, eyes that follow your cursor and a speech bubble. He comments on clicks, typing, scrolling to the bottom, hovering, copying, double-clicks and resizing. At most one comment every 2 s, and the bubble fades after 3 s. |
| Runaway button | "Enter the casino" dodges the cursor 3 times, then gives up ("Fine. You win."). Keyboard users are never blocked. |
| Mood swings (3D) | Happy, Bored (15 s idle), Missed you (tab switch), Annoyed (button chase), Confident / Nervous / Panicking (interview), Neutral / Sad (reviews), Scared (takeover) and Smug (form errors). Each mood has its own drawn face, a 3D spin when it changes, and matching lines. |
| Job interview | The rival **Velvet Vegas** and its penguin interviewer **Baron Von Bluff**. Confidence and Patience meters, typewriter questions, a 10 s timer, witty / safe / cringe replies, combos, a Counter-Question super move, Easy / Normal / Hard, a saved win/loss record and an *Employee of the Month* reward. |
| Time Machine | 1999 (Comic Sans, starry tiles, scrolling banner, visitor counter, pixelated mascot), 2010 (glossy Web 2.0, badges, shiny mascot), 2077 (neon, Orbitron, hologram mascot) and Now. The mascot's lines, section titles and the interview office change in every era. |
| Feedback Ledger | Decodes Roman-numeral ratings, Unix timestamps (shown in IST), base-64 photo links (`atob`) and one backwards comment. Cards are newest first, with a hand-built average meter. The mascot reacts to each card, and the average sets his mood. |
| Hostile takeover | 30–60 s after the site opens, the page breaks itself and Velvet Vegas moves in ("Don't worry, we fixed it."). The mascot is caged and scared. Rescue him by typing **JUGAAD** or clicking the Baron's monocle, and everything flies back into place. |
| The Bouncer | A riddle gate before the site opens. Wrong answers get roasted, and 3 wrong answers lock you out for 15 s with a countdown. |
| Roast my form | A Grand Finale tournament registration form. Every validation error is a roast plus a fix, delivered in the mascot's bubble in a Smug mood. A valid submit gets a genuine compliment. |

## Tech

Plain HTML, CSS and JavaScript in one file. No frameworks, no game engines, no chart libraries. Fonts come from Google Fonts. The mood-swings drop originally used Microsoft's Fluent Emoji 3D images, but the mascot's faces are now drawn in SVG instead.
