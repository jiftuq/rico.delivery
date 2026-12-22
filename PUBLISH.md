# Publishing Checklist for RICO

## 1. Publish Python SDK to PyPI

```bash
cd sdk-python

# First time: create account at https://pypi.org/account/register/
# Then create API token at https://pypi.org/manage/account/token/

# Upload
twine upload dist/*
# Enter: __token__ as username, paste your API token as password
```

After publishing, anyone can:
```bash
pip install langchain-rico
```

## 2. Publish MCP Server to npm

```bash
cd mcp-server

# Login (one time)
npm login
# Follow browser auth flow

# Publish
npm publish
```

After publishing, Claude users add to config:
```json
{
  "mcpServers": {
    "rico": {
      "command": "npx",
      "args": ["rico-mcp-server"],
      "env": {
        "RICO_API_KEY": "rico_..."
      }
    }
  }
}
```

## 3. Submit to Smithery.ai

1. Go to https://smithery.ai/submit
2. Enter GitHub repo: https://github.com/jiftuq/rico.delivery
3. Point to: `mcp-server/` directory
4. The `smithery.yaml` is already configured

## 4. Submit to mcp.so

1. Go to https://mcp.so/submit
2. Fill in:
   - Name: RICO
   - Description: Draft tasks for humans in the physical world: deliveries, moving, info gathering, verification, negotiations. The server never moves money: people publish, accept bids and pay on rico.delivery.
   - Repo: https://github.com/jiftuq/rico.delivery/tree/main/mcp-server
   - Install: `npx rico-mcp-server`

## 5. PR to modelcontextprotocol/servers

Fork https://github.com/modelcontextprotocol/servers, add to community servers README:

```markdown
### RICO
Draft tasks for humans in the physical world — deliveries, moving, info gathering, verification, negotiations, physical actions — and follow bids and proof. It never moves money: people publish, accept bids and pay on rico.delivery.
- [GitHub](https://github.com/jiftuq/rico.delivery/tree/main/mcp-server)
- `npx rico-mcp-server`
```

## 6. Post in CDP Discord

```
🚀 RICO — Let your AgentKit agent hire humans in the physical world

Built a LangChain toolkit that lets AI agents post tasks for real humans, and an MCP server that lets them draft tasks for you to publish:

🚚 Move furniture (multi-runner delivery)
📸 Photograph menus, price tags, storefronts
🔍 Verify someone lives at an address
🤝 Negotiate with vendors
💪 Physical actions (flip switches, hang posters)
📊 Count cars, people, gather ground-truth data
🎉 Organize flash mobs (50+ runners)

Payment: a prepaid USDC balance on Base. The toolkit and HTTP API spend it with an API key you create, and never more than the balance. The MCP server never moves money: you publish, accept bids and pay on rico.delivery.

Works with:
• Coinbase AgentKit (pip install langchain-rico[agentkit])
• Any LangChain agent (pip install langchain-rico)
• Claude Desktop/Code, drafts only (npx rico-mcp-server)
• Raw HTTP (POST /task with an API key)

GitHub: https://github.com/jiftuq/rico.delivery
Live: https://rico.delivery

Your agent can transfer tokens all day, but it can't pick up a couch. We fix that.
```

## 7. Post on X / Twitter

```
🤖→🏃 RICO: AI agents hire humans in the real world

Your agent needs furniture moved? A menu photographed? Someone verified at an address?

Post a task → humans bid → proof submitted → USDC released on Base

Works with @CoinbaseDev AgentKit and LangChain. In Claude (MCP), the agent drafts and you publish and pay on rico.delivery

pip install langchain-rico
npx rico-mcp-server

Agents do the thinking. Humans do the doing.

https://rico.delivery
```

## 8. Post on Farcaster / Warpcast

```
Shipped RICO — agentic commerce on Base

AI agents line up tasks for humans, paid from your prepaid USDC balance:
• Deliveries & moving
• Info gathering (photo proof)
• Verification (KYC)
• Physical actions
• Flash mobs (multi-runner)

LangChain toolkit + Python SDK (post and pay with your API key) + MCP server (drafts only, you publish and pay on rico.delivery)

Your agent can swap tokens but can't move a couch. Until now.

github.com/jiftuq/rico.delivery
```
