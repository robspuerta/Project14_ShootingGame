# Shooting Game

My friends and I wanted a game we could start from a group chat in seconds. Most mobile games require a download, an account, or ads and notifications before the first match. We wanted the opposite: open a link, play a 1-minute match, run it back.

### 🎮 [Play the game](https://claude.ai/artifact/YVUxhSkBdWsSKx82tYtQ4a)

<p align="center">
  <img src="assets/shooting-game-demo.gif" width="330" alt="A Botín match in an 8-bit arcade style: red and blue troops race for a crate across a brick-wall maze, with boosters on the map">
  <br>
  <sub><a href="https://claude.ai/artifact/YVUxhSkBdWsSKx82tYtQ4a">Play the prototype</a> (mobile-first, no install, no account needed)</sub>
</p>

**Shooting Game** is a top-down 2D strategy game. You don't aim or shoot. You draw a route for each troop, and they move and fire on their own. You win by planning in real time: redraw routes, change formations, split your team, and call a retreat while the fight is happening.

The riskiest assumption was not technical. It was whether this is fun. So I validated the "fun" with an AI-built prototype before building any infrastructure.

<p align="center">
  <img src="assets/screens.png" width="760" alt="Five maps in an 8-bit arcade style: route planning, a fight under fog of war, a Botín match with boosters, a kamikaze explosion, and three teams under fog of war">
</p>

## My Role
- **Strategy and Discovery.** Defined who this is for and what success means: a quick match for busy people, with minimum friction (no install, onboarding, tutorial, ads, or complex setup). Chose which experiments to run and the decision each one would inform.
- **AI prototyping.** Iterated on concepts, game modes, maps, and rules with Claude Opus 5.6 by Anthropic. I set the context, direction, and constraints. UI wasn't the focus.
- **User feedback and fast iteration.** Shared it with friends to learn what felt simple and fun, and what felt like friction or boring. Two questions key questions at the end: "What made you come back?" and "Would you challenge somebody?"
- **Analytics through simulation.** Ran bot vs bot simulations to make the bots more challenging, balance the maps, and make sure no single strategy wins every match. Much harder than expected, and the most fun part: measuring "fun".

## Impact
- **Half a day** from idea to a playable game in front of real users.
- **Fast iteration on feedback:** new modes, maps, and mechanics that support changing strategies mid-game.
- **Results:**
  - A more balanced game that supports more strategies, with a nicer UI by the end.
  - Players play against bots only. There's no multiplayer yet.
  - The game was fun, but it didn't get enough traction to justify paying for servers. I could put it online to test real player vs player matches, but I'd rather keep exploring other ideas.

[Back to Robin's profile](https://github.com/robspuerta)
