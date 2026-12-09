# Project rules

## Layout and published contract

- `@dashbrains/eslint-config` is a CommonJS ESLint flat-config package published to `https://registry.npmjs.org`.
- Keep runtime entry points listed in the `files` array of `package.json` (`index.js` and `typescript-api.js`). Add any new module that `index.js` requires to `files`.
- Keep `require('./typescript-api')` at the top of `index.js` so `typescript-eslint` resolves a supported TypeScript API from the bundled `@typescript/typescript6` package when the consumer installs an unsupported version.
- Leave `index.old.js` out of published exports unless the maintainer asks to remove it.
- Keep `eslint.config.js` pointing at `./index` so this repository lints itself with the published configuration.

## Toolchain and commands

- Use `pnpm` (`pnpm-lock.yaml` and `pnpm-workspace.yaml` with `nodeLinker: hoisted`) and a Node.js version matching `engines.node` in `package.json` (`^20.19.0 || ^22.13.0 || >=24`).
- Preserve peer compatibility with `eslint` `^9.7.0 || ^10.0.0` and `prettier` `^3.0.0`.
- Install dependencies with `pnpm install`.
- Run targeted checks before handing off changes: `pnpm run lint` and `pnpm run format` (or `pnpm run lint:fix` and `pnpm run format:fix` to auto-fix). This repository has no GitHub Actions workflow, so local checks are the only automated verification.
- Format code according to `.prettierrc` (`singleQuote: true`, `tabWidth: 2`, `semi: false`).

## Commits and releases

- Follow `.commitlintrc.json` for commit subjects. Allowed commit types: `ci`, `chore`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`.
- Husky hooks run `pnpm run lint:fix` and `pnpm run format:fix` on pre-commit and `pnpm commitlint --edit $1` on commit-msg.
- Do not bump `package.json` version or publish to npm without explicit maintainer approval.
