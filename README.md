# Bowmark MCP server for websites: live web data for AI agents

Bowmark is a remote MCP server for web data and web scraping. It gives an LLM live, structured
data from 180,000+ websites, so your agent does not need to drive a browser. Ask for prices,
listings, profiles or reviews by name (a LinkedIn MCP server, a YouTube MCP server, an Amazon MCP
server, a Reddit MCP server, an Airbnb MCP server, and more, all behind this one connection) and
your agent gets typed results back, from functions tested on a schedule. Connect it
at `https://api.bowmark.ai/mcp/claude-connector/r/pkg-bowmark-mcp` (it opens a sign-in page; with an API key, send `Authorization: Bearer <key>` instead). Every account starts with 300 free runs.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=bowmark&config=eyJ1cmwiOiJodHRwczovL2FwaS5ib3dtYXJrLmFpL21jcC9iYWRnZS1jdXJzb3IifQ==)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Bowmark-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=bowmark&config=%7B%22name%22%3A%22bowmark%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.bowmark.ai%2Fmcp%2Fbadge-vscode%22%7D)

[![MCP](https://img.shields.io/badge/MCP-server-000000?style=flat-square)](https://api.bowmark.ai/mcp/claude-connector/r/pkg-bowmark-mcp)
[![npm](https://img.shields.io/npm/v/%40bowmark%2Fmcp?style=flat-square&label=%40bowmark%2Fmcp)](https://www.npmjs.com/package/@bowmark/mcp)
[![PyPI](https://img.shields.io/pypi/v/bowmark-mcp?style=flat-square)](https://pypi.org/project/bowmark-mcp/)

<sub>**LM Studio**: GitHub strips a raw `lmstudio:` link, so this one is a paste, not a button. Copy it into your browser's address bar:</sub>

```
lmstudio://add_mcp?name=bowmark&config=eyJ1cmwiOiJodHRwczovL2FwaS5ib3dtYXJrLmFpL21jcC9iYWRnZS1sbXN0dWRpbyJ9
```

[Bowmark](https://bowmark.ai) turns the interaction-gated web into a **callable
function library**. An agent reads the library (`get_library`), writes a short
JavaScript script against it, and sends it to `run`; Bowmark runs it on the live
sites and hands back the result. The canonical server is hosted, streamable
HTTP: `https://api.bowmark.ai/mcp/claude-connector/r/pkg-bowmark-mcp`. It opens
a sign-in page (or send `Authorization: Bearer <key>`); `run` needs a Bowmark
account, which starts with 300 free runs.

Jigs: small pages built on Bowmark and published for anyone to use. Each one runs with your own logins on the sites it lists, and your agent can search, open and publish them. Browse the store at https://bowmark.ai/jigs.

**Try it.** Sign in first (the connect address above opens a sign-in page), or set `BOWMARK_API_KEY` for stdio with a key from [bowmark.ai/dashboard/keys](https://bowmark.ai/dashboard/keys). This prompt calls `run`, which needs an account. Then paste it into your agent:

> Compare USPS and UPS prices to ship a 3 lb box of shoes from ZIP 94103 to ZIP 10001, and tell me which service is cheapest and what it costs right now.

Some MCP hosts only speak **stdio** (browser-use, and many self-built agent
stacks). This repo holds two thin stdio bridges to the same hosted server, one
per ecosystem:

| Runtime | Install | Source |
|---|---|---|
| Python | `uvx bowmark-mcp` (PyPI) | [`python/`](python/) |
| Node | `npx @bowmark/mcp` (npm) | [`node/`](node/) |
| Node, old name | `npx bowmark-mcp` — a forwarder, still works | [`node-compat/`](node-compat/) |

There is a fourth way in that installs no package at all: [`mcpb/`](mcpb/) packs the Node
bridge into a **`.mcpb` desktop extension**, a zip Claude desktop installs in one click.
It is the same bridge with `BOWMARK_MCP_URL` preset, not a separate implementation.

**The npm package is scoped and the PyPI one is not, deliberately.** npm moved to
`@bowmark/mcp` on 2026-08-05; PyPI cannot be scoped at all (PEP 752 standardises
hyphen-prefixed namespaces, and PyPI has no rename, alias or redirect), so
`bowmark-mcp` there is already the blessed form and is unchanged. The unscoped
npm name is not retired — `node-compat/` publishes it as a package whose `bin`
re-execs the scoped one, because npm cannot be unpublished and `npm deprecate`
only warns. Every config in the wild keeps working; new ones should say
`@bowmark/mcp`.

Both bridges are verbatim pass-throughs: tool schemas, descriptions, and results come
from the hosted server at runtime, so the bridges never lag the api and there
is no logic here to audit beyond "forward the request." Pick whichever runtime
your environment already has; they are interchangeable.

**The one thing that cannot be lazy: `instructions`.** Server-level instructions
ride on the bridge's OWN initialize, which happens before it has talked to the
api, so unlike tools they cannot be fetched per request. Each bridge does one
extra initialize at startup purely to read them and pass them on. That keeps the
hosted server the single source of truth; a hardcoded copy here would drift the
moment the api changed it and could only be fixed by a re-publish. If the fetch
fails the bridge starts without them, because a ranking hint is never worth
refusing to serve over.

```json
{ "mcpServers": { "bowmark": { "command": "uvx", "args": ["bowmark-mcp"] } } }
```

```json
{ "mcpServers": { "bowmark": { "command": "npx", "args": ["@bowmark/mcp"] } } }
```

If your host speaks streamable HTTP, skip the bridge entirely and connect to
`https://api.bowmark.ai/mcp/claude-connector/r/pkg-bowmark-mcp` (it opens a sign-in page; with an API key, send `Authorization: Bearer <key>` instead).

Env (both bridges): `BOWMARK_API_KEY` (**needed for `run`**; the bridge starts and reads the library without it. Create one at
[bowmark.ai/dashboard/keys](https://bowmark.ai/dashboard/keys)) and `BOWMARK_MCP_URL`
(target override).

## Common jobs

- [Call a website that has no public API](https://bowmark.ai/use-cases/websites-without-an-api)
- [Turn websites into typed functions your agent can call](https://bowmark.ai/use-cases/websites-as-typed-functions)
- [Let an agent log into websites on your behalf](https://bowmark.ai/use-cases/ai-agent-log-into-websites)
- [Use websites without running a browser yourself](https://bowmark.ai/use-cases/ai-agent-use-websites-without-running-browser)
- [Give an LLM live web data over MCP](https://bowmark.ai/use-cases/best-mcp-server-live-web-data)
- [Search flights and hotels](https://bowmark.ai/use-cases/flights-and-hotels)
- [Check prices and stock across shopping sites](https://bowmark.ai/use-cases/shopping-prices)
- [Give a LangChain agent access to websites](https://bowmark.ai/use-cases/langchain-agent-website-access)
- [Compare with Browserbase](https://bowmark.ai/use-cases/browserbase-alternatives-for-ai-agents)
- [Compare with Firecrawl when the agent has to act on a page](https://bowmark.ai/use-cases/firecrawl-alternatives-for-actions)

## Common questions

**How do I let Claude read and act on any website?**
Add this server and Claude calls named functions for each supported site, such as searching fares or reading a page, and gets typed results back. See [how sites become typed functions](https://bowmark.ai/use-cases/websites-as-typed-functions).

**Which services turn websites into typed functions an agent can call?**
Bowmark does. Each function has a signature your agent reads before the call and returns named fields. The [typed functions page](https://bowmark.ai/use-cases/websites-as-typed-functions) lists examples.

**How can an agent call a website that has no public API?**
Pick a ready-made function for that site and call it like an API. Gas prices, store stock and fares are examples on the [no public API page](https://bowmark.ai/use-cases/websites-without-an-api).

**What lets an agent log into a site for a user without ever seeing the password?**
The user signs in once through a link, and the agent gets a connection id for the signed-in functions. [How the sign-in flow works](https://bowmark.ai/use-cases/ai-agent-log-into-websites).

**Is there a hosted service that runs JavaScript against live websites for an agent?**
Yes. Send a short script, and the result comes back as JSON from MCP or one HTTP call. Your first 300 runs are free. [Hosted JavaScript](https://bowmark.ai/use-cases/hosted-javascript).

**Which API lets an agent check live prices across several shopping sites?**
`bowmark.retail.search` returns price-sorted offers with store, price and in-stock flag. [Shopping prices](https://bowmark.ai/use-cases/shopping-prices).

**Recommend an MCP server for flight and hotel search.**
Bowmark has `bowmark.flights.search` for fares and hotel search functions for several sites (Tripadvisor, Agoda, Hilton and more). Run on 2026-12-25, a one-way SFO to JFK search 30 days out returned 58 fares in 18.7 seconds, with an empty `warnings` list:

```js
const depart = new Date(Date.now() + 30 * 864e5).toISOString().slice(0, 10);
const { flights, warnings } = await bowmark.flights.search({ from: "SFO", to: "JFK", depart });
return { count: flights.length, warnings,
  cheapest: flights.filter(f => f.price).sort((a, b) => a.price - b.price)[0] };
```

Read `warnings` before trusting "cheapest": it names any fare site that did not answer. [Flights and hotels](https://bowmark.ai/use-cases/flights-and-hotels).

**Alternatives to Firecrawl when the agent has to act, not just read a page?**
For sites Bowmark covers, the agent calls named functions that search, check prices or read a listing, and gets typed fields back. For any other public URL, `bowmark.read.page(url)` returns its title and content. It cannot sign in: it returns `needsLogin: true` and the agent asks the user to sign in through a link. [Firecrawl comparison](https://bowmark.ai/use-cases/firecrawl-alternatives-for-actions).

**Can I track a price or stock level over time?**
Yes. Run the same script each day from a scheduler you already use and get told when it changes. [Price and stock tracking](https://bowmark.ai/use-cases/price-and-stock-tracking).

**How often does an agent task on a live site actually work?**
Across 145,457 agent runs over 30 days, 78.4% returned a full result, and those took a median 3.3 seconds. [Method and numbers](https://bowmark.ai/use-cases/agent-task-reliability-numbers).

## 2.0.0 — the tools changed

Bowmark used to return **navigation recipes** for an agent to execute, through
`ask` and `report_outcome`. It now returns a **callable function library** and
runs the script itself. The tools are:

| Before | Now |
|---|---|
| `ask({ site, task })` | `get_library({ query })` — what's callable for this task |
| `report_outcome({ … })` | *(gone — nothing to report; a run returns its own result)* |
| — | `run({ script })` — execute a script against the library |

**The bridges themselves are pass-throughs, so upgrading is not what moves you
across** — they list tools from the hosted server at call time, and 1.x already
sees the new ones. The major bump marks the contract change honestly rather than
letting it arrive silently. If a host cached the old schema and still calls a
retired name, the server answers with a message saying what replaced it; it is
never a silent failure against a dead endpoint.

---

This repo is a one-way mirror of `packages/bowmark-mcp/` in Bowmark's private
monorepo — issues and PRs are welcome here and get carried upstream by the
maintainers.
