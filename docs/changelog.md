# Changelog

## 2026-12-28

- Raised `axios` from 1.21.1 to 1.22.0 (CVE-2026-144616 / GHSA-26pv-57r2-4g6r). The declared range is now `^1.22.0`. Axios 1.23.0 was published on 22 Dec 2026, inside `frontend/.npmrc` `min-release-age=7`, so this bump stops at the first patched release. Axios 1.22.0 drops the `proxy-from-env` runtime dependency. `npm audit` in `frontend/` no longer reports the axios advisory.
- Left `pillow` at 13.0.0. CVE-2026-137940 is fixed in Pillow 13.1.0, which is not on PyPI yet (maintainers confirmed a 2 Jan 2027 release). The bug is an `ImageMath` divide or modulo of `INT32_MIN` by `-1`. This tree never imports `ImageMath`. `uv lock --upgrade-package pillow` makes no change.
- Left `openapi-typescript-codegen` at 0.29.0. CVE-2026-108551 has no patched release through 0.32.0. Versions from 0.30 refuse localhost schema URLs, which `npm run generate` needs, and Renovate already holds the package below 0.30. `@hey-api/openapi-ts` is the maintained successor and is not a drop-in for the current generate flags. The generate script writes types only (`--exportServices false --exportSchemas false --exportCore false`), and the committed files under `frontend/src/__generated__/` are `export type` declarations. The package stays a devDependency. `npm audit` still reports this advisory with no fix available.

## 2026-12-07

- Merged upstream `rommapp/romm` `master` (`9a6c9db`, 6 Dec 2026). The fork was 167 commits behind and 17 ahead. Those 17 are documentation, the dev-container env gitignore, and the November dependency bumps.
- `frontend/package-lock.json` conflicted. Upstream `follow-redirects` is 1.16.3, so the fork override that pinned 1.16.2 is removed. Upstream's lockfile already has `vue-i18n` 11.4.24 and `@intlify/shared` 11.4.24 (patched for GHSA-9qc3-h48f-7h96 and GHSA-786j-gfwp-vhm5) and `serialize-javascript` 7.1.4. `uv.lock` has `tornado` 6.6.1 (patched for GHSA-5cjw-f85j-cv6r).
- Kept the fork overrides for `fast-uri` 3.1.9, which upstream already resolves, and `glob` 14.0.2. The glob override replaces upstream's `glob` 11.1.0 and the nested `js-beautify` copy at 13.0.7, and it pulls `path-scurry` 3.0.3. `glob` 11.1.0 is in GHSA-3g3m-2fjr-6pw4 (`>= 9.0.0, < 13.0.7`). `glob` 14.0.2 is the patched 14.x release for that advisory.
- On 14 Dec 2026, raised the npm overrides that the sync still left open. `frontend/.npmrc` sets `min-release-age=7`, so each pin is the newest patched release published before that window. `glob` is 14.0.8 (14.0.6 fixes GHSA-qxr8-q827-836c and GHSA-c6wh-w8c3-cv3g; 14.0.9 is newer than the window). `minimatch` is 11.0.10 (past 11.0.7 for GHSA-cf2h-pxjq-68xw and the first patched release for GHSA-3924-r96c-gp9w). Added `cross-spawn` 7.1.2 (GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f, fixed in 7.1.1), `ws` 8.23.1 (GHSA-37g9-w4hg-h9qr, fixed in 8.23.0), and `terser` 5.51.4 (GHSA-6jpm-p5cq-9q44, fixed in 5.51.3). `engine.io-client` 6.6.6 still declares `ws` ~8.21.0. Release 6.6.9 accepts `ws` ^8.23.0, but it was published within the last 7 days, so the `ws` override carries the fix. MariaDB Connector/Python stays at 1.1.14. OSV PYSEC-2026-217 describes MariaDB Server 3.3.18 and 3.4.8, patched in server 3.3.19 and 3.4.9, and Connector/Python 1.1.15 is still returned as affected.

## 2026-11-16

- Merged upstream `rommapp/romm` `master` (07b193c, 15 Nov 2026) into this fork. The fork was 2,518 commits behind and 13 commits ahead. Those 13 were documentation, the `.devcontainer/dev.env` gitignore, and earlier dependency bumps.
- Conflicts were resolved by taking upstream `uv.lock`, `pyproject.toml`, `frontend/package.json`, and `frontend/package-lock.json`, and by keeping the fork notes in `AGENTS.md`, `SECURITY.md`, `docs/changelog.md`, the `.devcontainer/dev.env` gitignore, and the security and dev-container notes in `README.md` and `DEVELOPER_SETUP.md`.
- `CLAUDE.md` is now a symlink to `AGENTS.md`. Upstream moved the repository guide into `AGENTS.md` and deleted `CLAUDE.md`.
- After the sync, the upstream lockfiles already include patched releases for certifi, anyio, aiohttp, urllib3, cryptography, js-yaml, nanoid, source-map-js, browserslist, and the fast-uri highs.
- Added npm overrides for `follow-redirects` 1.16.2 (upstream still had 1.16.1) and `fast-uri` 3.1.9. `npm audit` in `frontend/` then reports 0 high and 0 critical findings. A further override pins `glob` to 14.0.2 (GHSA-3g3m-2fjr-6pw4). Trunk CI also required a single top-level heading in `AGENTS.md` and Prettier formatting of the resolved markdown files.

## 2026-11-14

- Bump Pillow from 12.3.0 to 13.0.0 (#1).
- Bump joserfc from 1.6.8 to 1.7.6 (#2).
- Bump tornado from 6.5.7 to 6.6 (#3).
- Bump Authlib from 1.6.12 to 1.9.1 (#4).
- Bump opentelemetry-api from 1.36.0 to 1.45.2 (#6).
- Bump dnspython from 2.7.0 to 2.9.2 (#7).

## 2026-11-13

- Patched frontend npm advisories in the lockfile: handlebars 4.7.10, Storybook 10.6.2, vue-i18n 11.4.14, Vue and @vue/server-renderer 3.5.42, axios 1.20.0, happy-dom 21.0.4, vite 8.1.6, ws 8.21.3, markdown-it 14.3.3. The rolldown override is 1.1.5 so Vite 8.1.6 can load, and engine.io-client 6.6.7 unlocks ws 8.21. Upstream master already has these fixes, mixed into 2,504 later commits, so the fork takes the minimum patched releases instead of a full sync.
- Stopped tracking `.devcontainer/dev.env`. The dev container copies `.devcontainer/dev.env.example` to the gitignored `.devcontainer/dev.env` when that file is missing. Credential placeholders in the example are `changeme`.
- Noted that Dependabot alerts and automatic security updates are enabled on this fork as of 2026-11-13.
