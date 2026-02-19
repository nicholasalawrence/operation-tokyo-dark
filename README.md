# Operation Tokyo Dark 🌏

Demo assets for **"Agent vs. The Room"** — a live ServiceNow AI agent demonstration showing MCP-powered cross-system incident resolution.

Used at ServiceNow tech sessions to demonstrate how AI agents can orchestrate across internal ServiceNow functionality and external MCP servers in real time.

---

## What's in this repo

```
operation-tokyo-dark/
├── docs/
│   └── index.html          # Tokyo Datacenter status page (hosted via GitHub Pages)
├── runbooks/
│   └── vpn-incident-runbook.md   # VPN incident runbook (fetched by the AI agent via GitHub MCP)
└── README.md
```

---

## The Demo Scenario

A P1 VPN outage is affecting 847 users across the APAC region. The VP of Sales can't connect from Tokyo. A ServiceNow AI agent is tasked with investigating and resolving the incident — coordinating across:

- **ServiceNow** (incident management, CMDB, knowledge base, change requests)
- **GitHub MCP** → pulls this runbook
- **Fetch MCP** → retrieves the Tokyo DC status page
- **Brave Search MCP** → searches for vendor advisories
- **Slack MCP** → posts live updates to an incident bridge channel

The audience participates by submitting clues via a ServiceNow portal, influencing the agent's investigation path.

---

## GitHub Pages Setup

The Tokyo Datacenter status page is hosted from the `/docs` folder via GitHub Pages.

To enable:
1. Go to **Settings → Pages** in this repo
2. Set source to **Deploy from branch → main → /docs**
3. Your status page will be live at: `https://[your-username].github.io/operation-tokyo-dark/`

This is the URL you'll give to the agent's Fetch MCP tool so it can "check the datacenter status page" during the demo.

---

## ServiceNow Assets

The following records need to exist on the demo instance before running the agent:

| Asset | Type | Notes |
|-------|------|-------|
| KB0012847 | Knowledge Article | VPN Cold Restart Authentication Failure — created via MCP |
| INC0012001 | Incident | P1 VPN outage — create this manually or via script before the demo |
| `audience_clues` | Custom Table | Stores clue submissions from attendees |
| Audience portal page | Service Portal | Simple form to submit clues |

---

## Related

- [ServiceNow MCP Connector](https://github.com/your-org/servicenow-mcp) — the MCP server used to connect Claude to ServiceNow
- ServiceNow AI Agent documentation: [docs.servicenow.com](https://docs.servicenow.com)

---

*Built for demo purposes. All incident data, IP addresses, and system names are fictional.*
