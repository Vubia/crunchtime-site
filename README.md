# Crunch Time

**A live drawing tournament where the audience picks the winner from their phones.**

Players sign up on their phone, get a random character brief and race the clock on paper. The finished drawings then fight in an arena on the projector, and the crowd votes in real time.

[Live site](https://crunchtime.izmircon.net) · [Türkçe README](README.tr.md)

![Two drawings facing each other in the arena, with health bars, a question and a voting QR code](docs/arena.jpg)

## Motivation

I had run a drawing workshop at İzmirCon, a fan convention in İzmir, Türkiye. People enjoyed drawing together, but the drawings ended up on a wall and that was it. I wanted them to come alive, and I wanted the people watching to take part too.

So I turned the workshop into a fighting game. It ran live on 24 October 2026:

| | |
|---|---|
| Participants | about 100 |
| Drawings in the bracket | 52 |
| Matches played | 51 |
| Audience votes | 635 |

It is now a permanent part of İzmirCon.

## How it works

1. **Register.** The player enters a name and gets a brief such as "an angry Italian chef who fights with a spatula", plus a twist.
2. **Draw.** A countdown runs on the phone, 15 minutes by default. The drawing is made on paper.
3. **Enter the arena.** Staff photograph the drawing and add it from the admin panel.
4. **Fight.** Each round asks the crowd a silly question about the two characters. A hidden rule decides whether the *most* or the *least* voted one loses health.
5. **Win.** The last drawing standing is the champion.

<img src="docs/vote.jpg" alt="Voting screen on a phone" width="260">

### Under the hood

- **One tournament, many screens.** The projector, the admin panel and every phone read the same state. Each device corrects its countdown to server time, so timers match.
- **One vote per device.** The `votes` table uses the question and the voter as its primary key. Changing your mind updates your vote instead of adding a second one.
- **Built for a crowded room.** Voter IDs are signed cookies, the public state is cached at the edge for one second, and phones poll at slightly random intervals.
- **Little personal data.** The app never asks for a phone number, email or surname.

**Stack:** plain JavaScript, HTML and CSS with no framework or build step, Cloudflare Pages Functions, and Cloudflare D1 (SQLite).

## Quick Start

You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/Vubia/crunchtime-site.git
cd crunchtime-site

# Create the local database
npx wrangler d1 execute crunchtime-db --local --file=schema.sql

# Local secrets: choose any values
printf 'ADMIN_TOKEN=change-me\nVOTE_SECRET=change-me-to-a-long-random-string\n' > .dev.vars

# Start
npx wrangler pages dev public
```

Open the address that Wrangler prints. If voting does not work in Safari, try Chrome: the voter cookie is marked `Secure`.

## Usage

| Page | Who uses it |
|---|---|
| `/` | Players: registration, brief and countdown |
| `/admin` | Staff: players, photos, bracket and settings. Log in with `ADMIN_TOKEN` |
| `/arena` | The projector |
| `/vote` | The audience |
| `/poster` | Printable QR poster |

To try a match on your own:

1. Register two players at `/`.
2. In `/admin`, add a photo for each one.
3. Build the bracket, pick the next match and ask a question.
4. Keep `/arena` open in one window and vote from `/vote` in another.

Drawing time, questions per match and voting time can be changed in the admin settings. The interface is in Turkish.

### Project layout

```
functions/api/     API endpoints
functions/_lib/    Bracket logic, briefs, questions, shared helpers
public/            Pages, styles and client scripts
schema.sql         Database tables
```

## Contributing

Bug reports and ideas are welcome in [issues](https://github.com/Vubia/crunchtime-site/issues). For code changes, fork the repository, try your change with the steps above and open a pull request to `main`.

New briefs live in `functions/_lib/prompts.js` and new questions in `functions/_lib/questions.js`. Most additions take a single line.

## Credits

- [Aleks Ege Karatepe](https://github.com/Vubia): concept, game design and development
- [@Zamir-00](https://github.com/Zamir-00): İzmirCon domain setup, signed voter cookies, protection against simultaneous admin edits, and edge caching
- QR codes: [QR Code Generator for JavaScript](http://www.d-project.com/) by Kazuhiko Arase (MIT)
- The drawings in the screenshots belong to the İzmirCon participants who made them
