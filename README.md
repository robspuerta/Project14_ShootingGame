# Shooting Game

A top-down strategy game for my friends and me, playable from a link.

### 🎮 [Play the game](https://claude.ai/artifact/YVUxhSkBdWsSKx82tYtQ4a)
Works on your phone. No install, no ads.

<p align="center">
  <img src="assets/shooting-game-demo.gif" width="330" alt="A Botín match sped up: both teams race for a pulsing crate, boosters appear on the map, two kamikaze bots explode and the blue team carries the crate toward its base">
  <br>
  <sub><a href="https://claude.ai/artifact/YVUxhSkBdWsSKx82tYtQ4a">Play the prototype</a> (works on a phone, no install)</sub>
</p>

## Context
My friends and I wanted a game we could start from a group chat in seconds. Most mobile games ask for a download, an account, or come with ads and notifications before the first match. We wanted the opposite: open a link, play a 1–2 minute match, run it back.

**Shooting Game** is a top-down 2D strategy game. You don't aim or shoot. You draw a route for each troop, and they move and fire on their own. The match is won by planning, so it works on a phone screen. You get 5 seconds to plan your routes. After that the game is real-time: you redraw routes, change formations, split your team and call a retreat while the fight is happening.

The riskiest assumption was not technical. It was whether this is fun. So I validated the fun with an AI-built prototype before building any infrastructure.

<p align="center">
  <img src="assets/screens.png" width="760" alt="Five screens in an 8-bit arcade style: drawing routes during the 5-second plan, a Bandera fight under fog of war, a Botín match with boosters on the map, a kamikaze explosion, and three teams meeting under fog of war">
</p>

## What's in it
- **4 modes:**
  - **Bandera (capture the flag):** from 1 vs 1 to 3 vs 3.
  - **Equipos:** 2 to 6 teams of any size; the last team standing wins. One player per team makes it a free-for-all.
  - **Botín:** a crate appears in one of 5 spots, and whoever carries it is slower and visible to everyone. The first team to bring home 3 crates wins.
  - **Aleatorio:** each round draws a random mode and random teams with the same players.
- **Up to 6 players:** you plus bots, each bot with its own difficulty level (5 levels).
- **13 maps in the lobby:** 5 for 2 players, 4 for 6 players and 4 built for Botín.
- **Boosters:** extra life, rapid fire, speed, radar, and a kamikaze bot that runs at the enemy and explodes. You collect them and choose when to use them.
- **Rules you can toggle:** fog of war, respawn after 5 seconds, and boosters. Troops heal to full after 2 seconds inside their own base.
- **8-bit arcade look:** a PICO-8-style palette, brick walls, pixel crates and booster sprites, and pixel fonts. The troops keep their pointed shape, so you can see where each one is aiming.

## How I worked
```mermaid
flowchart LR
    A[Playable prototype<br>shared by link] --> B[Play it and<br>give feedback]
    B --> C(Change one thing)
    C --> D[Hundreds of<br>AI vs AI matches]
    D -- balance data --> C
    C --> A

    classDef agent fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#fff,font-weight:bold
    class C agent
```

## My Role
- **Fun before infrastructure.** I prototyped with AI as a single HTML file with no backend. Friends got a link they could open on their phones. Every round of feedback became a new playable version in hours, not a ticket in a backlog.
- **Let play steer the design.** Some of the biggest decisions came straight from playing:
  - Controlling one soldier directly didn't feel good, so I removed it. Planning everyone's routes did.
  - Seeing the whole map made every decision obvious, so I added fog of war.
  - Groups that always moved together beat every other strategy, so I added formations and a one-tap split into 2 or 3 squads.
  - Wounded troops kept fighting next to their own base instead of healing. Now they step in by themselves, and "Retreat" takes the group inside the base.
  - The kamikaze booster barely made a difference: it was always shot down. It now detonates on contact, with more life and a bigger blast.
  - The booster bar made the map shrink, so it moved on top of the map, semi-transparent.
- **Simulation as playtesting at scale.** My friends can play a few matches a night. To test balance faster, I built a headless mode where the bots play each other at high speed:
  - Bot strategies faced each other on each map, and I looked for strategies that win every time and for rock-paper-scissors cycles between them.
  - A map where a single strategy won almost every match left the rotation.
  - Every rule change was checked the same way. For example, in Botín every simulated match had to end by crates, not by the clock.
  - The simulations caught two hidden biases:
    - When two routes were equally long, the pathfinding always broke the tie toward the same side of the map. The tie-break now mirrors each team's base position.
    - The team checked first always reserved the boosters.
- **Explore the look before building it.** I mocked up 4 retro directions on a design canvas (arcade, pocket console, neon CRT and 16-bit field), picked the arcade one, and kept what already worked: the troops' pointed shape and the formation controls.
- **Fair maps, built with an optimizer.** For Botín, every crate spot had to be the same walking distance from every base. I wrote a small optimizer in C that adds and removes walls, keeping the map symmetric, until the distances match:
  - The two 2-team maps came out exact.
  - It showed that on a square grid, with 3 or more bases, exact equality forces every route through a single central crossing.
  - So the 3- and 4-team maps keep a difference of under 2 cells on purpose. Each spot favors someone slightly, and that favored team changes from spot to spot: "let this crate go, get ready for the next one."
- **Bots that feel smart, without LLMs.** The bots run on state machines and stay fast and cheap. They play under the same fog of war as you. Their AI:
  - remembers where it last saw enemies;
  - pushes when it is winning a local fight and retreats when it is losing;
  - splits teammates into attack, flank and defense roles;
  - goes for nearby boosters and uses them when they help;
  - reviews its strategy every few seconds.

  The 5 difficulty levels were checked the same way: each level beat the one below it.
- **Spend nothing until it's earned.** I wrote the PRD to build the online version on Replit: rooms, Google sign-in, PostHog analytics and payments. I also estimated the monthly costs. Then I decided not to build it yet. The link is enough to play with friends, and the online version gets built only if they ask to compete online.

## Impact
- **42 playable versions** published, each one driven by a round of playtesting.
- **70 KB compressed**, one file, no download. It runs at about 52 fps with 48 troops on screen without GPU acceleration.
- **Hundreds of AI vs AI matches** behind each balance decision, before asking friends to play.
- **Smarter bots:** playing the same side, the new AI won 44% of 120 matches against the previous version, up from 30% when the previous version played itself.

[Back to Robin's profile](https://github.com/robspuerta)
