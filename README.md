# Starvation

Starvation is a browser-based competitive coding game built for the [BuildingBloCS 2023 March Conference](https://old.buildingblocs.sg/2023-newnew/events/march). Players write Python strategies to train and command an army of clones, then watch those strategies compete against an "AI"-controlled opponent. The experience is structured as a growing set of missions, from basic troop allocation to movement, targeting, and coordinating groups.

The app combines game progression, profile management, and competition:

- **Mission browser** with Python templates and descriptions for each challenge
- **In-browser code editor** for writing and updating a player's strategy
- **Battle visualization** showing bases and troops advancing through a match
- **Winning and error feedback** after code is evaluated
- **Player profiles** with avatars, schools, bios, scores, and solved-challenge history
- **Leaderboard** ranking registered players
- **Google-backed login** and persisted JWT/session state

## Tech stack

- Vue 2 and TypeScript
- Vuetify 2
- Vue Router and Vuex
- Axios
- Firebase Hosting
- Python code evaluation and player data through the Starvation API

## Run locally

Requires Node.js and npm.

```bash
npm install
npm run serve
```

The development server uses Vue CLI and proxies API requests through `http://starvation-api.buildingblocs.sg/` (inactive) as configured in `vue.config.js`.

Create an optimized build with:

```bash
npm run build
```

Because this project targets an older Vue CLI toolchain, the build and lint scripts set `NODE_OPTIONS=--openssl-legacy-provider`. The scripts use POSIX `export` syntax, so Windows users may need to run them from Git Bash or WSL if npm cannot execute the scripts directly.

## Project layout

- `src/views/` - challenge list, battle page, leaderboard, profile, and onboarding UI
- `src/components/` - reusable challenge cards and profile/image controls
- `src/api/` - API calls for authentication, players, code execution, and results
- `src/data/` - challenge definitions, sprites, and supporting example data
- `src/plugins/` - router, Vuex store, and Vuetify setup
- `firebase.json` - Firebase Hosting output and SPA routing configuration

## Implementation notes

Challenge content is defined in `src/data/games.json`. Each challenge supplies a mission description, Python imports/prelude, appended behavior, and starter code. The battle view combines that code with its challenge wrapper, submits it to the backend, then animates the returned battle state on a simple bases-and-troops canvas.

The frontend expects a running Starvation API for login, code execution, saved solutions, and player records. Static challenge and profile data is also present for UI development and fallback/demo behavior.
