<div align="center">
  <img src="web/public/favicon.svg" alt="Player Lens logo" width="96" height="96">

  <h1>Player Lens</h1>

  <p>Live AI commentary and ratings for any player in a football (soccer) match: pick a player, and an AI commentator follows them while their rating explains every change.</p>

  <p>
    <a href="https://player-lens.wittysea-a332ed57.eastus.azurecontainerapps.io"><strong>Live demo</strong></a> (click Start match)
    ·
    <a href="https://www.carlosdmartinez.com/projects/player-lens">Case study</a>
  </p>
</div>

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/winning-goal.webp" alt="Lima's winning goal at 88:42, with his 8.9 rating, commentary line and rating log"><br><sub>Lima's winning goal, with his rating, commentary and rating log</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/all-ratings.webp" alt="All 22 players with their live ratings"><br><sub>All 22 players with their live ratings</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/trace.webp" alt="How this was made: the agent steps behind one line"><br><sub>"How this was made": the agent steps behind one line</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/spanish-analyst.webp" alt="Analyst commentary and rating log in Spanish"><br><sub>Analyst commentary and rating log in Spanish</sub></td>
  </tr>
</table>

## Demo

https://github.com/user-attachments/assets/74177439-d1f1-48b8-88c0-a1fa7a351b39

## What it does

- **Pick any player:** choose any of the 22 players, and the commentary follows only them, including off-ball work like pressing that normal coverage skips.
- **A rating that explains itself:** the live rating changes with every action and says why, and a click replays the moment.
- **Four voiced versions:** Casual or Analyst, in English or Spanish, switchable at any moment, with each line spoken in one of 14 football emotions.
- **"How this was made":** every line shows the agent steps behind it, and any Fact Guard catch with the before and after.

## Technical challenges

**No made-up facts.** Code produces every fact, and Fact Guard, a code check, rejects any line whose numbers, names or actions don't match the match's event log, then has the model fix it or falls back to a template. In one full match, it flagged 17 of 245 lines.

**A simulator calibrated to the Premier League.** The Microsoft x Premier League "Inside the Game" hackathon (2026) required synthetic data, so every club, player and match is fictional. The simulator is seeded (the same seed always makes the same match) and calibrated against Premier League ranges: all 8 benchmarks landed in range on average across 200 simulated matches.

**A commentator that only praised.** A rule skipped rating changes smaller than 0.10, so small mistakes like losing the ball (−0.08) never got a line. Removing it made the commentary cover mistakes as well as highlights.

**Keeping AI costs down.** Each minute of commentary is generated once and cached for every viewer, under an all-time spend cap, so one player's full match in all four versions costs about $1.80. Tests replay a full match in all four versions (364 requests) with zero model or voice calls, and on the live site each minute was generated only once, even after a restart.

## How it's built

- **AI:** Microsoft Agent Framework, GPT-4.1 mini, Azure AI Speech
- **Backend:** Python, FastAPI
- **Frontend:** React, TypeScript, Tailwind CSS
- **Hosting:** Docker, Azure Container Apps
- **Testing:** 240+ tests (pytest and Vitest)

A React viewer replays a match from a FastAPI backend. The demo has three simulated matches, but everything after the simulator only reads each match's player positions and events, so a real match feed in the same format could replace it. For each minute, five AI agents (Interpreter, Moments, Commentator, Personalizer, Voice Director) write and voice the lines, Fact Guard checks each one against the event log, and the result is cached on Azure Files.
