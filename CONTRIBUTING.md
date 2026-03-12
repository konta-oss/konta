# Contributing to Konta

Thanks for taking the time to contribute.

## Quick start

### Prerequisites
- Node.js 18+
- pnpm
- Chrome 120+

### Install
```bash
pnpm install
```

### Develop (hot reload)
```bash
pnpm dev
```
Load the unpacked extension from `build/chrome-mv3-dev/` in `chrome://extensions/`.

### Production build
```bash
pnpm build
```
Output: `build/chrome-mv3-prod/`

## Repo structure (where to work)
- UI entrypoints: `src/popup.tsx`, `src/sidepanel.tsx`
- Background service worker: `src/background/index.ts`
- Content scripts: `src/contents/*`
- Shared libraries: `src/lib/*`

## Development guidelines

### Keep MV3 constraints in mind
- Background is a service worker (may restart); persist state, don’t rely on in-memory caches.
- Content scripts don’t run on restricted pages; handle messaging failures gracefully.
- Prefer MV3-native APIs (e.g., `declarativeNetRequest` for blocking).

### Coding style
- TypeScript, explicit types where it improves clarity.
- Keep changes minimal and focused.
- Avoid adding new permissions unless required; document why.

### Privacy expectations
- Do not add content collection by default.
- Any new data captured should be clearly documented in README and gated behind settings.

## Issues & PRs

### Before you start
- Search existing issues.
- For larger changes, open an issue first and describe the approach.

### Pull request checklist
- Clear description of what changed and why
- Screenshots/GIFs for UI changes (if applicable)
- Notes on permissions/storage changes (if any)
- Confirm behavior on restricted pages (e.g., `chrome://`)

## Getting help
- Use GitHub Discussions (preferred) for questions and design ideas.
- Use Issues for actionable bugs and feature requests.
