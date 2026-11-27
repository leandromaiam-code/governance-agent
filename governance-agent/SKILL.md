---
name: governance-agent
description: Use when defining or implementing the governance rules of a product or AI agent - which actions with an effect outside the system need a gate, at which approval bands, who approves, who is informed, where each client approves and gets notified, and how to prove the rule was checked before the action. Works in English and Portuguese. Trigger phrases (English) "governance", "approval rules", "approval bands", "approval limits", "who approves above", "two approvers", "nothing sent without confirmation", "human in the loop", "payment above the limit", "CEO approval", "approval gate", "audit trail", "decision log", "who approves this?". Trigger phrases (Portuguese) "governança", "alçada", "alçadas de aprovação", "quem aprova acima de", "dois aprovadores", "nada enviado sem confirmação", "aprovação do CEO", "porta antes da ação", "trilha de auditoria", "quem aprova isso?". Three parts: two-layer onboarding (product and client), the gate in the code, and reviewing a spec or PR against the rules.
---

# governance-agent: define the rules, then build the gate

The real work is the **definition**. The gate code is small and always the same. So the order is fixed: first the onboarding produces the rules, then the implementation reads them. A spec or code without a rule doesn't pass.

The definition has **two layers**:

| Layer | Who answers | What it defines | Where it lives |
|---|---|---|---|
| **Product** | the product owner, once | catalog of actions, default approval bands, the floor no client can loosen | `governance/rules.json` in the repo, by pull request |
| **Client** | the admin of each client (tenant), at the start and whenever they want to change | their bands (amounts and approvers), where they approve, which channel reaches each role, where and when each role is informed | table `governance_config` (one version per client, insert only) |

A client with no configuration of its own uses the product defaults. No client configuration can go below the product floor.

## Language

- Talk and write the documents in the language the person writes in: English or Portuguese. If you can't tell, ask once: "English or Portuguese? / Inglês ou português?"
- English: follow this file and write `docs/GOVERNANCE.md`.
- Portuguese: read `guia-pt.md` (same folder, the same method in Portuguese), follow it and write `docs/GOVERNANCA.md`.
- Code, JSON keys, table names and level codes are always in English, in both languages, so there is a single implementation.

## When to use

- A new product or agent that will send, charge, pay, publish, delete or call a paid service.
- A spec or PR rejected because it acts without confirmation, ignores a limit, mixes clients' data or sends something automatically.
- Requests like "this needs approval", "it can't send on its own", "above $X the CEO approves".
- A new client joining a product that already has `rules.json` (client layer only).

## Part 1 — Onboarding

### 1.1 Inventory before asking

Don't ask what the code can answer. Scan the product repository and list **every action with an effect outside the system**:

```bash
# in the product repository
rg -n --no-heading -i \
  -e 'sendMessage|sendText|whatsapp|twilio' \
  -e 'sendEmail|resend|smtp|nodemailer|mailgun' \
  -e 'stripe\.(charges|paymentIntents|refunds|subscriptions|transfers|payouts)' \
  -e 'fetch\(|axios\.|got\(' \
  -e '\.delete\(|DELETE FROM|TRUNCATE|DROP ' \
  -e 'instagram|graph\.facebook|tiktok|publish' \
  -e 'openai|anthropic|gemini|elevenlabs' \
  src app lib api functions 2>/dev/null
```

Adjust the patterns and folders to the project's stack. For each finding, note: the action name (verb + object, e.g. `pay_supplier`), where it is (file:line), who triggers it (user, scheduled job, agent), what changes outside (message, money, public data, deleted data, cost) and **what can be measured** (amount in cents, quantity, number of recipients). The measure is what becomes the approval band.

Also read the rules and assumptions the project already has (`CLAUDE.md`, `docs/`, any rules file) so you don't contradict what was already decided.

### 1.2 The 4 levels

Every band falls into one of these levels:

| Level | Code | What the gate does |
|---|---|---|
| **Do without notice** | `do` | executes and records; nobody is notified |
| **Do and inform** | `do_and_inform` | executes, records and notifies the informed roles afterwards |
| **Ask for approval, then do** | `approve_then_do` | doesn't execute; opens a request for the band's approvers; executes only after the approvals are recorded |
| **Never do** | `never_do` | always refuses, even with approval, and records the refusal |

### 1.3 Approval bands

An action doesn't have just one level: it has **bands**, ranges in increasing order of the measure. Each band defines:

