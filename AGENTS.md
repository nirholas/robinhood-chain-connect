# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

hood-connect is a TypeScript wallet and onboarding kit for Robinhood Chain dApps (mainnet 4663, testnet 46630, native token ETH). It runs one exhaustive state machine (connect, network, fund) and renders it in React, as a wagmi connector, or as a web component. It never calls a bridge contract, signs a transaction or holds a key.

- npm package: `hood-connect`, entry points `hood-connect`, `hood-connect/react`, `hood-connect/wagmi`, `hood-connect/element`.
- Docs site (GitHub Pages, served from `docs/` on `main`): https://nirholas.github.io/robinhood-chain-connect/
- License: proprietary, see `LICENSE`. Do not change it.

## Layout

- `src/core/`: chain parameters (`chains.ts`), EIP-6963 discovery, wallet primitives, the state machine (`onboarding.ts`), funding routes, balances, errors.
- `src/react/`, `src/wagmi/`, `src/element/`: the three surfaces. `src/ui/`: the shared view projection, styles and QR.
- `tests/`: vitest suites, one per module. `tests/chains.test.ts` pins the chain parameters against viem.
- `examples/react`, `examples/html`: runnable demos. `plugins/hood-connect`: Claude Code plugin skill.
- `docs/`: static site (`index.html`, `site.css`, `sitemap.xml`, `llms.txt`). `INTEGRATION.md`: framework wiring.

## Commands

| Task | Command |
|---|---|
| install | `npm install` |
| build | `npm run build` |
| typecheck | `npm run typecheck` |
| test | `npm test` |
| React example | `npm run example:react` |
| HTML example | `npm run example:html` |

Run the typecheck and tests before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- The status union is exhaustive: handle a new status in every `switch` instead of adding a `default`.
- Chain parameters must stay exactly as `tests/chains.test.ts` asserts (unpadded hex chain ID, 2 to 6 character symbol, no trailing slashes).
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind.
- Small, focused commits with a subject line that describes the change.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-chain-connect/issues
- Questions and ideas: https://github.com/nirholas/robinhood-chain-connect/discussions
- Security issues: report privately at https://github.com/nirholas/robinhood-chain-connect/security/advisories/new, never in a public issue.
