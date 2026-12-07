# Portfolio

A static game-development portfolio built with Create React App and TypeScript, hosted on GitHub Pages. There is no backend: every page renders from one data file.

- `src/data.ts` — all content: `PersonalInfo` (About Me, links, resume) and the `games` list.
- `src/types.ts` — the content shapes and the `Platform`, `GameEngine`, `MediaType` and `LinkImageSource` enums.
- `src/App.tsx` — `HashRouter` with three routes: `/` (`MainPage`), `/about-me` (`AboutMe`), `/contact` (`ContactPage`). `SelfSummary` and `Footer` render on every page.
- `src/Components/` — game cards, media carousel, logo buttons. `src/Styles/` — shared `Row`/`Column` and global CSS.
- `public/` — images, logos, `files/resume.pdf`.

Reference files are listed at the end. Open them only when the task needs them.

## 1. Commands

Verified on Windows, Node 22:

- `npm ci` — install. Run this first if `react-scripts` or `tsc` is "not recognized" (see Gotchas).
- `npm start` — dev server.
- `npx tsc --noEmit` — typecheck (`strict: true`).
- `npm run build` — production build into `build/`. ESLint runs as part of the build; there is no separate lint script.
- `npm run deploy` — builds, then publishes `build/` to the `gh-pages` branch. This updates the live site (see Guardrails).

There are no tests yet. Treat a clean typecheck plus a clean build as "done", and check the change in `npm start` when it's visual.

## 2. Project conventions

- Content changes go in `src/data.ts` only. A new game needs no component changes.
- Order in the `games` array is display order. The first game is the featured one.
- Asset paths in `data.ts` and `types.ts` start with `/` (e.g. `/images/games/<game>/shot.png`). Components add `process.env.PUBLIC_URL` themselves, so don't add it to media or logo paths.
- Game images go in `public/images/games/<game-folder>/`. Videos are YouTube embed URLs (`https://www.youtube.com/embed/<id>`) with `type: MediaType.YouTube`; autoplay stays off.
- A new platform, engine or link site means a new enum value in `src/types.ts`; a new link site also needs its logo in `public/images/logos/`.
- Styling uses `styled-components`, defined inline in each component. The mobile breakpoint is `@media (max-width: 768px)` everywhere.
- Routing is `HashRouter` with `"homepage": "./"`. That pairing is what makes GitHub Pages work without server rewrites. Don't switch to `BrowserRouter`.
- `src/MetaTags.tsx` builds the page title and social previews from `PersonalInfo`, so editing `data.ts` changes them too.

## 3. Gotchas

- `node_modules` copied from another machine or drive has no Windows `.cmd` shims, so `react-scripts` and `tsc` are "not recognized". Run `npm ci`.
- `npm test` opens an interactive watcher, and with no test files `CI=true npm test -- --watchAll=false` exits with "No tests found". Don't report that as a test failure.
- The contact form doesn't send anything. It opens a WhatsApp link built from `REACT_APP_WA_NUMBER` in a root `.env`. CRA reads `.env` only at start or build time, so restart `npm start` after changing it. `REACT_APP_SERVER_URL` in `src/config.ts` is unused.
- `README.md` is the upstream template's guide (it links to the template author's site). It describes how to add content, not this deployed site.
- npm 11 warns that install scripts were skipped during `npm ci`. The build still works; ignore it.

## 4. Guardrails

- `npm run deploy` and `git push` change the public site and need the user's approval first.
- Don't edit `build/` or the `gh-pages` branch by hand; always go through `npm run deploy`.
- Never read, print or commit `.env`. It holds the WhatsApp number.
- Personal details, links and `public/files/resume.pdf` change only when the user asks. Don't invent game descriptions, stats or features; ask for the facts.
- Don't run `npm run eject`. No dependency upgrades or new libraries without asking.

## Reference files

- `README.md` — template guide with examples of the `PersonalInfo` and `games` entries. Read when adding a new game or field for the first time.
- `src/types.ts` — content shapes and enums. Read before adding a field to `data.ts`.
- `src/Components/GameMedia.tsx` and `BigMedia.tsx` — the media carousel, YouTube thumbnails and embeds. Read when media doesn't display.
- `src/Pages/ContactPage.tsx` — the WhatsApp contact flow. Read when changing the contact page.
- `.vscode/launch.json` — VS Code "Start" launch config (runs `npm start`).
