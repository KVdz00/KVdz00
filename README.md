<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-header-light.svg" />
  <img alt="Muhammad Dzikrul Kahfi — Software Developer" src="./assets/profile-header-dark.svg" width="100%" />
</picture>

<br /><br />

<a href="https://dzikrulkahfi.my.id/"><img src="https://img.shields.io/badge/Portfolio-dzikrulkahfi.my.id-0969DA?style=flat-square&labelColor=1F2328" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/muhammad-dzikrul-kahfi-0ba869386"><img src="https://img.shields.io/badge/LinkedIn-Profile-30363D?style=flat-square&labelColor=1F2328&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xOSAzYTIgMiAwIDAgMSAyIDJ2MTRhMiAyIDAgMCAxLTIgMkg1YTIgMiAwIDAgMS0yLTJWNWEyIDIgMCAwIDEgMi0yaDE0bS0uNSAxNS41di01LjNhMy4yNiAzLjI2IDAgMCAwLTMuMjYtMy4yNmMtLjg1IDAtMS44NC41Mi0yLjI4IDEuM3YtMS4xMWgtMi43OXY4LjM3aDIuNzl2LTQuOTNjMC0uNzcuNjItMS40IDEuMzktMS40YTEuNCAxLjQgMCAwIDEgMS40IDEuNHY0LjkzaDIuNzVNNi44OCA4LjU2YTEuNjggMS42OCAwIDAgMCAxLjY4LTEuNjhjMC0uOTMtLjc1LTEuNjktMS42OC0xLjY5YTEuNjkgMS42OSAwIDAgMC0xLjY5IDEuNjljMCAuOTMuNzYgMS42OCAxLjY5IDEuNjhtMS4zOSA5Ljk0di04LjM3SDUuNXY4LjM3aDIuNzd6Ii8%2BPC9zdmc%2B" alt="LinkedIn" /></a>
<a href="mailto:kahfiworks.id@gmail.com"><img src="https://img.shields.io/badge/Email-kahfiworks.id%40gmail.com-30363D?style=flat-square&labelColor=1F2328&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.instagram.com/dzikv_/"><img src="https://img.shields.io/badge/Instagram-dzikv__-30363D?style=flat-square&labelColor=1F2328&logo=instagram&logoColor=white" alt="Instagram" /></a>

<br />

## About

I'm Kahfi. I build web apps, Windows tools, developer utilities, and Minecraft mods.

The public repositories below are projects you can inspect and run directly. Several larger web and desktop projects remain in private repositories and are summarized separately.

<br />

## Public & open-source work

### [KeybindPlus](https://github.com/KVdz00/keybindplus)

`Java` `Architectury` `Fabric` `NeoForge` `Gradle` `GitHub Actions`

Client-side Minecraft keybind profile manager, in-game keybind editor, side-by-side profile comparison with 1-click sync, and visual conflict detection.

Structured as a multi-loader Architectury project (`common`, `fabric`, `neoforge`) with automated GitHub Actions builds across Minecraft version branches and packaged JAR releases (`v1.2.0` on Minecraft 26.2).

<br />

### [agy-drp](https://github.com/KVdz00/agy-drp)

`Node.js` `JavaScript` `Discord IPC` `node:test`

Discord Rich Presence integration for Google Antigravity App driven by agent lifecycle hooks (`SessionStart`, `PreInvocation`, `PostToolUse`, `Stop`).

Runs an on-demand single-instance background daemon with atomic state writes, transcript phase detection, git remote URL sanitization (including worktrees), per-workspace privacy controls, and an automated `node:test` suite.

<br />

### [KVdz00 Portfolio V2](https://github.com/KVdz00/KVdz00-portfolio-v2)

`React` `TypeScript` `Vite` `Vitest` `Playwright` `CSS`

Source code for [dzikrulkahfi.my.id](https://dzikrulkahfi.my.id/), built with React, TypeScript, and plain CSS design tokens, backed by Vitest unit/component tests, Playwright E2E checks, linting, formatting, and CI quality gates.

<br />

## Selected private work

### Liquid Utility

`Tauri` `React` `TypeScript` `Rust`

A Windows utility with a game launcher, hardware monitoring, system cleanup tools, local media preview, and app settings.

React owns the UI. Native and system-level work goes through Rust commands in Tauri. Packaged builds have their own smoke checks and release checks, so testing is not limited to dev mode.

<br />

### Filsafit

`Next.js` `React` `TypeScript` `Supabase`

A philosophy web app with an encyclopedia, school comparison, scored quiz, profiles, auth, history, and shareable result cards.

Supabase handles Postgres, auth, and RLS. Quiz scoring is isolated as domain logic with tests. CI checks types, lint, and production builds.

<br />

### Other private & earlier projects

- **Arindra Production Web:** Laravel site with an admin area, auth, forms, content management, and responsive pages.
- **Toggle-Mod:** client-side Minecraft tooling built with Java and Fabric.
- **QuickDL:** a small downloader utility.
- **Older web projects:** PHP/MySQL sites, portfolio work, and projects I use to try different stacks and UI ideas.

<br />

## Tech I use

### In public repositories

- **Languages & runtimes:** `Java` `TypeScript` `JavaScript` `Node.js`
- **Frontend & testing:** `React` `Vite` `Vitest` `Playwright` `CSS`
- **Modding & tooling:** `Fabric` `NeoForge` `Architectury` `Gradle` `GitHub Actions` `Git`

### In private projects

- **Web & backend:** `Next.js` `Tailwind CSS` `Laravel` `PHP`
- **Desktop:** `Tauri` `Rust` `Cargo`
- **Data:** `Supabase` `PostgreSQL` `MySQL` `SQLite`

<br />

## Workflow

Coding agents are part of my normal setup for implementation, debugging, research, and repetitive repo work. I review architecture, diffs, tests, and changes that affect important behavior before keeping them.

For larger projects I keep architecture notes, task plans, and decisions in the repo. It makes returning to a project later much easier.