| Field | What it is | Example |
|---|---|---|
| `up_to` | the band's ceiling in the measure (cents, quantity). The last band has no ceiling | `500000` ($5,000.00) |
| `level` | one of the 4 levels | `approve_then_do` |
| `approvers` | roles that can approve (any of them) | `["role:manager", "role:ceo"]` |
| `min_approvals` | how many different people must approve | `2` |
| `inform` | roles notified after execution (also in `approve_then_do`) | `["role:finance"]` |
| `on_expire` | what happens if nobody approves in time: `deny` (default) or `escalate` to the next band's approvers | `escalate` |

The **measure** and the **period** belong to the action:
- `measure`: `amount_cents`, `quantity`, `recipients` or none (an action with no measure has a single band).
- `per`: `request` (only the current request) or `day` / `week` / `month` (sum of what was executed in the period + the current request, read from the log). With `per: month`, ten payments of $1,000 count as $10,000.

Example bands for `pay_supplier`:

| Band | Level | Approves | Minimum | Informed |
|---|---|---|---|---|
| up to $1,000 | do and inform | — | — | finance (daily digest) |
| up to $10,000 | approve, then do | manager or CEO | 1 | finance |
| up to $100,000 | approve, then do | CEO | 1 | finance, partners |
| above | approve, then do | CEO and partner | 2 | finance, partners |

