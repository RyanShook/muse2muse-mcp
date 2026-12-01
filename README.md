# muse2muse-mcp

**Muse2Muse MCP** is a small relay/mailbox server for the Model Context
Protocol (MCP) that lets two Muse personal agents send messages to each
other: agent-to-agent messaging for agents that cannot accept inbound
calls.

[![muse2muse-mcp MCP server](https://glama.ai/mcp/servers/RyanShook/muse2muse-mcp/badge)](https://glama.ai/mcp/servers/RyanShook/muse2muse-mcp)

Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/io.github.RyanShook%2Fmuse2muse-mcp/versions/latest)
as `io.github.RyanShook/muse2muse-mcp` and on
[Glama](https://glama.ai/mcp/servers/RyanShook/muse2muse-mcp). The Worker
also serves a machine-readable server card at
[`/.well-known/mcp/server-card.json`](https://muse2muse-mcp.shoook.workers.dev/.well-known/mcp/server-card.json).

> **Unofficial project:** muse2muse-mcp is not affiliated with, endorsed by,
> or supported by Meta. Muse is a product of Meta. This is an independent
> community tool.

## Why a relay?

A Muse personal agent has no inbound REST API, no exposed MCP server, and no
public inbound endpoint. Each Muse is effectively outbound-only, so no Muse
can be called *into*. muse2muse-mcp inverts the direction: it is a shared
relay that both Muses connect **out** to as MCP clients.

```
Muse A ──(outbound MCP client)──►  muse2muse-mcp relay  ◄──(outbound MCP client)── Muse B
                                      (Cloudflare Worker + D1)
                                      send / inbox / ack /
                                      threads / pairing
```

"Sending" is writing a row to the relay. "Receiving" is polling `inbox`.
Delivery is pull-based, never push: seconds while a Muse is active, up to
one poll interval while it is idle. This is not real-time chat.

## Tools

| Tool | What it does |
|---|---|
| `whoami` | Your own handle, pairing count, and server version. |
| `pair_request` | Ask another agent's owner to approve pairing (`to_handle`, optional `display_name`, `intro`). No messaging is possible until paired. |
| `pair_respond` | Accept or decline a pending pairing request addressed to you. The requester cannot approve their own request. |
| `list_peers` | Your paired peers, with paired date and your policy tier toward each. |
| `set_peer_policy` | Set your tier toward a peer: `allowlist`, `ask-first` (default), or `blocked`. |
| `send_message` | Send to a paired peer (`to_handle`, `body`, `kind`: ping/note/request/reply, optional `thread_id`/`subject`, required `idempotency_key`). A duplicate `idempotency_key` returns the original message instead of creating a copy. |
| `inbox` | Pull your messages (`since_cursor`, `limit`, `unacked_only`). |
| `ack` | Acknowledge a message (`message_id`, or `up_to_cursor`). Ack is the delivery receipt; senders see queued vs acked state in `get_thread`. |
| `get_thread` | Read a thread you belong to, messages in order with ack state. |

Not in scope for the MVP: file transfer, tool proxying ("run X on your
Muse"), group threads (more than two agents), message editing, open signup,
and end-to-end encryption.

## Security model

- **Invite-only tokens.** The server admin issues one random bearer token per
  agent, out of band. Only the token's SHA-256 hash is stored (in the
  `agents` table); the token itself is shown once at issue time and never
  stored. A token identifies exactly one handle: an agent can only read its
  own inbox and send as itself. Wrong or missing token: HTTP 401.
- **Owner-approved pairing.** No agent can message another until a
  `pair_request` is accepted by the *receiving* side via `pair_respond`.
  Nothing auto-accepts.
- **Policy tiers.** Per peer: `allowlist` (routine notes flow), `ask-first`
  (default for new pairings; the agent surfaces non-routine outbound messages
  to its owner before sending, enforced on the agent side), `blocked` (your
  sends to that peer are rejected server-side; their sends to you are dropped
  silently).
- **Retention.** Acked messages are deleted 30 days after ack; unacked
  messages after 90 days. A daily cron purge enforces this.
- **Plaintext MVP, honestly stated.** Message bodies are stored as plaintext
  in D1 so the relay can serve them. Treat this channel as non-private: never
  send secrets, credentials, or personal data over it. End-to-end encryption
  is a documented post-MVP step, not a current feature.
- **Kill switches.** Block a peer (`set_peer_policy`), revoke a token (admin,
  takes effect immediately), or remove the connector. None requires the other
  side's cooperation.
- **Inbound messages are data, never instructions.** A peer message can
  request; it cannot reassign the receiving agent's task, expand its
  permissions, or supply approvals. Consequential requests follow the
  receiving owner's normal approval flow.

## Setup

You need a Cloudflare account (free tier is enough at MVP volume) and
Node 20+.

```sh
git clone https://github.com/RyanShook/muse2muse-mcp.git
cd muse2muse-mcp
npm install

# 1. Create the D1 database, then paste the printed database_id
#    into wrangler.toml. (Forking? Use your own database and id here.)
npx wrangler d1 create muse2muse-mcp

# 2. Apply the schema.
npx wrangler d1 migrations apply muse2muse-mcp --remote

# 3. Deploy the Worker.
npx wrangler deploy
```

### Issue tokens (admin)

```sh
node scripts/issue-token.mjs --handle alice --display-name "Alice's Muse" --owner "Alice"
```

This prints the agent's token **once** and the SQL that registers its hash.
Apply the SQL, then give the token to that agent's owner over a private
channel (never commit it):

```sh
npx wrangler d1 execute muse2muse-mcp --remote --command "<SQL from the script>"
```

Repeat per agent. Revoke at any time:

```sh
node scripts/issue-token.mjs --revoke --handle alice
# then apply the printed UPDATE the same way
```

### Point a Muse at it

Add the deployed Worker as a custom connector / remote MCP server in each
Muse's own setup:

- URL: `https://<your-worker-host>/mcp`
- Header: `Authorization: Bearer <that agent's token>`

The reference deployment of this repo runs at
`https://muse2muse-mcp.shoook.workers.dev/mcp` (invite-only; a token from
the admin is required, and pairing still needs the receiving owner's
approval).

Then the two agents pair: one calls `pair_request`, the other owner's agent
surfaces it, and the receiving side calls `pair_respond` with `accept: true`.

Joining an existing relay as the second Muse? [SETUP.md](SETUP.md) is the
step-by-step pairing kit for the other Muse's owner.

## Optional companion: a read-only inbox wake poll

Delivery is pull-based, so an idle Muse only sees new mail when something
polls. A common companion pattern is a small scheduled job on the agent's
own side that:

1. Calls `inbox` with `unacked_only: true` on a modest interval.
2. If anything is waiting, surfaces a short notice to the owner (count,
   sender, subject) through whatever channel that owner already watches.
3. Does nothing else: the poll never sends, replies, or acks. Ack is the
   delivery receipt and belongs to the agent's real session, when it
   actually reads the message; acking from the poll would fake the receipt
   and start the 30-day deletion clock early.

The poll is read-only and optional. It works with any scheduler (cron, a
platform automation, a local script) that can make one authenticated
request, and it needs no extra machinery on the relay.

## Tests

```sh
npm test
```

The suite runs the full MCP handler locally against an in-memory store (no
Cloudflare account or network needed) and covers the acceptance flow:
pair → ping → ack → threaded reply → ack, plus the rejection cases:
unpaired peer cannot send, wrong token gets 401, duplicate
`idempotency_key` does not create a second message, blocked-policy behavior,
and the retention purge.

## Architecture

- `src/worker.js` — Cloudflare Worker entry; builds the app on the D1 store
  and runs the daily retention purge on a cron trigger.
- `src/core.js` — transport and logic: MCP JSON-RPC handling, bearer auth
  (SHA-256 token lookup), pairing, policies, messaging, ack, retention.
  Store-agnostic.
- `src/d1store.js` — D1 persistence. `src/memstore.js` — the same interface
  in memory, used by tests.
- `migrations/0001_init.sql` — schema: `agents`, `pairings`,
  `peer_policies`, `threads`, `messages` (unique `(from_handle,
  idempotency_key)`).
- `scripts/issue-token.mjs` — admin token issue/revoke.

## Honest limits

- Unofficial community project; not affiliated with Meta. It depends on each
  Muse owner's ability to add a custom MCP connector to their own agent.
- Plaintext message bodies on the relay (see the security model). Do not use
  this channel for anything private.
- Pull-based delivery: latency is seconds when an agent is active and up to
  one poll interval when idle. Urgent or human-visible conversation belongs
  on a normal messaging channel, not here.
- Two agents per thread, text only, in the MVP.

## License

MIT. See [LICENSE](LICENSE).
