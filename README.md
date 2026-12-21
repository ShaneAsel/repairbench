# RepairBench

The bed of a 3D printer travels smoothly in one direction and grinds in the other. Is the belt loose? Is something in the way? RepairBench gives a person and an AI agent the same 3D model to work through that question.

[Open the Y-axis demo](https://shaneasel.github.io/repairbench/#/demo/y-axis)

![Printer model, diagnostic timeline and hypotheses](docs/workbench.png)

## Try it

Select the drive pulley on the model and open the WebMCP badge. Two pulley tools become available. Pick another part and the tool list changes. A connected agent can point at a part in amber, but only a person can select it in blue.

The demo works without an account. To have a conversation, open it in a WebMCP host. Other browsers show the model and a local tool preview. The Y-axis is the complete workflow. The other categories are sketches.

## Where the decision lives

[The adapter](src/webmcp/adapter.ts) tracks which tools are registered. [The store](src/store/repairbench-store.ts) tracks the diagnostic. A result has to match an active observation request before it can become evidence. The [contract tests](tests/webmcp.test.ts) exercise that boundary.

## Run locally

Use Node 22.13+ and Bun.

```sh
bun install --frozen-lockfile
bun run dev
```

Run `bun run typecheck`, `bun run test` and `bun run build` for the production checks. For browser tests, install Chromium with `bunx playwright install chromium` and run `bun run test:e2e`.

For a static host, run `VITE_STATIC_BUILD=1 bun run build` and publish `dist/`. This build uses hash routes so the demo survives a reload under a project subdirectory.

[MIT license](LICENSE)
