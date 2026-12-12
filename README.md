# Ezra

I build web apps, browser games, and the occasional tool that solves one very specific problem.

A lot of it starts close to home: a ticket gate at Bromo, a seat in the stands at GBK, a bus route across Jakarta, a hotel that grows city by city across Indonesia.

<br>

## Selected work

### [TourPass](https://github.com/ezramathias14-web/tourpass)

Ticketing for national parks and heritage sites, where every ticket is an ERC-721 token bound to the holder's NIK (Indonesian national ID number).

The part I care about most is keeping identity off the chain. The server turns the NIK into a salted `bytes32` commitment, and only that commitment reaches the contract. At the gate, each QR code is an HMAC that changes every 15 seconds, so a screenshot is already stale by the time it gets shared. Resale happens inside the contract and is capped at the original price, with 5% going to a conservation fund. It runs in a local demo mode by default and can switch to real transactions on Polygon Amoy.

<p>
  <img src="https://raw.githubusercontent.com/ezramathias14-web/tourpass/main/docs/screenshots/01-explore.jpg" width="49%" alt="TourPass home page with a ticket search bar for destination, date and visitor count" />
  <img src="https://raw.githubusercontent.com/ezramathias14-web/tourpass/main/docs/screenshots/04-loket-petugas.jpg" width="49%" alt="TourPass gate officer screen for scanning and verifying visitor tickets" />
</p>

<sub>React 19 · Vite · Tailwind CSS · Express · SQLite · Solidity · Hardhat · ethers</sub>

### [GBK Arena Experience](https://github.com/ezramathias14-web/gbk-arena-experience)

Seat booking for football matches and concerts at Gelora Bung Karno, built around a Three.js model of the stadium. The events are made up; the stadium layout follows the real one.

The backend is all Java. When you click somewhere on the 3D bowl, the server decides which stand you hit. The rule is geometric, and the same version of it lives in JavaScript and in Java. Seats are held for 10 minutes and released by a scheduled job. Optimistic locking prevents double booking. The QR code and the PDF e-ticket are both generated on the server.

<sub>Java 17 · Spring Boot · Spring Security · Spring Data JPA · Thymeleaf · Three.js · H2 / PostgreSQL · Docker</sub>

### [Legends of Eldoria](https://github.com/ezramathias14-web/Legends-of-Eldoria)

A text RPG in Indonesian with D&D-style rules: 7 races, 8 classes, point-buy stats, and 30 branching main quests with three endings.

You type what your character does in plain Indonesian. A rules engine on the server works out what you meant, rolls the d20 against a DC, and writes the result as narration. The client never sends dice rolls, HP, or gold; the server owns all of them. That is also what makes 6-player rooms with server-checked turns possible.

<sub>React · TypeScript · SQLite · Drizzle ORM</sub>

### [Rantau](https://github.com/ezramathias14-web/Rantau)

A travel discovery site laid out like a magazine, with a catalog of 303 destinations in 115 countries and a trip planner with day-by-day itineraries.

Search runs on SQLite FTS5 over place names, cities, regions, and 938 alternate and local names, with accent normalization, so a place can be found by what locals call it. Trips and saved places live in the database rather than in the browser, and budgets can be set in five currencies. The interface is in Indonesian and English.

<sub>React · TypeScript · Bun · SQLite FTS5 · Drizzle ORM</sub>

<br>

## Stack

| Area | What I've used |
|---|---|
| Languages | TypeScript, JavaScript, Java, Python, Solidity |
| Frontend | React, Vite, Tailwind CSS, Three.js, Thymeleaf |
| Backend | Node.js / Express, Bun, Spring Boot |
| Data & tools | SQLite, Drizzle ORM, PostgreSQL, Hardhat, ethers, Docker |

<br>

## Other experiments

**Web**<br>
[JAKTRANS](https://github.com/ezramathias14-web/JAKTRANS): multimodal transit route search for Jakarta<br>
[Hidden Jakarta](https://github.com/ezramathias14-web/Hidden-Jakarta): an editorial guide to the city's less obvious places<br>
[Somewhere](https://github.com/ezramathias14-web/somewhere): Jakarta places, found by mood<br>
[Sonora](https://github.com/ezramathias14-web/Sonora): a personal music library for your own audio files<br>
[SIDEQUEST](https://github.com/ezramathias14-web/SIDEQUEST): real-world challenges with XP and achievements<br>
[NOIR Studio](https://github.com/ezramathias14-web/NOIR-Studio): a single-file site for a fictional indie game studio<br>
[LootPasar](https://github.com/ezramathias14-web/lootpasar): a static marketplace for gaming gear ([live demo](https://ezramathias14-web.github.io/lootpasar/))<br>
[FundChain](https://github.com/ezramathias14-web/fundchain): student fundraising with donation hashes recorded on-chain

**Games**<br>
[Worlds](https://github.com/ezramathias14-web/Worlds): a 3D world builder in the browser<br>
[Hotel Nusantara Tycoon](https://github.com/ezramathias14-web/hotel-nusantara-tycoon): a low-poly hotel management sim across 8 Indonesian cities<br>
[Rental Empire](https://github.com/ezramathias14-web/rental-empire): a car rental business simulator<br>
[Aurora Ridge Grand Prix](https://github.com/ezramathias14-web/aurora-ridge-grand-prix): a top-down 2D racer<br>
[Anagram Alchemy](https://github.com/ezramathias14-web/Anagram-alchemy): a 90-second word game

**Tools**<br>
[Nonogram Solver](https://github.com/ezramathias14-web/nonogram-solver): a dependency-free nonogram solver in one TypeScript file<br>
[Token Radar](https://github.com/ezramathias14-web/token-launch-radar): ranks protocols that don't have a token yet<br>
[MTAH 2027 Possession](https://github.com/ezramathias14-web/mtah2027-possession): frame-level ball possession with a three-state Viterbi model<br>
[Tiny Checkers Engine](https://github.com/ezramathias14-web/Tiny-checkers-engine): a small checkers-playing engine

<br>

## Contact

GitHub is the best place to reach me. If you want to ask about any of the projects above, open an issue on that repo.
