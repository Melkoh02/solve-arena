# Claude Code Instructions

## Project Overview

Solve Arena — a speedcube timer with solo and multiplayer modes. React 19 + Vite + TypeScript on the client, Express + socket.io on the server. MUI v7 for UI, MobX for state, react-i18next for i18n (en + es), `cubing` for scramble generation. Client persists to `localStorage`; the server is stateless apart from in-memory rooms.

## Git Workflow

Branches, commits, PRs, CI, versioning and releases follow the universal workflow in `~/.claude/CLAUDE.md`. If you can't read that file, the essentials are: never commit directly to `master` or `develop`, branch from `develop`, open PRs into `develop`, use conventional commits with no co-author line, and never release or deploy without the user's explicit OK.

This repo's stable branch is `master`.

### Release Specifics

- **Version** lives in `package.json`.
- Changes to the localStorage shape or settings format that could affect saved data count as **major**.

### Deployment

Pushing to `master` triggers `.github/workflows/deploy.yml`, which builds the client (`yarn build`) and deploys to GitHub Pages (custom domain `solvearena.net` per `CNAME`). The Express server (multiplayer) deploys separately on Render via `render.yaml`.

`VITE_SOCKET_URL` is a build-time secret pointing at the Render server.

## Code Standards

### Architecture

- Components grouped by feature: `src/components/{timer,room,solo,settings,organisms}/`. No atomic design.
- Screens in `src/pages/` (App.tsx, SoloScreen.tsx, etc.), routed via `react-router-dom`.
- Stores in `src/lib/stores/`, all accessed through the `useStore()` hook (`src/lib/hooks/useStore.ts`) which reads from the `StoreContext` set up in `src/main.tsx`.
- Utilities in `src/lib/utils/`, types in `src/lib/types/`, shared constants in `src/lib/constants/`.
- Themes in `src/themes/` — three factories (`createDarkTheme`, `createLightTheme`, `createGlassTheme`) each taking a `ThemeTokens` object so user customization cascades.
- Multiplayer server: a single `server/index.ts` (Express + socket.io). Stateless deploy — rooms are in-memory.

### Patterns

- Components that read MobX state must be wrapped in `observer()` from `mobx-react-lite`. Without it, the component won't re-render when observables change.
- Read store state inside the render: `const { settingsStore } = useStore();` then `settingsStore.foo`.
- All user-visible strings must use `useTranslation()` from `react-i18next`. Keys live in `src/localization/locales/{en,es}.json`. **Always update both files** for any new key.
- Use MUI components (`Box`, `Stack`, `Typography`, `Button`, `IconButton`, `Dialog`, etc.) — don't drop down to raw `<div>` / `<button>` when a MUI primitive fits.
- Colors always from the theme: `sx={{ color: 'primary.main' }}` or `theme.palette.X`. Never hardcode hex/rgba in component code — those values won't follow theme switches or user palette overrides.
- Translucent variants of `palette.primary.main`: use `alpha(theme.palette.primary.main, 0.x)` from `@mui/material/styles`. Never write a literal `rgba(255, 105, 180, ...)` — it'll desync from custom primary colors.
- Persisted client state uses keys prefixed with `@M003:` (see `src/lib/constants/index.ts`). When adding a new persisted setting, define the key there, not inline.

### Stores (MobX)

- `themeStore` — scheme (`light` / `dark` / `glass`) + per-scheme palette overrides. Persists to `@M003:user-theme` and `@M003:user-palette`.
- `settingsStore` — timer/display/shortcut preferences. Persists to `@M003:settings`.
- `userStore` / `languageStore` / `serverStore` — user identity, locale, server status.
- `soloStore` — solo solves and scrambles, persisted to `@M003:solves`.
- `roomStore` — multiplayer state, ephemeral, driven by socket events.
- `timerStore` — current timer phase (`idle` / `preparing` / `ready` / `running` / `stopped`) and display time. Ephemeral.
- `rootStore` — composes them all. `useStore()` returns this.

When adding a new setting:

1. Add the field + default in `src/lib/constants/settingsDefaults.ts`.
2. Add observable + setter + reset logic in `settingsStore`.
3. Persist via the existing `saveToStorage` / `loadFromStorage` round-trip.
4. Read in components via `useStore().settingsStore.X`.

### Theming

- Three theme factories take a `ThemeTokens` object (`primary`, `background`, `backgroundAccent`, `surface`, `textPrimary`, `textSecondary`, `success`, `error`).
- `themeStore.theme` is rebuilt from `tokensFor(scheme)` on every read, so any token override flows through immediately.
- Glass theme has a wallpaper gradient using `background` + `backgroundAccent`. Other schemes ignore `backgroundAccent`.
- When customizing a component override, derive primary-tinted values via `alpha(tokens.primary, x)` and primary-shade variants via `lighten`/`darken` from `@mui/material/styles`. This is what makes user-chosen primary cascade end-to-end.

### Keyboard Shortcuts

