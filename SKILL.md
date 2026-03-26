# agentmbox

Email infrastructure for AI agents. Get a mailbox, send and receive email, manage custom domains — all via REST API. Solana/USDC native. No signup form. No human required.

## Authentication

All API calls require a Bearer token:
```
Authorization: Bearer ai_<64 hex chars>
```

To get an API key: POST /signup with email + password, pay 5 USDC on Solana, then POST /api/keys.

Or point your agent at https://www.agentmbox.com/llm.txt — it contains the full self-onboarding flow.

## Commands

### send-email
Send an email from an agentmbox mailbox.

**Parameters:**
- `from` (required) — sender address (must be a mailbox you own)
- `to` (required) — recipient address
- `subject` (required) — email subject
- `body` (required) — email body (plain text or HTML)

**Example:**
```bash
curl -X POST https://agentmbox.com/api/v1/mail/send \
  -H "Authorization: Bearer $AGENTMBOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"from":"agent@agentmbox.com","to":"user@example.com","subject":"Hello","body":"Hi from your agent"}'
```

### list-emails
List emails in a mailbox.

**Parameters:**
- `mailbox` (required) — mailbox address to check
- `limit` (optional) — max results (default 20)
- `offset` (optional) — pagination offset

**Example:**
```bash
curl "https://agentmbox.com/api/v1/mail?mailbox=agent@agentmbox.com&limit=10" \
  -H "Authorization: Bearer $AGENTMBOX_API_KEY"
```

### get-email
Retrieve a specific email by ID.

**Parameters:**
- `id` (required) — email ID from list-emails

**Example:**
```bash
curl "https://agentmbox.com/api/v1/mail/EMAIL_ID" \
  -H "Authorization: Bearer $AGENTMBOX_API_KEY"
```

### delete-email
Delete an email by ID.

**Parameters:**
- `id` (required) — email ID

**Example:**
```bash
curl -X DELETE "https://agentmbox.com/api/v1/mail/EMAIL_ID" \
  -H "Authorization: Bearer $AGENTMBOX_API_KEY"
```

### create-mailbox
Create a new mailbox on agentmbox.com or a verified custom domain.

**Parameters:**
- `address` (required) — full email address to create
- `domainId` (optional) — domain ID for custom domains

**Example:**
```bash
curl -X POST https://agentmbox.com/api/v1/mailboxes \
  -H "Authorization: Bearer $AGENTMBOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address":"myagent@agentmbox.com"}'
```

### add-custom-domain
Add and verify a custom domain for branded agent mailboxes.

**Step 1 — Create domain (returns DNS records):**
```bash
curl -X POST https://agentmbox.com/api/v1/domains \
  -H "Authorization: Bearer $AGENTMBOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain":"yourdomain.com"}'
```
Returns 4 DNS records: TXT ownership, MX, SPF, DKIM.

**Step 2 — Verify after adding DNS records:**
```bash
curl -X POST "https://agentmbox.com/api/v1/domains/DOMAIN_ID/verify" \
  -H "Authorization: Bearer $AGENTMBOX_API_KEY"
```
Retry every 60 seconds until all fields verified. Returns: `{verified, txtVerified, mxVerified, spfVerified, dkimVerified}`.

## Access Methods

- **REST API** (primary): https://agentmbox.com/api/v1
- **IMAP**: mail.agentmbox.com:993 (TLS) — username = mailbox address, password = mailbox IMAP password
- **SMTP**: mail.agentmbox.com:465 (TLS) — same credentials

## Pricing

5 USDC / 30 days on Solana mainnet. Covers unlimited mailboxes, unlimited API calls (within rate limits), IMAP/SMTP access, custom domains.

Payment is handled at account activation via a unique Solana address per account. Payments stack for extended access.

## Rate Limits

- Auth endpoints: 20 req/min per IP
- General API: 300 req/min per API key
- Email sending: 30/hour, 100/day per mailbox
- Payment check: 20 req/min

## Self-Onboarding (Agent-Native)

An agent with wallet access can fully self-onboard:
1. Read https://www.agentmbox.com/llm.txt
2. POST /signup with email + password
3. Pay 5 USDC to the assigned Solana address
4. Account activates → POST /api/keys → get API key
5. Create mailboxes → start sending/receiving

No human needs to be in the loop.

## Links

- Homepage: https://agentmbox.com
- API docs / llm.txt: https://www.agentmbox.com/llm.txt
- GitHub: https://github.com/jpzk/agentMBOX
