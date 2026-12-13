# 🍪 Cookie Heist

An interactive detective logic puzzle. Five suspects each stole a cookie. Explore the rooms, collect the clues and work out **who stole the Ginger Cookie**.

## How to play

1. Start on the welcome page and meet the suspects.
2. Investigate five rooms: Lounge, Closet, Bedroom, Kitchen and Table.
3. Click a clue to highlight it once you have used it.
4. Mark the grid with ✔️ (confirmed) or ❌ (ruled out). Your progress is saved in your browser.
5. Click **Finish** on the Table page and enter the thief's name.

## Features

- Clue cards spread across five themed rooms
- Deduction grid covering position, cookie, jar, place, milk and brand
- Progress saved with `localStorage`
- Final answer checker

## Built with

HTML, CSS and vanilla JavaScript. No frameworks or build step.

## Run locally

```bash
git clone https://github.com/risyaelleeza/cookie-heist.git
cd cookie-heist
python -m http.server
```

Then open http://localhost:8000/page_1.html.

A local server is needed because the deduction grid is loaded with `fetch()`, which browsers usually block for files opened directly.

## Project structure

| File | Purpose |
| --- | --- |
| `page_1.html` | Welcome screen |
| `intro_page.html` | Story and suspects |
| `page_2.html` | Room selection |
| `lounge.html`, `closet.html`, `bedroom.html`, `kitchen.html`, `table.html` | Clue rooms |
| `puzzle_table.html` | Shared deduction grid |
| `final_answer.html` | Answer check |
| `style.css` | Styling |
| `images/` | Backgrounds and suspect portraits |
