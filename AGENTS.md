# Repository Guidelines

## Project Structure & Module Organization
This repository is a VitePress documentation site. Core content lives in `docs/src/*.md`, shared navigation data is in `docs/utils/menu.config.ts`, and site config/theme files are under `docs/.vitepress/`. Store images in `docs/src/assets/images/` and public static files in `docs/src/public/`. Git hooks live in `.husky/`, and the deployment pipeline is defined in `.workflow/pipeline-20250808.yml`.

## Build, Test, and Development Commands
- `pnpm docs:dev`: start the local VitePress dev server.
- `pnpm docs:build`: build the static site into `docs/.vitepress/dist`.
- `pnpm docs:preview`: preview the production build locally.
- `pnpm install`: install dependencies from the committed `pnpm-lock.yaml`.
- `pnpm prepare`: install Husky hooks after dependency install. This is not a lint command.

## Coding Style & Naming Conventions
Use concise Markdown with clear section headings and fenced code blocks. Keep file names short and topic-based, such as `html.md`, `vue3.md`, and `fe-engineering.md`. Follow the existing TypeScript/VitePress style in config files: double quotes, semicolons, and simple exported arrays/objects. Prefer relative asset paths from the current Markdown file, for example `assets/images/vue2/image.png`.

## Testing Guidelines
There is no formal unit test suite in this repository today. The minimum verification standard for content or config changes is `pnpm docs:build`. After each modification, run the relevant verification command for the files you touched; do not confuse this with `prepare`, which only sets up Husky.

## Commit & Pull Request Guidelines
Do not run `git add`, `git commit`, `git push`, or other history-changing git commands unless the user explicitly asks for them. Dangerous operations, including file deletion, irreversible data changes, database schema changes, or destructive cleanup, must be confirmed by the user before execution.

Use the project commit convention with `emoji + type + full-width colon`, and keep it aligned with `commitlint.config.js`, which should enforce this format. Example: `📃 docs：补充 Vue3 面试题` or `🐞 fix：修正文档图片路径`. After completing work, provide one task summary in that format, with a 10-20 character Chinese summary after `：`.

PRs should include a short user-facing summary, affected paths or modules, screenshots or print previews for UI changes, and any known lint/type-check exceptions.
