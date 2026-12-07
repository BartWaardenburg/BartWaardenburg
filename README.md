# Bart Waardenburg

I build open-source developer tools for TypeScript, JavaScript, and Rust.

## fallow

[**fallow**](https://github.com/fallow-rs/fallow) keeps TypeScript and JavaScript codebases clean without reading every line. One command catches:

- dead code (unused files, exports, types, members, and dependencies, with safe auto-fix)
- duplicated code across JS, TS, CSS, Vue, Svelte, and Astro
- architecture rule violations (`fallow guard` before editing, `fallow architecture` after) and import cycles
- complexity hotspots, git churn, refactoring targets, and a 0 to 100 health score
- styling drift in CSS and CSS-in-JS
- changes your tests miss (`fallow mutation`)
- new issues introduced by a pull request (`fallow audit`)

It finishes in seconds without `tsc`, needs no config for over 150 frameworks, and feeds exact findings and auto-fixes to CI, editors, and coding agents. It is free and MIT licensed. Fallow Cloud, an optional paid add-on, merges production runtime coverage into the same reports.

```sh
npx fallow          # dead code, duplication, and health in one run
npx fallow audit    # gate only the findings that a pull request introduces
npx fallow guard    # architecture rules that apply before editing
```

It ships as a CLI, a GitHub Action, a GitLab template, a VS Code extension, and LSP and MCP servers. Docs: [fallow.tools/docs](https://fallow.tools/docs/).

## Also in the fallow-rs organization

- [**cargo-fallow**](https://github.com/fallow-rs/cargo-fallow): keep Rust workspaces clean (unused dependencies, visibility leaks, duplication, boundaries, complexity, and mutation testing).
- [**srcmap**](https://github.com/fallow-rs/srcmap): a source map SDK for Rust tooling. It parses, generates, remaps, composes, and symbolicates source maps (ECMA-426).
- [**oxc-coverage**](https://github.com/fallow-rs/oxc-coverage): faster Istanbul-compatible coverage instrumentation on the Oxc AST.

## Other projects

- [**spaceship-mcp**](https://github.com/BartWaardenburg/spaceship-mcp): an MCP server for the Spaceship registrar (domains, DNS, contacts).
- [**recraft-mcp-server**](https://github.com/BartWaardenburg/recraft-mcp-server): an MCP server for image generation with the Recraft API.

---

[waardenburg.dev](https://waardenburg.dev) · [X](https://x.com/bartwaardenburg) · [LinkedIn](https://linkedin.com/in/bartwaardenburg) · [Sponsor fallow](https://github.com/sponsors/fallow-rs)
