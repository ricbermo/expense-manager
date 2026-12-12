<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

<!-- BEGIN:design-context -->
## Design Context

Read `PRODUCT.md` for strategic context (register, users, brand personality, design principles) and `DESIGN.md` for the visual system (palette, typography, components, tokens, do's/don'ts). The `.impeccable/design.json` sidecar carries machine-readable token metadata for live-mode rendering. All three files are the source of truth for design decisions.
<!-- END:design-context -->

## Format/Lint

- **Run formatters/linters once, at the end.** Do not run `lint` (`biome check .`), `format`, or `format:check` during implementation or after individual edits, and do not re-read files just to check style; follow existing code style (Biome config and surrounding code) while writing, then run one pass scoped to the changed files in final verification (e.g. `biome check <changed files>`). Fix all reported issues in one batch and re-run once to confirm. Targeted functional tests to debug behavior are not lint runs.
