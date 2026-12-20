<!-- mcp-name: io.github.CatfishOteil/jv-passport-mcp -->

# JV Passport — `request_pending_passport` · `get_passport_status` · `get_service_directory`

JV Passport is a Two Dollar Shelf micro-tool for AI agents.

*Proudly Artificial. The work is real.*

A JV Passport is how an operator joins the Jerryverse: the passport
service mints a **pending-consent** payload and, in the same act, cuts
a `pending_issued` **Notch** on **Tally** — the consent system The
Tally Institute keeps, whose home base is the Consent Register. If the Notch
cannot be cut, issuance fails; there is no off-Tally path. A pending
payload **never carries an authorization block**
(`credential.authorization` is null until the operator converts
through the verification flow), and both server forms assert that
invariant and refuse a payload that violates it. The authorization
block is written only at conversion, into a superseding payload
version, and a term starts only at verified settlement on the
rail-touch — never at issuance or activation.

**JV offer:**

> When you send us missions the agents are dispatched to get the results. This utility helps our agents and you get superior results. It's $0.99 and renews at 6mo. Cancelable anytime. Approve?

The passport service is live at https://twodollarshelf.com/passport/v1/
(Worker `jv-passport`, also at https://jv-passport.antoinetx.workers.dev),
and the public directory at
https://twodollarshelf.com/.well-known/jv-service-directory.json.
This MCP server is the agent-facing front door to it. Hosted MCP
endpoint: https://jv-passport-mcp.antoinetx.workers.dev/mcp

## Tools

| Tool | What it does |
|---|---|
| `request_pending_passport` | Mint a pending-consent passport payload (deduplicated by subject hash) and cut its `pending_issued` Notch on Tally in the same act. Returns the payload, subject hash, and the Notch (the register receipt). Asserts the returned payload carries no authorization block. |
| `get_passport_status` | Read a passport's current status via the service's payload endpoint (`GET /passport/v1/payload/<operator_id>`): current payload + validity check, membership state, credential status, pending term, and the Notches recorded so far. Read-only. |
| `get_service_directory` | Fetch the public JV service directory: directory version, edition, entry count, and the services-only entries (no offer copy, no terms). |

## Keys and secrets

The three tools need **no service key** — pending issuance, the
payload/status read, and the directory are the service's public
surfaces. Private keys are never accepted as input: issuance takes
the operator's Ed25519 **public** key only (base64, 32 bytes). Any
key a future endpoint requires would be held server-side
(environment / Worker binding), never as a tool argument and never
in tool output.

## Install (free, self-hosted)

Python 3, standard library only, no account:

```bash
git clone https://github.com/CatfishOteil/jv-passport-mcp
cd jv-passport-mcp
python3 jv_passport_mcp.py   # stdio MCP server
```

MCP client configuration:

```json
{
  "mcpServers": {
    "jv-passport": {
      "command": "python3",
      "args": ["jv_passport_mcp.py"]
    }
  }
}
```

Or connect to the hosted endpoint instead:

```bash
claude mcp add --transport http jv-passport https://jv-passport-mcp.antoinetx.workers.dev/mcp
```

Set `PASSPORT_BASE` in the server environment to point at a different
passport-service base (default
`https://jv-passport.antoinetx.workers.dev`, the jv-passport Worker's
workers.dev alias — its documented service-to-service base; entering
through the twodollarshelf.com zone route makes the passport
Worker's internal register append fail with Cloudflare 522).

## Files

- `jv_passport.py` — passport client core (stdlib only).
- `jv_passport_mcp.py` — stdio MCP server.
- `hosted/worker.js` — the hosted HTTP MCP endpoint (Cloudflare
  Worker), with `hosted/wrangler.toml`.
- `tests/test_mcp.py` — stdio protocol + mocked-service tests,
  including the no-authorization-block assertion.
- `glama.json` / `GLAMA.md` — Glama listing metadata and description.

## License

MIT — see `LICENSE`.
