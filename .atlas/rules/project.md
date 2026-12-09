# Project rules

## Layout and published contract

- `@dashbrains/eslint-config` is a CommonJS ESLint flat-config package published to `https://registry.npmjs.org`.
- Keep every repo-local file the published config loads, including transitive files, in the `files` array of `package.json`. Today that list contains the `index.js` entry point and the `typescript-api.js` runtime helper. `index.old.js` is outside the package allowlist.
- Keep `require('./typescript-api')` at the top of `index.js`. It redirects `typescript` imports to the bundled `@typescript/typescript6` API when TypeScript is absent, outside `typescript-eslint`'s supported peer range, or has no JavaScript API, including TypeScript 7.0 even if the peer range later accepts it. Consumers must load `@dashbrains/eslint-config` before anything that loads TypeScript through `typescript-eslint` or `@typescript-eslint/parser`.
- Keep `eslint.config.js` pointing at `./index` so this repository lints itself with the published configuration.

## Toolchain and commands

- Use `pnpm` (`pnpm-lock.yaml` and `pnpm-workspace.yaml` with `nodeLinker: hoisted`) and a Node.js version matching `engines.node` in `package.json` (`^20.19.0 || ^22.13.0 || >=24`).
- Preserve peer compatibility with `eslint` `^9.7.0 || ^10.0.0` and `prettier` `^3.0.0`.
- Install dependencies with `pnpm install --frozen-lockfile`.
- Run `pnpm run lint` and `pnpm run format` to check lint and formatting locally. This repository has no lint or format CI, so local runs are the only source of lint and format results.
- `pnpm run lint:fix` and `pnpm run format:fix` rewrite files in place (ESLint `--fix` and Prettier `--write`).
- Format code according to `.prettierrc` (`singleQuote: true`, `tabWidth: 2`, `semi: false`).

## Commits and releases

- Follow `.commitlintrc.json` for commit subjects. Allowed commit types: `ci`, `chore`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`.
- Husky hooks run `pnpm run lint:fix` and `pnpm run format:fix` on pre-commit and `pnpm commitlint --edit $1` on commit-msg.
- Do not bump the `package.json` version without explicit maintainer approval.
