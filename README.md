# RepairBench

The bed of a 3D printer travels smoothly in one direction and grinds in the other. Is the belt loose? Is something in the way? RepairBench gives a person and an AI agent the same 3D model to work through that question.

[Open the Y-axis demo](https://shaneasel.github.io/repairbench/#/demo/y-axis)

![Printer model, diagnostic timeline and hypotheses](docs/workbench.png)

## Try it

Open **View 12 tools** to inspect the tool list in any browser. Select the drive pulley on the model and two pulley tools appear. A connected agent can point at a part in amber, but only a person can select it in blue.

## Connect an agent

RepairBench provides the 3D model and [WebMCP tools](https://developer.chrome.com/docs/modern-web-guidance/guides/webmcp/webmcp). Your browser agent supplies the AI. The demo has no built-in chat or remote MCP endpoint.

1. Start a session with an agent that can call WebMCP tools in its browser. Give it this prompt.
   > Open https://shaneasel.github.io/repairbench/#/demo/y-axis in your browser. Call `get_device` and highlight the Y-axis belt. What would you check first?
2. Check **Agent activity** below the model. Look for “Agent highlighted Y-axis Belt” and an amber belt on the model.
3. Ask the agent to start the manual Y-axis test and wait for your observation. The result changes which explanations the evidence supports.

**WebMCP preview** means this tab only shows the local tool list. **WebMCP available** means the browser exposes the API. The agent still needs access to that same tab. If nothing happens, ask it to list this page’s tools and check for `get_device`.

The Y-axis is the complete workflow. The other categories are sketches.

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