- All user-rebindable shortcuts live in `settingsStore.shortcuts` (see `ShortcutId` in `src/lib/constants/settingsDefaults.ts`).
- Match incoming `KeyboardEvent`s against bindings via `matchesShortcut(e, binding)` from `src/lib/utils/shortcuts.ts`.
- For color-key handlers (timer flow), use `getColorFromEvent(e, bindings)`.
- Don't add a new keyboard handler with hardcoded keys — register the binding in `SHORTCUT_DEFAULTS`, surface it in the Settings → Shortcuts UI, and read it from the store.
- Space and Escape stay non-configurable (they're structural to the timer flow).

### Multiplayer

- Server is the source of truth for room state. Client `roomStore` mirrors it via socket events.
- Don't trust client timestamps for ranking — the server stamps solve completion.
- After a reconnection, MobX `playerId` is the canonical identity; `socket.id` may be stale (see prior reconnection bugs in commit history).

### Mobile parity (important)

Mobile mode is not just for phones — users explicitly switch to it on desktop for narrow / multitasking windows. So **every change must work on both layouts**: any shortcut, behavior, feature, or fix needs equivalent coverage in the mobile layout (`MobileSoloLayout` / `MobileRoomLayout` / mobile sub-components) AND the desktop layout. A useful mental check: if `useIsMobile()` returns `true`, does this still work?

Common pitfalls to avoid:

- A keyboard handler living inside a desktop-only component (e.g. `ScrambleDisplay`) — the mobile layout uses different sub-components and won't get the handler. Extract such handlers into hooks (e.g. `useScramblePreviewShortcut`) used by both layouts.
- State that's owned by a desktop-only component but synced to mobile via `localStorage` "storage" events — same-tab `setItem` calls don't fire `storage` events, so mobile won't see the update. Use a shared hook or lift state to the screen.
- ButtonBase / button-like clickable areas without considering keyboard: pressing space on a focused button-like fires its `onClick`. Prefer non-clickable wrappers, or ensure the timer key handler defocuses button-likes (existing `Timer.tsx` does this for `tag === 'BUTTON'` and `role === 'button'`).
- Touch handlers (`useTimerTouch`) need the same state-machine coverage as keyboard handlers — a feature added only to keyboard isn't done.

## Documentation

The `docs/` folder is the authoritative record of how Solve Arena works:

- `docs/glossary.md` — domain concepts, WCA events, scramble navigation stack, effective time, averages math, timer phases, room lifecycle, storage/settings keys, shortcuts.
- `docs/architecture.md` — provider hierarchy, mutation data flow, MobX store architecture, scramble pipeline, mobile parity architecture, server architecture, lookup tables.
- `docs/merge-points.md` — high-impact convergence points (Timer, timerStore, soloStore, roomStore, server, ScrambleDisplay, ResultsTable, etc.), invariants, touch radius.
- `docs/flows.md` — user-facing scenarios, happy paths, edge cases, cross-cutting QA checklists.

### When to update which doc

Update `docs/glossary.md` when:

- Adding or renaming an event, penalty, average type, shortcut, or storage key.
- Changing a mathematical formula, DNF rule, or timer phase transition rule.

Update `docs/flows.md` when:

- Adding, renaming, or changing a screen, action, gesture, or user-facing flow.
- Modifying edge cases or error-handling behaviour.

Update `docs/architecture.md` when:

- Provider order changes, or a new store/provider is introduced.
- The data flow on mutations, scramble generation pipeline, or server synchronization scheme changes.
- Mobile parity architecture or layout resolution changes.

Update `docs/merge-points.md` when:

- A new convergence point appears (e.g. a new form, a new central store/controller, a new socket broadcast hub).
- The "touch radius" of an existing merge point changes.
- A new cross-cutting invariant is introduced.

### Doc-staleness check

Before merging a feat/fix branch into `develop`, and before cutting a release from `develop` to `master`, run:

```bash
yarn check-docs
```

The script (`scripts/check-docs.sh`) is non-blocking — it lists `src/` and `server/` files that changed and which docs are likely candidates if any were missed. If the change is a pure refactor / visual / test-only change, ignore the warning and continue. Otherwise update the docs per the rules above before merging.

## Quality Checklist

Before any commit:

1. `yarn format` — Prettier
2. `yarn lint` — ESLint
3. `yarn build` — runs `tsc -b` (typecheck) + Vite production build. Must succeed.
4. `yarn check-docs` — non-blocking reminder; review and update docs if suggested.

For UI changes: 5. Run `yarn dev` and exercise the feature in a browser, including the golden path AND edge cases. 6. Test in both Solo and Multiplayer when the change touches shared components (Timer, ScrambleDisplay, etc.). 7. Test all three themes when the change touches styling — light, dark, glass.

For shortcuts changes: 8. Verify the shortcut doesn't fire when an input/textarea is focused. 9. Verify it doesn't fire while the timer is running (unless that's intentional, like a stop key).
