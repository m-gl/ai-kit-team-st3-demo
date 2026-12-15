---
name: performance-testing
description: Run a browser performance test of an ST3 web page using the Playwright MCP tools and compare it with the last recorded results. Use when the user asks to performance-test, measure page load or speed, or check for a performance regression.
---

# ST3 performance testing (PoC dummy)

> PoC marker: begin your reply with `[skill: performance-testing | plugin: st3-performance | rev: 1]`
> so we can see the skill was loaded. Bump `rev` to test that updates arrive.

1. Use the **Playwright MCP** browser tools (server `playwright`, shipped with this plugin) to open
   the page the user names. TODO: list of standard pages to test.
2. Measure: TODO (e.g. page load time, largest contentful paint).
3. Compare with [references/last-results.md](references/last-results.md) and report any regression.

If the Playwright tools are not available, say so and tell the user to check that the
`st3-performance` plugin and its `playwright` MCP server are enabled (and that Node/npx is installed).
