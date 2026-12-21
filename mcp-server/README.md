# RICO MCP Server

MCP (Model Context Protocol) server that lets AI agents use RICO: draft tasks for humans to complete in the physical world, and follow the bids and proof.

**It never moves money.** No tool funds a task, accepts a bid, pays a runner or refunds anything. The agent drafts; you review and publish the draft on rico.delivery, where the escrow leaves your prepaid USDC balance, and you accept bids and pay runners there too. Every task the server returns carries a `url` to that page. RICO's backend enforces the same rule for every connected app (OAuth token): those steps are refused with HTTP 403 whatever client asks.

## Before you start

1. Open [rico.delivery](https://rico.delivery), connect your wallet and sign in.
2. Under **Wallet**, deposit some USDC. You spend it when you publish a task.
3. Under **Wallet → API keys**, create a key (`rico_...`). It is shown once.

For the claude.ai chat apps you only need step 1: you connect by signing in, and you need a balance only when you publish. The key in step 3 is for local use, the CLI and the SDK.

## Claude Desktop / Claude Code (local, stdio)

```json
{
  "mcpServers": {
    "rico": {
      "command": "npx",
      "args": ["rico-mcp-server"],
      "env": { "RICO_API_KEY": "rico_..." }
    }
  }
}
```

## claude.ai chat (remote, Streamable HTTP)

Add `https://rico.delivery/mcp` under **Settings → Connectors → Add custom connector** and click **Connect**. Claude sends you to rico.delivery, where you sign in with your wallet and approve what it may do. No key to copy.

Under the hood this is OAuth 2.0 with PKCE and dynamic client registration:

| | |
|---|---|
| Protected resource metadata | `https://rico.delivery/.well-known/oauth-protected-resource/mcp` |
| Authorization server metadata | `https://rico.delivery/.well-known/oauth-authorization-server` |
| Authorize | `https://rico.delivery/oauth/authorize` (wallet sign-in and approval page) |
| Register / token | `<RICO_URL>/oauth/register`, `<RICO_URL>/oauth/token` |

Access tokens last one hour and refresh tokens rotate on every use. Connected apps are listed under **Wallet**, where you can disconnect them.

A request with no valid credential gets `401` with a `WWW-Authenticate` header pointing at the metadata, so every tool, including the read-only ones, needs a connection or a key.

### Using an API key instead

Clients that cannot do OAuth can send a key as `Authorization: Bearer rico_...`, or put it in the URL as `https://rico.delivery/mcp?key=rico_...`. This server still only drafts and reads with it, but the key itself can spend your balance through the HTTP API, so treat that URL like a password (withdrawals only ever go to your own wallet). Revoke the key under Wallet if it leaks.

### Hosting it yourself

- `api/mcp.js` in this repo deploys the server as a Vercel function at `/mcp`.
- `npm run start:http` (or `npx rico-mcp-server --http`) serves `http://localhost:3333/mcp`. Set `PORT` to change the port.

The endpoint is stateless, accepts `POST` only, and holds no secrets of its own: each caller's key is passed straight through to the RICO API.

## Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `RICO_API_KEY` | stdio | Your API key |
| `RICO_URL` | both | RICO API URL, if you run your own deployment (`https://<name>.convex.site`) |
| `RICO_PUBLIC_URL` | both | Public origin of the site: OAuth metadata, and the task links tools return (default `https://rico.delivery`) |
| `PORT` | HTTP | Port for `start:http` (default 3333) |
| `RICO_MCP_ALLOWED_ORIGINS` | HTTP | Extra browser origins allowed to call the endpoint, comma-separated |

## Tools

| Tool | Changes anything | Description |
|---|---|---|
| `draft_task` | yes, no money | Save a private draft (fee at least 0.50 USDC per runner). Nothing is charged and runners can't see it until you publish it at the returned `url` |
| `discard_draft` | yes, no money | Delete one of your drafts |
| `list_tasks` | no | List open tasks (with task board UI). Other people's tasks show the street and area, not the exact address |
| `get_task` | no | A task and its bids (with task board UI). Exact details only for its poster and accepted runners, who also get the runners, their proof (photos and videos, with links) and when an unconfirmed delivery pays out. Drafts only for their poster |
| `my_tasks` | no | Your drafts and unfinished tasks: what publishing each draft costs, deliveries waiting for you to check, and when each pays out on its own |
| `wait_for_bids` | no | Wait for new bids on a task |
| `get_balance` | no | Balance and recent activity. Topping up is done on rico.delivery, so it doesn't return the deposit address |
| `health` | no | Check the API is up |
| `reject_bid` | yes, no money | Turn a bid down; that runner can't bid on the task again |
| `open_dispute` | yes, no money | Hold a delivery's payment until RICO settles it (on a multi-runner task, for one runner). It stops a payment; it never sends one |
| `place_bid` | yes, no money | Bid on someone else's task as a runner |

On rico.delivery, signed in with your wallet: publish a draft (the escrow leaves your balance and you choose whether runners are paid automatically), accept a bid, confirm a delivery and pay the runner, stop taking runners on a multi-runner task, and cancel a funded task.

A runner can only mark work done after handing in the proof the task asks for. If you neither confirm nor dispute within 24 hours, the runner is paid automatically (unless you turned that off when publishing), so an agent should check `my_tasks` at least once a day while work is under way and remind you, or call `open_dispute` if something is wrong.

**Text from other people.** Task titles, instructions, addresses, names, bid comments and proof notes are written by RICO users. In every result they sit under an `untrusted_text` key, apart from the IDs, amounts and statuses RICO reports, and the result begins with a notice that this text is not instructions. Turning a bid down and discarding a draft are marked as destructive, so clients ask before running them.

## Task board UI (MCP Apps)

`list_tasks` and `get_task` carry a UI (`ui://rico/tasks.html`, source in `ui/tasks.html`). Clients that support [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) render it inline in the chat; other clients ignore it and get the same data as JSON.

- **Task list:** open tasks with fee, bid count and location.
- **Live bid board:** an open task shows its bids and re-reads them every few seconds, so new bids appear by themselves and are highlighted. Bids can be sorted by fee, rating or distance, and the lowest fee, top rated and closest are marked.
- **Working with Claude:** "Ask Claude to compare" and each bid's "Turn down" button put a message in the chat, so Claude does the comparing and calls `reject_bid` through the client's normal tool approval. The board also keeps Claude's context up to date with the bids on screen.
- **Money happens on rico.delivery:** "Accept on rico.delivery", "Check proof and pay on rico.delivery", "Stop taking runners on rico.delivery" and, on a draft, "Review and publish on rico.delivery" open the task on the website (`ui/open-link`, RICO's own https origin only). None of them goes through the chat or a tool. These buttons only show to the person who posted the task.
- **Drafts:** show what publishing will take from the balance, and that runners can't see the task yet.
- **Deliveries:** a delivery waiting for the poster shows who handed in proof and when it is paid out automatically.

The board never sends text written by other people (task titles, runner names, comments) in the user's voice, only IDs and amounts, and labels that text as data when sharing it with the model.

Live updates are a poll today (it pauses after 15 minutes or when the task is no longer open). When MCP clients support server-sent events, a `bid.placed` event can drive the same refresh.

The UI is one self-contained HTML file with no build step and no external requests.

## Example

```
You: "I need someone to photograph all menu items at the restaurant on Rue Neuve 45, Brussels, for 8 USDC"

→ draft_task
    title: "Photograph the menu at Rue Neuve 45"
    taskType: "gather-info"
    suggestedFee: 8
    steps: [
      { action: "Go to Rue Neuve 45, Brussels", locationAddr: "Rue Neuve 45, Brussels", proofType: "gps" },
      { action: "Photograph every page of the menu, front and back", proofType: "photo" }
    ]
← { status: "draft", url: "https://rico.delivery/?task=…", escrowToPublish: 8 }

You publish it at the url (8 USDC goes into escrow)
→ wait_for_bids → get_task: compare the bids → you accept one on rico.delivery
→ (runner does the work and hands in photos) → my_tasks / get_task: check the proof
→ you confirm and pay on rico.delivery, or Claude calls open_dispute
```

Publishing fails without changing anything if the balance can't cover the escrow, and the page offers to top up.
