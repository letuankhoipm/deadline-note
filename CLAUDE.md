# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview
"Deadline's Notes" (abbreviated `dnl`, used as commit scope and CSS class prefix, e.g. `dnl-modal`) is a Trello-style task board frontend: Vue 3 + TypeScript built with Vue CLI 4, with components written in class style using `vue-class-component` (`@Options` decorators, `experimentalDecorators` on). The backend API is a separate project (not in this repo; it exposes a SignalR hub).

## Commands
- npm is the primary package manager (README uses npm; node_modules was installed by npm), but both `package-lock.json` and `yarn.lock` are committed. When changing dependencies, keep both lockfiles consistent.
- `npm run serve` runs the dev server. `npm run build` builds to `dist/`. Both scripts set `NODE_OPTIONS=--openssl-legacy-provider` (webpack 4 on Node 17+); keep that flag when editing the scripts.
- `npm run lint` runs `vue-cli-service lint` (ESLint + Prettier). It auto-fixes files by default; pass `-- --no-fix` to only report.
- `npm run test:unit` (Jest); a single file: `npx vue-cli-service test:unit tests/unit/<file>.spec.ts`. `npm run test:e2e` (Cypress).
- The existing tests are unmodified scaffold: `tests/unit/example.spec.ts` imports a nonexistent `HelloWorld.vue` and the e2e spec expects the default Vue welcome heading, so both fail. There is no real test coverage.
- Deploy: Firebase Hosting serves `dist/` (`firebase.json`, project `deadline-notes-v2` in `.firebaserc`): `npm run build && firebase deploy`.

## Architecture
- Path alias `@/` maps to `src/`.
- Entry `src/main.ts` installs the Vuex store and router; `App.vue` renders `layouts/main-layout/MainLayout.vue`. Routes are in `src/router/index.ts` (`/` is Login, `/home`, `/project-detail/:id`, `/board-detail/:id`, `/profile`, ...); there are no auth navigation guards.
- Domain hierarchy (types in `src/models/`): Project > Boards > Lists > Tickets > Comments. Users join projects as members via invites. Lists and tickets are ordered by string fractional positions computed in `src/utils/calc-pos.ts` and persisted through `POST .../{id}/pos` endpoints.
- API layer: `src/services/*.service.ts`, one service per resource (auth, project, board, list, ticket, comment, user, search), all built on the shared axios instance in `src/services/http.service.ts`. The base URL is hardcoded there (`prodURL` is used; `devURL` = `http://localhost:8000/` exists but is unused), with endpoints under `api/v1/`. To point at a local backend, switch the `baseURL` there; there are no env files.
- Auth: login stores `ACCESS_TOKEN` and `USER` in localStorage and then calls `location.reload()`, because `http.service.ts` reads the token only once at module load into the default `Authorization` header (no interceptors). Logout calls `localStorage.clear()`.
- State: Vuex is minimal (only `s_user` / `g_user` / `m_setUser` / `a_setUser`; prefixes s_/g_/m_/a_ denote state/getter/mutation/action). Cross-component communication mostly goes through RxJS Subjects instead: `exec.service.ts` (`refetch$`, `run$`) and `auth.service.ts` (`routeSubject$`).
- Modals: open them programmatically with `ngv-modal.service.ts` `open(Component, input)`, which returns a Promise resolved when the modal closes. Modal components live in `src/modals/`.
- Notifications use `toastr.service.ts` and the `components/toastr` component.
- Realtime: `list.service.ts` constructs a SignalR hub connection, but `startConnection()` is never called. Board updates instead poll: `views/board/Board.vue` calls `getDetail()` every 3s via `setInterval` (the "fake socket"). The interval is never cleared and `getDetail()` re-subscribes to `refetch$` on every call.
- Styling: Tailwind CSS 2 via `@tailwindcss/postcss7-compat` (`tailwind.config.js`), plus SCSS in `src/assets/scss/` (`_main.scss` imported in main.ts). Vuetify and several drag-and-drop libraries are listed in package.json; check actual imports before assuming one is in use.
- UI strings are hardcoded in English (no i18n). Some code comments are in Vietnamese.
`