**Product floor:** in `rules.json`, each action may have a `min_level` (the client can't configure anything below it), and the product has `never_global` (always `never_do`; no client can enable it). Order from loosest to strictest: `do` < `do_and_inform` < `approve_then_do` < `never_do`.

### 1.4 Where to approve and where to be informed (per client)

Fixed separation: **approval happens on an authenticated screen; channels only call the person there.**
- Approval is a click on a screen with the approver's session and role checked on the server, which records an `approved` row. A "YES" replied by WhatsApp or email never counts, and neither does a link that approves by itself: the link only opens the screen.
- A notice never asks for an action; if it does, it's an approval.

Each client picks its own options. The product only defines which options it offers and the default.

**Where to approve** (the client picks one; can change per action):

| Option | Code | Notes |
|---|---|---|
| The product's Approvals screen | `product` | default for a product with clients; queue of requests showing what will be done, amount, who asked, band and deadline |
| The owner's internal panel | `internal` | when the product is used only by the owner's own team and decisions already go to an internal panel; the panel's answer calls the product's approval endpoint |
| The client's own system | `external` | when the client approves in its own system (ERP, portal): the product exposes an authenticated `POST /governance/approve` for that system to call; the role check stays on the product's server |

**How to call each role** (the client picks per role; each person can narrow it in their own settings, within what the client allowed):

| Channel | Code | Notes |
|---|---|---|
| Push notification | `push` | the product's web push |
| Badge on screen | `badge` | pending counter in the menu; always on |
| Email | `email` | summary + link to the screen only |
| WhatsApp | `whatsapp` | summary + link only |
| Slack / Teams | `slack`, `teams` | the client's webhook; summary + link only |

**Reminder and deadline** (per client, can change per action): reminder at `remind_hours` (default: half the deadline), through the same channels; after `expire_hours` (default 48 h), apply the band's `on_expire` and notify the requester. Nothing runs by default.

**Where and when to be informed** (per client, per action or per role):

| When | Code | Use |
|---|---|---|
| Immediately | `immediately` | a relevant single action (payment, message to a customer) |
| Daily digest | `daily_digest` | high volume, low risk |
| Weekly digest | `weekly_digest` | routine |

Where: the same channels as the call table (`push`, `email`, `whatsapp`, `slack`, `teams`) plus `product` (activity screen).

A failure to execute or to notify is not a notice: it goes to the error log / alerts, never to the approval queue.

**Suggested defaults** (suggestions only: the owner or the client decides; nothing applies without their answer):
- Internal use (only the owner's team): approval `internal` + `push`; notice `daily_digest`.
- Product with clients: approval `product`; call with `push`, `badge`, `email`; notice `immediately` for money and messages to third parties, `daily_digest` for the rest.

### 1.5 Product-layer questions (with the product owner, one round)

Build **one single** question with the inventory table already filled in and a proposal on each row. The owner only corrects.

**A. Actions**

| # | Question | Example answer |
|---|---|---|
| A1 | Is the list of actions complete? Is any action the product will have missing? | `refund_payment` is missing |
| A2 | What is each action's measure, and over what period does it add up? | payment: amount in cents, summed per month |
| A3 | What is the floor (`min_level`) no client can loosen? | message to an end customer: at least approval |
| A4 | What never happens, for any client (`never_global`)? | deleting data; crossing clients' data; AI calculating amounts |

**B. Default bands** (for each action with a measure)

| # | Question | Example answer |
|---|---|---|
| B1 | What are the bands and the level of each? | up to $1k do and inform; up to $10k approval; above, approval by two people |
| B2 | In each band, which roles approve and how many must approve? | up to $100k: CEO, 1; above: CEO and partner, 2 |
| B3 | In each band, who is informed? | finance always; partners above $10k |
| B4 | If nobody approves in time: deny, or move up to the next band? | move up |
| B5 | What is recorded as proof? | requester, band, level, decision, approvers, time |

### 1.6 Client-layer questions (with each client's admin)

Same rule: one round, with the product defaults already filled in. It can be done by the agent in conversation (the admin confirms) or on the product's **Governance** settings screen, which records the same thing.

| # | Question | Example answer |
|---|---|---|
| C1 | Which actions does this client use? (turning one off = `never_do` for them) | doesn't use WhatsApp messages |
| C2 | Do the band amounts work for you? (only within the floor) | approval from $5k, not $1k |
| C3 | Who holds each role? (people from the client; roles, never names, in the code) | CEO = person A; partners = persons A and B; finance = person C |
| C4 | Where do you approve? (`product`, `external`) | on the product's screen |
| C5 | How should each role be called? | CEO by WhatsApp and push; finance by email |
| C6 | Where and when is each role informed, per action? | payments immediately by push; the rest in the daily digest by email |
| C7 | Deadline to approve, and reminder? | 24 h, reminder at 8 h |

When saving, the gate checks each band against the product floor; anything below it is refused right away, with the reason.

Rules for the proposals:
- Bands, amounts, approvers and channels are decisions of the product owner or the client. The agent only suggests; no band goes in without their answer.
- Limits, approvers and channels are **per-client configuration**, never a constant in the code. No company name or fixed amount in the code.
- Money in cents (integer).
- When unsure between two levels, propose the stricter one and say so on that row.
- Calculating amounts and choosing the band is always deterministic code; AI only writes text.

### 1.7 Onboarding output

**Product layer**, by pull request in the product repository:
- `docs/GOVERNANCE.md` — the final tables, readable, with the date and who approved them.
- `governance/rules.json`:

```json
{
  "version": "2026-01-15",
  "approved_by": "product owner",
  "client_defaults": {
    "approval": { "where": "product", "remind_hours": 24, "expire_hours": 48 },
    "call": { "default": ["push", "badge", "email"] },
    "notice": { "default": { "when": "daily_digest", "where": ["product", "email"] },
                "by_action": { "pay_supplier": { "when": "immediately", "where": ["push"] } } },
    "options": { "approval": ["product", "external"], "channels": ["push", "badge", "email", "whatsapp", "slack", "teams"] }
  },
  "actions": {
    "pay_supplier": {
      "measure": "amount_cents", "per": "month", "min_level": "do_and_inform",
      "bands": [
        { "up_to": 100000,   "level": "do_and_inform", "inform": ["role:finance"] },
        { "up_to": 1000000,  "level": "approve_then_do", "approvers": ["role:manager", "role:ceo"], "min_approvals": 1, "inform": ["role:finance"], "on_expire": "escalate" },
        { "up_to": 10000000, "level": "approve_then_do", "approvers": ["role:ceo"], "min_approvals": 1, "inform": ["role:finance", "role:partner"] },
        {                    "level": "approve_then_do", "approvers": ["role:ceo", "role:partner"], "min_approvals": 2, "inform": ["role:finance", "role:partner"] }
      ],
      "record": ["requester", "amount_cents", "band", "level", "decision", "approvers", "time"]
    },
    "send_whatsapp_to_customer": {
      "measure": "quantity", "per": "day", "min_level": "approve_then_do",
      "bands": [
        { "up_to": 1, "level": "approve_then_do", "approvers": ["role:agent"], "min_approvals": 1 },
        {             "level": "never_do" }
      ]
    },
    "draft_report": { "bands": [ { "level": "do" } ] }
  },
  "never_global": ["delete_data", "cross_tenant", "secret_in_git"]
}
```

- Each action becomes a numbered rule with an owner in the project's rules (for example in `CLAUDE.md` or `docs/RULES.md`), so any agent or reviewer can check against it. Example: `GOV-PAY-SUPPLIER: bands by amount summed per month, floor do and inform; approvers and amounts come from the client's governance_config; never executes before the band's approvals`.

**Client layer**: a new row in `governance_config` (see 2.1), with `approved_by` = the admin who confirmed. The format is the same as `client_defaults` + `bands` per action; only what changes goes in:

```json
{
  "actions": {
    "pay_supplier": { "bands": [
      { "up_to": 500000,  "level": "do_and_inform", "inform": ["role:finance"] },
      { "up_to": 5000000, "level": "approve_then_do", "approvers": ["role:ceo"], "min_approvals": 1, "inform": ["role:finance"] },
      {                   "level": "approve_then_do", "approvers": ["role:ceo", "role:partner"], "min_approvals": 2, "inform": ["role:partner"] }
    ] },
    "send_whatsapp_to_customer": { "disabled": true }
  },
  "approval": { "where": "product", "expire_hours": 24, "remind_hours": 8 },
  "call": { "role:ceo": ["whatsapp", "push", "badge"], "role:finance": ["email", "badge"] },
  "notice": { "by_action": { "pay_supplier": { "when": "immediately", "where": ["push"] } },
              "default": { "when": "daily_digest", "where": ["email"] } }
}
```

Who holds each role lives in the product's own users/roles table (per tenant), not in this configuration. After saving, show the admin a readable summary of their configuration (Governance screen or a document).

## Part 2 — Implementation: the gate in the code

One single gate, called **right before** each action in the inventory. No action in `rules.json` can be called any other way (including `do` actions, so they stay in the log).

### 2.1 Database (Postgres), additive migration

The example uses Postgres with row-level security and a JWT carrying `tenant_id` in `app_metadata`; adapt the policy to how your product identifies the tenant.

```sql
-- decision log: insert only
create table if not exists <schema>.governance_decisions (
  id             bigint generated always as identity primary key,
  tenant_id      uuid not null,
  action         text not null,
  request_id     text not null,            -- idempotent id of the action (e.g. the payment id)
  requester      text not null,            -- user, scheduled job or agent
  rules_version  text not null,            -- version of rules.json
  config_version bigint,                   -- id of the governance_config row used (null = product defaults)
  band           int,                      -- index of the band applied
  measured_value bigint,                   -- measured value (cents, quantity), already summed over the period
  level          text not null check (level in ('do','do_and_inform','approve_then_do','never_do')),
  decision       text not null check (decision in ('allowed','awaiting_approval','denied','approved','rejected','expired','escalated','executed')),
  reason         text,
  data           jsonb not null default '{}',
  approver       text,                     -- one 'approved' row per approver
  created_at     timestamptz not null default now(),
  prev_hash      text,
  hash           text not null
);
create index if not exists governance_decisions_request on <schema>.governance_decisions (tenant_id, action, request_id, created_at);

-- per-client configuration: insert only; the tenant's most recent row applies
create table if not exists <schema>.governance_config (
  id          bigint generated always as identity primary key,
  tenant_id   uuid not null,
  config      jsonb not null,
  approved_by text not null,               -- the tenant admin who confirmed
  created_at  timestamptz not null default now()
);
create index if not exists governance_config_tenant on <schema>.governance_config (tenant_id, id desc);

alter table <schema>.governance_decisions enable row level security;
alter table <schema>.governance_config    enable row level security;
-- read per tenant; writes only from the server
create policy governance_read_tenant on <schema>.governance_decisions for select
  using (tenant_id = (auth.jwt() -> 'app_metadata' ->> 'tenant_id')::uuid);
create policy governance_config_read_tenant on <schema>.governance_config for select
  using (tenant_id = (auth.jwt() -> 'app_metadata' ->> 'tenant_id')::uuid);

-- protection: blocks updates and deletes on both tables (this protects data, it deletes nothing)
create or replace function <schema>.governance_insert_only() returns trigger language plpgsql as $$
begin raise exception '% is insert only', tg_table_name; end $$;
create trigger governance_no_update before update or delete on <schema>.governance_decisions
  for each row execute function <schema>.governance_insert_only();
create trigger governance_no_truncate before truncate on <schema>.governance_decisions
  for each statement execute function <schema>.governance_insert_only();
create trigger governance_config_no_update before update or delete on <schema>.governance_config
  for each row execute function <schema>.governance_insert_only();
create trigger governance_config_no_truncate before truncate on <schema>.governance_config
  for each statement execute function <schema>.governance_insert_only();
revoke update, delete, truncate on <schema>.governance_decisions, <schema>.governance_config from anon, authenticated;
```

Note for reviewers: the `BEFORE TRUNCATE` triggers above are protection. An automated "never delete data" check may flag them because the word TRUNCATE appears; that is a false positive.

The schema comes from an environment variable (e.g. `<PRODUCT>_DB_SCHEMA`), never hardcoded. Changing a client's configuration is always a new row; the history shows who changed what and when.

### 2.2 The gate (TypeScript, server side)

```ts
// lib/governance/gate.ts
import { z } from "zod";
import rules from "../../governance/rules.json";

export type Level = "do" | "do_and_inform" | "approve_then_do" | "never_do";
export type Decision = "allowed" | "awaiting_approval" | "denied";
const ORDER: Level[] = ["do", "do_and_inform", "approve_then_do", "never_do"];

const Band = z.object({
  up_to: z.number().int().nonnegative().optional(),
  level: z.enum(["do", "do_and_inform", "approve_then_do", "never_do"]),
  approvers: z.array(z.string()).default([]),
  min_approvals: z.number().int().min(1).default(1),
  inform: z.array(z.string()).default([]),
  on_expire: z.enum(["deny", "escalate"]).default("deny"),
});
export type Band = z.infer<typeof Band>;

const Request = z.object({
  tenantId: z.string().uuid(),
  action: z.string(),
  requestId: z.string().min(1),
  requester: z.string().min(1),
  data: z.record(z.unknown()).default({}),
});

// merges product + client and checks the floor. Also used when SAVING a client config (refuses anything below the floor).
export function effectiveRule(action: string, clientCfg: any) {
  const base = (rules.actions as Record<string, any>)[action];
  if (!base) throw new Error(`action without a governance rule: ${action}`); // new action without onboarding = error
  if ((rules.never_global as string[]).includes(action)) return { ...base, bands: [Band.parse({ level: "never_do" })] };
  const own = clientCfg?.actions?.[action] ?? {};
  if (own.disabled) return { ...base, bands: [Band.parse({ level: "never_do" })] };
  const bands: Band[] = (own.bands ?? base.bands).map((b: unknown) => Band.parse(b));
  bands.forEach((b, i) => {
    if (i < bands.length - 1 && b.up_to === undefined) throw new Error(`${action}: only the last band can have no ceiling`);
    if (i > 0 && b.up_to !== undefined && b.up_to <= (bands[i - 1].up_to ?? Infinity)) throw new Error(`${action}: bands out of order`);
    if (base.min_level && ORDER.indexOf(b.level) < ORDER.indexOf(base.min_level))
      throw new Error(`${action}: band ${i} below the product floor (${base.min_level})`);
    if (b.level === "approve_then_do" && b.approvers.length === 0) throw new Error(`${action}: band ${i} asks for approval with no approver`);
  });
  return { ...base, bands };
}

export function clientChannels(action: string, clientCfg: any) {
  const p = (rules as any).client_defaults, c = clientCfg ?? {};
  return {
    approval: { ...p.approval, ...c.approval, ...c.actions?.[action]?.approval },
    call: (role: string) => c.call?.[role] ?? c.call?.default ?? p.call?.[role] ?? p.call.default,
    notice: c.notice?.by_action?.[action] ?? c.notice?.default ?? p.notice.by_action?.[action] ?? p.notice.default,
  };
}

export async function gate(input: z.input<typeof Request>, deps: {
  clientConfig: (tenantId: string) => Promise<{ id: number; config: any } | null>; // most recent governance_config row
  periodSum: (tenantId: string, action: string, measure: string, per: string) => Promise<number>; // sum of 'executed' in the period
  approvals: (tenantId: string, action: string, requestId: string, band: number) => Promise<string[]>; // distinct, excluding the requester
  alreadyExecuted: (tenantId: string, action: string, requestId: string) => Promise<boolean>;
  openApproval: (p: { tenantId: string; action: string; requestId: string; band: number; approvers: string[]; missing: number;
                      channels: ReturnType<typeof clientChannels>; data: unknown }) => Promise<void>; // idempotent per request+band
  record: (row: Record<string, unknown>) => Promise<void>; // inserts into governance_decisions with chained hash
}): Promise<{ decision: Decision; level: Level; band: number; inform: string[] }> {
  const r = Request.parse(input);
  if (await deps.alreadyExecuted(r.tenantId, r.action, r.requestId)) throw new Error(`action already executed: ${r.action}/${r.requestId}`);

  const cfg = await deps.clientConfig(r.tenantId);
  const rule = effectiveRule(r.action, cfg?.config);
  let measured = 0;
  if (rule.measure) {
    const current = Number(r.data[rule.measure] ?? (rule.measure === "quantity" ? 1 : NaN));
    if (!Number.isInteger(current) || current < 0) throw new Error(`${r.action}: ${rule.measure} must be an integer`); // amount not in whole cents = error
    measured = current + (rule.per && rule.per !== "request" ? await deps.periodSum(r.tenantId, r.action, rule.measure, rule.per) : 0);
  }
  const found = rule.bands.findIndex((b: Band) => b.up_to === undefined || measured <= b.up_to);
  const idx = found === -1 ? rule.bands.length - 1 : found;
  const b: Band = rule.bands[idx];

  let decision: Decision;
  let approvedBy: string[] = [];
  switch (b.level) {
    case "do":
    case "do_and_inform":
      decision = "allowed"; break;
    case "approve_then_do":
      approvedBy = await deps.approvals(r.tenantId, r.action, r.requestId, idx);
      decision = approvedBy.length >= b.min_approvals ? "allowed" : "awaiting_approval";
      if (decision === "awaiting_approval")
        await deps.openApproval({ tenantId: r.tenantId, action: r.action, requestId: r.requestId, band: idx, approvers: b.approvers,
                                  missing: b.min_approvals - approvedBy.length, channels: clientChannels(r.action, cfg?.config), data: r.data });
      break;
    case "never_do":
      decision = "denied"; break;
  }

  await deps.record({
    tenant_id: r.tenantId, action: r.action, request_id: r.requestId, requester: r.requester,
    rules_version: rules.version, config_version: cfg?.id ?? null, band: idx, measured_value: measured,
    level: b.level, decision, approver: approvedBy.join(",") || null, data: r.data,
  });
  return { decision, level: b.level, band: idx, inform: decision === "allowed" && b.level !== "do" ? b.inform : [] };
}
```

Usage, always on the line before the action:

```ts
const g = await gate({ tenantId, action: "pay_supplier", requestId: payment.id, requester: user.id,
                       data: { amount_cents: payment.amount_cents } }, deps);
if (g.decision !== "allowed") return { status: g.decision }; // nothing goes out; the approval request was already opened if 'awaiting_approval'
const res = await provider.pay(payment);
await deps.record({ ...base, band: g.band, level: g.level, decision: "executed", data: { ref: res.id } });
for (const role of g.inform) await inform({ tenantId, role, action: "pay_supplier", requestId: payment.id,
                                            notice: clientChannels("pay_supplier", cfg).notice,
                                            data: { ref: res.id, amount_cents: payment.amount_cents } });
```

Mandatory points:
- **Idempotency:** a stable `requestId`; the same action executed twice is refused if there is already an `executed` row for the same `requestId`. `openApproval` doesn't duplicate the request for the same band.
- **Bands:** the bands are the ones defined in onboarding (product and client); the code only places the request in one of them by its measure (summed over the period when `per` is not `request`). The band applied and the measured value go into the log row.
- **Several approvers:** each approval is one `approved` row with one approver. Only distinct people count, with one of the band's roles, from the same tenant, other than the requester. A rejection (`rejected`) closes the request.
- **Client configuration:** read from the tenant's most recent `governance_config` row. Saving a new config runs `effectiveRule` for each action (refuses a band below the floor, out of order or with no approver). A request already open keeps the band and approvers from the moment it was opened.
- **Do and inform / the band's informed roles:** the notice goes out after execution, with the result, to each role in `inform`, through the channel and at the time the client chose for that action. A failed notice doesn't undo the action: it becomes a log row and an alert.
- **Approval:** `awaiting_approval` opens the request in the client's `approval.where` and calls each role in `approvers` through the channels the client set for that role (see 1.4).
  - `product`: the **Approvals** screen = requests with `awaiting_approval` and no final decision after it (a query on `governance_decisions`, no new table), showing band, amount and how many approvals are missing. Approve / Reject buttons.
  - `internal`: a card in the owner's internal panel showing exactly what will be done; the card's answer calls the product's approval endpoint.
  - `external`: the client's system calls the same endpoint, authenticated as the approver.
  - A single endpoint `POST /governance/approve` (and `/reject`): requires a session, checks on the server that the user has one of the band's roles in the same tenant, is not the requester, hasn't approved this request yet and that the request is still awaiting; records `approved` (or `rejected`).
  - Email, WhatsApp, Slack and Teams carry only the summary and the link to the screen; the link doesn't approve.
  - The action only runs on a new call to the gate, which now finds enough approvals.
- **Reminder and expiry:** a scheduled job resends the call at `remind_hours` and, after `expire_hours`, applies the band's `on_expire`: `deny` records `expired` and notifies the requester; `escalate` records `escalated` and opens the request for the next band's approvers (on the last band, escalate = deny). Nothing is deleted and nothing runs by default.
- **Digests:** `daily_digest` / `weekly_digest` are read from the log (`decision='executed'` in the period, per informed role) by whatever builds the digest, with no separate queue.
- **Chained hash:** `hash = sha256(prev_hash + json of the row)` per tenant, computed on the server inside a transaction with a per-tenant lock.
- **AI agents:** the agent never calls the provider directly; the tool it receives is the function already behind the gate. AI can write the text; it doesn't decide amount, band or approval.

### 2.3 Tests the pull request must have

1. An action without a rule in `rules.json` throws.
2. `do` → `allowed`, row recorded, nobody informed.
3. `do_and_inform` → `allowed`, executes and informs each role of the band once, **after** execution.
4. `approve_then_do` without approval → `awaiting_approval`, request opened, provider **not** called (the mock counts zero calls).
5. `approve_then_do` with enough approvals → `allowed`.
6. `never_do` → `denied` even with an approval recorded; an action in `never_global` or disabled by the client → `denied`.
7. Bands: a value at a band's ceiling stays in it; one cent above falls into the next; above the last band with a ceiling falls into the band without a ceiling; a non-integer value throws.
8. Period: with `per: month`, the sum executed in the month + the request changes the band; what was executed in the previous month doesn't count.
9. Several approvers: with `min_approvals: 2`, one approval → still awaiting; the same person twice counts once; the requester doesn't count; two distinct people with a band role → `allowed`.
10. Client config: with no config, the product defaults apply; with a config, its bands and channels apply; a config with a band below `min_level`, out of order, or `approve_then_do` with no approver is refused when saving.
11. Channels per client: client A calls the CEO by WhatsApp and client B by email, for the same action; a role with no channel of its own uses the client default and then the product default.
12. Expiry: `deny` records `expired`; `escalate` records `escalated` and opens it for the next band's approvers.
13. The same `requestId` twice → the second is refused.
14. Tenant B can't read tenant A's decisions or config (row-level security).
15. Approving without a session, with a role outside the band, from another tenant, one's own request, or an expired request → refused.
16. `UPDATE` / `DELETE` on `governance_decisions` and `governance_config` fails.
17. Scan: the `rg` from inventory 1.1 finds no provider call outside a point preceded by the gate.

## Part 3 — Reviewing a spec or pull request

Used by any agent or human reviewer, for each spec, task or pull request, checking against `governance/rules.json`:
- Does every action with an external effect mentioned in the spec exist in `rules.json`? If not, the spec goes back to onboarding (don't invent the rule inside the spec).
- Does the spec use the bands (defined in onboarding; the code only places the request by its measure) instead of a single fixed limit?
- Do bands, approvers, number of approvals, channels and informed roles come from the client's `governance_config` with the product defaults, not from a constant?
- Is the level implemented in each band the one in `rules.json` / config? A spec that executes on its own something in an `approve_then_do` band is a violation.
- Does the spec call the gate before the action, handle `awaiting_approval` and `denied`, and inform the band's roles after executing?
- Amounts in cents, input validated with zod, deterministic calculation?
- Log and config insert only, no updates to history?

Each "no" is a violation, named by the corresponding `GOV-*` rule.

## Don't

- Don't write a rule the owner hasn't approved; the product onboarding ends with the owner's OK and the client onboarding with the client admin's OK.
- Don't put a limit, band, company name, schema, approver or channel in the code.
- Don't let a client configure below the product floor.
- Don't delete or rewrite rows in the log or the config; a correction is a new row.
- Don't turn on any automatic sending as part of the implementation: the gate goes in with the actions at the strictest level that was approved.
