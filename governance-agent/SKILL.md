---
name: governance-agent
description: Use when defining or implementing the governance rules of a product or AI agent - which actions with an effect outside the system need a gate, at which approval bands, who approves, who is informed, where each client approves and gets notified, and how to prove the rule was checked before the action. Works in English and Portuguese. Trigger phrases (English) "governance", "approval rules", "approval bands", "who approves above", "two approvers", "nothing sent without confirmation", "human in the loop", "payment above the limit", "CEO approval", "approval gate", "audit trail", "decision log". Trigger phrases (Portuguese) "governança", "alçada", "alçadas de aprovação", "quem aprova acima de", "dois aprovadores", "nada enviado sem confirmação", "aprovação do CEO", "porta antes da ação", "trilha de auditoria", "quem aprova isso?".
---

# governance-agent: define the rules, then build the gate

The real work is the **definition**. The gate code is small and always the same. So the order is fixed: first the onboarding produces the rules, then the implementation reads them. A spec or code without a rule doesn't pass.

The skill has three parts: the onboarding (Part 1), the gate in the code (Part 2) and the review of a spec or pull request against the rules (Part 3).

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
- Code, JSON keys, table names and level codes are always in English, in both languages, so there is a single implementation. The code blocks live only in this file.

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
| `up_to` | the band's ceiling in the measure (cents, quantity), inclusive. The last band has no ceiling, and only the last one | `500000` ($5,000.00) |
| `level` | one of the 4 levels | `approve_then_do` |
| `approvers` | roles that can approve (any of them) | `["role:manager", "role:ceo"]` |
| `required_roles` | roles that must be among the people who approved | `["role:ceo"]` |
| `min_approvals` | how many different people must approve | `2` |
| `inform` | roles notified after execution (also in `approve_then_do`) | `["role:finance"]` |
| `on_expire` | what happens if nobody approves in time: `deny` (default) or `escalate` to the next band's approvers | `escalate` |

The **measure** and the **period** belong to the action:
- `measure`: `amount_cents`, `quantity`, `recipients` (the number of recipients, as an integer) or none. An action with no measure has exactly one band.
- `per`: `request` (only the current request) or `day` / `week` / `month` (sum of the requests allowed in the period + the current one, read from the log). With `per: month`, ten payments of $1,000 count as $10,000.

Example bands for `pay_supplier`:

| Band | Level | Approves | Minimum | Informed |
|---|---|---|---|---|
| up to $1,000 | do and inform | — | — | finance (daily digest) |
| up to $10,000 | approve, then do | manager or CEO | 1 | finance |
| up to $100,000 | approve, then do | CEO | 1 | finance, partners |
| above | approve, then do | CEO + one partner (CEO required) | 2 | finance, partners |

**Product floor** (in `rules.json`, per action), what no client can loosen:
- `min_level`: no band of any client below this level. Order from loosest to strictest: `do` < `do_and_inform` < `approve_then_do` < `never_do`.
- `floor`: a floor by value. Each entry `{ "from", "min_level", "min_approvals" }` says that from that measured value up, every band of every client must be at least that level and, if it asks for approval, at least that many approvals. Example: from $100,000.01 on, always two approvers, whatever the client configures.
- `never_global` (for the whole product): actions that are always `never_do`; no client can enable them. Only names of actions go here (e.g. `delete_customer_data`). Principles that aren't actions, like "no secrets in git" or "AI never calculates amounts", go in the project's rules and in Part 2, not here.

### 1.4 Where to approve and where to be informed (per client)

Fixed separation: **approval happens on an authenticated screen; channels only call the person there.**
- Approval is a click on a screen with the approver's own session and role checked on the server, which records an `approved` row. A "YES" replied by WhatsApp or email never counts, and neither does a link that approves by itself: the link only opens the screen.
- A notice never asks for an action; if it does, it's an approval.

Each client picks its own options. The product only defines which options it offers (`client_defaults.options` in `rules.json`) and the default.

**Where to approve** (the client picks one; can change per action):

| Option | Code | Notes |
|---|---|---|
| The product's Approvals screen | `product` | default for a product with clients; queue of requests showing what will be done, amount, who asked, band and deadline |
| The owner's internal panel | `internal` | only when the product is used just by the owner's own team, and decisions already go to a back-office or internal tool they use; the card there calls the product's approval endpoint as the approver. It is not offered to outside clients, so it doesn't appear in `options` or question C4 of a product with clients |
| The client's own system | `external` | when the client approves in its own system (ERP, portal): the product exposes an authenticated `POST /governance/approve` for that system to call with the approver's own token (per-user sign-in or delegated OAuth), never a service credential that approves on someone's behalf; the role check stays on the product's server |

**How to call each role** (the client picks per role; each person can narrow it in their own settings, within what the client allowed):

| Channel | Code | Notes |
|---|---|---|
| Push notification | `push` | the product's web push |
| Badge on screen | `badge` | pending counter in the menu; always on (the code adds it) |
| Email | `email` | summary + link to the screen only |
| WhatsApp | `whatsapp` | summary + link only |
| Slack / Teams | `slack`, `teams` | the client's webhook; summary + link only |

**Reminder and deadline** (per client, can change per action): reminder at `remind_hours` (default: half the deadline), through the same channels; after `expire_hours` (default 48 h), apply the band's `on_expire` and notify the requester. Expiry never approves anything.

**Where and when to be informed** (per client, per action or per role):

| When | Code | Use |
|---|---|---|
| Immediately | `immediately` | a relevant single action (payment, message to a customer) |
| Daily digest | `daily_digest` | high volume, low risk |
| Weekly digest | `weekly_digest` | routine |

Where: the same channels as the call table (`push`, `email`, `whatsapp`, `slack`, `teams`) plus `product` (activity screen).

Precedence, from first to last: the client's rule for the action, the client's rule for the role, the product's rule for the action, the product's rule for the role, the client's default, the product's default. So a client who only changes their default doesn't lose a per-action rule of the product (e.g. payments notified immediately) without noticing.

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
| A3 | What is the floor no client can loosen (`min_level`, and `floor` by value)? | message to an end customer: at least approval; payments above $100k: always 2 approvers |
| A4 | Which actions never happen, for any client (`never_global`)? | `delete_customer_data`, `export_all_tenants` |

**B. Default bands** (for each action with a measure)

| # | Question | Example answer |
|---|---|---|
| B1 | What are the bands and the level of each? | up to $1k do and inform; up to $10k approval; above, approval by two people |
| B2 | In each band, which roles approve, which are required and how many must approve? | up to $100k: CEO, 1; above: CEO + one partner, 2 |
| B3 | In each band, who is informed? | finance always; partners above $10k |
| B4 | If nobody approves in time: deny, or move up to the next band? | move up |
| B5 | What else must be recorded as proof, beyond requester, band, level, decision, approvers and time? | the supplier's id |

### 1.6 Client-layer questions (with each client's admin)

Same rule: one round, with the product defaults already filled in. It can be done by the agent in conversation (the admin confirms) or on the product's **Governance** settings screen, which records the same thing.

| # | Question | Example answer |
|---|---|---|
| C1 | Which actions does this client use? (turning one off = `never_do` for them) | doesn't use WhatsApp messages |
| C2 | Do the band amounts work for you? (only within the floor) | approval from $5k, not $1k |
| C3 | Who holds each role? (people from the client; roles, never names, in the code) | CEO = person A; partners = persons A and B; finance = person C |
| C4 | Where do you approve? (the options the product offers, e.g. `product`, `external`) | on the product's screen |
| C5 | How should each role be called? | CEO by WhatsApp and push; finance by email |
| C6 | Where and when is each role informed, per action? | payments immediately by push; the rest in the daily digest by email |
| C7 | Deadline to approve, and reminder? | 24 h, reminder at 8 h |

When saving, `validateClientConfig` (Part 2) checks the configuration against the product floor and options; anything below the floor or not offered is refused right away, with the reason.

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
    "approval": { "where": "product", "expire_hours": 48 },
    "call": { "default": ["push", "badge", "email"] },
    "notice": {
      "default": { "when": "daily_digest", "where": ["product", "email"] },
      "by_action": { "pay_supplier": { "when": "immediately", "where": ["push"] } }
    },
    "options": {
      "approval": ["product", "external"],
      "channels": ["product", "push", "badge", "email", "whatsapp", "slack", "teams"]
    }
  },
  "actions": {
    "pay_supplier": {
      "measure": "amount_cents", "per": "month", "min_level": "do_and_inform",
      "floor": [ { "from": 10000001, "min_level": "approve_then_do", "min_approvals": 2 } ],
      "bands": [
        { "up_to": 100000,   "level": "do_and_inform", "inform": ["role:finance"] },
        { "up_to": 1000000,  "level": "approve_then_do", "approvers": ["role:manager", "role:ceo"], "min_approvals": 1, "inform": ["role:finance"], "on_expire": "escalate" },
        { "up_to": 10000000, "level": "approve_then_do", "approvers": ["role:ceo"], "min_approvals": 1, "inform": ["role:finance", "role:partner"] },
        {                    "level": "approve_then_do", "approvers": ["role:ceo", "role:partner"], "required_roles": ["role:ceo"], "min_approvals": 2, "inform": ["role:finance", "role:partner"] }
      ]
    },
    "send_whatsapp_to_customers": {
      "measure": "recipients", "per": "request", "min_level": "approve_then_do",
      "bands": [
        { "up_to": 50, "level": "approve_then_do", "approvers": ["role:support_lead"], "min_approvals": 1 },
        {              "level": "never_do" }
      ]
    },
    "draft_report": { "bands": [ { "level": "do" } ] }
  },
  "never_global": ["delete_customer_data", "export_all_tenants"]
}
```

- Each action becomes a rule with a code (`GOV-<ACTION>`) and a person responsible for it, in the project's rules (for example in `CLAUDE.md` or `docs/RULES.md`), so any agent or reviewer can check against it. Example: `GOV-PAY-SUPPLIER: bands by amount summed per month, floor do and inform, two approvers above $100k; approvers and amounts come from the client's governance_config; never executes before the band's approvals`.

**Client layer**: a new row in `governance_config` (see 2.1), with `approved_by` = the admin who confirmed. Same format as `client_defaults` plus `bands` or `disabled` per action; only what changes goes in:

```json
{
  "actions": {
    "pay_supplier": { "bands": [
      { "up_to": 500000,  "level": "do_and_inform", "inform": ["role:finance"] },
      { "up_to": 5000000, "level": "approve_then_do", "approvers": ["role:ceo"], "inform": ["role:finance"] },
      {                   "level": "approve_then_do", "approvers": ["role:ceo", "role:partner"], "required_roles": ["role:ceo"], "min_approvals": 2, "inform": ["role:partner"] }
    ] },
    "send_whatsapp_to_customers": { "disabled": true }
  },
  "approval": { "where": "product", "expire_hours": 24, "remind_hours": 8 },
  "call": { "role:ceo": ["whatsapp", "push"], "role:finance": ["email"] },
  "notice": {
    "by_action": { "pay_supplier": { "when": "immediately", "where": ["push"] } },
    "default": { "when": "daily_digest", "where": ["email"] }
  }
}
```

Who holds each role lives in the product's own users/roles table (per tenant), not in this configuration. After saving, show the admin a readable summary of their configuration (Governance screen or a document).

## Part 2 — Implementation: the gate in the code

One single gate, called **right before** each action in the inventory. No action in `rules.json` can be called any other way (including `do` actions, so they stay in the log).

### 2.1 Database (Postgres), additive migration

```sql
-- Example for Supabase (Postgres 15+, auth.jwt(), roles anon/authenticated).
-- Plain Postgres: in the two policies, replace the auth.jwt() expression with current_setting('app.tenant_id', true)::uuid
-- (set by your server on each connection), and replace anon/authenticated with your application's database roles.
-- <schema> is replaced by your migration tool or template with the product's schema name.
create extension if not exists pgcrypto;  -- Supabase installs it in schema "extensions": keep "extensions" in the functions' search_path

-- decision log: insert only
create table if not exists <schema>.governance_decisions (
  id             bigint generated always as identity primary key,
  tenant_id      uuid not null,
  action         text not null,
  request_id     text not null,            -- stable id of the action (e.g. the payment id)
  requester      text not null,            -- user, scheduled job or agent
  rules_version  text not null,            -- version of rules.json
  config_version bigint,                   -- id of the governance_config row used (null = product defaults)
  band           int,                      -- index of the band applied
  level          text not null check (level in ('do','do_and_inform','approve_then_do','never_do')),
  decision       text not null check (decision in ('allowed','awaiting_approval','denied','approved','rejected','expired','escalated','executed','failed')),
  measured_value bigint,                   -- value used to choose the band (this request + the period sum)
  request_value  bigint,                   -- value of this request alone (what the period sum adds up)
  reason         text,
  data           jsonb not null default '{}',
  approver       text,                     -- only on 'approved' / 'rejected' rows, one row per person
  created_at     timestamptz not null default now(),
  prev_hash      text,                     -- set by the trigger below
  hash           text not null             -- set by the trigger below
);
create index if not exists governance_decisions_request on <schema>.governance_decisions (tenant_id, action, request_id, created_at);
create index if not exists governance_decisions_period on <schema>.governance_decisions (tenant_id, action, created_at) where decision = 'allowed';
create unique index if not exists governance_one_execution on <schema>.governance_decisions (tenant_id, action, request_id) where decision = 'executed';
create unique index if not exists governance_one_vote on <schema>.governance_decisions (tenant_id, action, request_id, band, approver) where decision in ('approved','rejected');

-- per-client configuration: insert only; the tenant's most recent row applies
create table if not exists <schema>.governance_config (
  id          bigint generated always as identity primary key,
  tenant_id   uuid not null,
  config      jsonb not null,
  approved_by text not null,               -- the tenant admin who confirmed
  created_at  timestamptz not null default now()
);
create index if not exists governance_config_tenant on <schema>.governance_config (tenant_id, id desc);

-- read per tenant; there is no insert/update/delete policy, so only the server writes
alter table <schema>.governance_decisions enable row level security;
alter table <schema>.governance_config    enable row level security;
drop policy if exists governance_read_tenant on <schema>.governance_decisions;
create policy governance_read_tenant on <schema>.governance_decisions for select
  using (tenant_id = (select (auth.jwt() -> 'app_metadata' ->> 'tenant_id')::uuid));
drop policy if exists governance_config_read_tenant on <schema>.governance_config;
create policy governance_config_read_tenant on <schema>.governance_config for select
  using (tenant_id = (select (auth.jwt() -> 'app_metadata' ->> 'tenant_id')::uuid));
revoke insert, update, delete, truncate on <schema>.governance_decisions, <schema>.governance_config from anon, authenticated;

-- protection: blocks updates and deletes on both tables, for every role (only the table owner can disable a trigger)
create or replace function <schema>.governance_insert_only() returns trigger language plpgsql as $$
begin raise exception '% is insert only', tg_table_name; end $$;
create or replace trigger governance_no_update before update or delete on <schema>.governance_decisions
  for each row execute function <schema>.governance_insert_only();
create or replace trigger governance_no_truncate before truncate on <schema>.governance_decisions
  for each statement execute function <schema>.governance_insert_only();
create or replace trigger governance_config_no_update before update or delete on <schema>.governance_config
  for each row execute function <schema>.governance_insert_only();
create or replace trigger governance_config_no_truncate before truncate on <schema>.governance_config
  for each statement execute function <schema>.governance_insert_only();

-- chained hash per tenant, computed in the database (the server doesn't send it)
create or replace function <schema>.governance_row_text(r <schema>.governance_decisions) returns text language sql immutable as $$
  select jsonb_build_object('tenant_id', r.tenant_id, 'action', r.action, 'request_id', r.request_id, 'requester', r.requester,
    'rules_version', r.rules_version, 'config_version', r.config_version, 'band', r.band, 'level', r.level, 'decision', r.decision,
    'measured_value', r.measured_value, 'request_value', r.request_value, 'reason', r.reason, 'data', r.data,
    'approver', r.approver, 'created_at', extract(epoch from r.created_at))::text $$;

create or replace function <schema>.governance_chain() returns trigger language plpgsql
  set search_path = <schema>, extensions, public as $$
declare last text;
begin
  perform pg_advisory_xact_lock(hashtext('governance:' || new.tenant_id::text));
  select hash into last from <schema>.governance_decisions where tenant_id = new.tenant_id order by id desc limit 1;
  new.prev_hash := last;
  new.hash := encode(digest(coalesce(last, '') || <schema>.governance_row_text(new), 'sha256'), 'hex');
  return new;
end $$;
create or replace trigger governance_chain before insert on <schema>.governance_decisions
  for each row execute function <schema>.governance_chain();

-- returns the ids where the chain is broken (empty = intact)
create or replace function <schema>.governance_verify(t uuid) returns table(id bigint) language sql stable
  set search_path = <schema>, extensions, public as $$
  select d.id from (
    select x.id, x.prev_hash, x.hash, lag(x.hash) over (order by x.id) as expected_prev, <schema>.governance_row_text(x) as txt
    from <schema>.governance_decisions x where x.tenant_id = t) d
  where d.prev_hash is distinct from d.expected_prev
     or d.hash <> encode(digest(coalesce(d.prev_hash, '') || d.txt, 'sha256'), 'hex') $$;
```

`<schema>` is not read from an environment variable by the migration: your migration tool or template replaces it. The application code reads the same name from its configuration (e.g. `<PRODUCT>_DB_SCHEMA`), never hardcoded. Changing a client's configuration is always a new row; the history shows who changed what and when.

If your linter or reviewer flags `TRUNCATE` or `DELETE`, the triggers above are protection (they block those operations); mark them as an exception.

### 2.2 The gate (TypeScript, server side)

Written for TypeScript with zod (3 or 4); with another stack, keep the same steps and checks.

```ts
// lib/governance/gate.ts
import { z } from "zod";
import rulesJson from "../../governance/rules.json";

export const LEVELS = ["do", "do_and_inform", "approve_then_do", "never_do"] as const;
export type Level = (typeof LEVELS)[number];
export type Decision = "allowed" | "awaiting_approval" | "denied";
const rank = (l: Level) => LEVELS.indexOf(l);

// ---------- schemas: rules.json and client configs are validated, unknown fields are errors ----------
const LevelZ = z.enum(LEVELS);
const Channel = z.enum(["product", "push", "badge", "email", "whatsapp", "slack", "teams"]);
const Where = z.enum(["product", "internal", "external"]);

export const Band = z.object({
  up_to: z.number().int().nonnegative().optional(),      // ceiling, inclusive; the last band has none
  level: LevelZ,
  approvers: z.array(z.string()).default([]),             // roles that may approve
  required_roles: z.array(z.string()).default([]),        // roles that must be among the approvers
  min_approvals: z.number().int().min(1).default(1),      // distinct people
  inform: z.array(z.string()).default([]),
  on_expire: z.enum(["deny", "escalate"]).default("deny"),
}).strict();
export type Band = z.infer<typeof Band>;

const Floor = z.object({
  from: z.number().int().nonnegative(),                   // from this measured value up...
  min_level: LevelZ,                                      // ...no client band may be looser than this
  min_approvals: z.number().int().min(1).default(1),
}).strict();

const Action = z.object({
  measure: z.enum(["amount_cents", "quantity", "recipients"]).optional(),
  per: z.enum(["request", "day", "week", "month"]).default("request"),
  min_level: LevelZ.default("do"),
  floor: z.array(Floor).default([]),
  bands: z.array(Band).min(1),
}).strict();
type Action = z.infer<typeof Action>;

const Notice = z.object({ when: z.enum(["immediately", "daily_digest", "weekly_digest"]), where: z.array(Channel).min(1) }).strict();
const Approval = z.object({
  where: Where.optional(),
  remind_hours: z.number().positive().optional(),
  expire_hours: z.number().positive().optional(),
}).strict();
const Settings = {
  approval: Approval.optional(),
  call: z.record(z.string(), z.array(Channel)).optional(),          // key: a role, or "default"
  notice: z.object({
    default: Notice.optional(),
    by_action: z.record(z.string(), Notice).optional(),
    by_role: z.record(z.string(), Notice).optional(),
  }).strict().optional(),
};

const Rules = z.object({
  version: z.string(),
  approved_by: z.string(),
  client_defaults: z.object({
    ...Settings,
    options: z.object({ approval: z.array(Where), channels: z.array(Channel) }).strict(),
  }).strict(),
  actions: z.record(z.string(), Action),
  never_global: z.array(z.string()).default([]),
}).strict();

export const ClientConfig = z.object({
  ...Settings,
  actions: z.record(z.string(), z.object({
    bands: z.array(Band).min(1).optional(),
    disabled: z.boolean().optional(),
    approval: Approval.optional(),
  }).strict()).optional(),
}).strict();
export type ClientConfig = z.infer<typeof ClientConfig>;

export const rules = Rules.parse(rulesJson); // an invalid rules.json fails at startup, not at the first payment

// ---------- rules ----------
function checkBands(action: string, a: Action, bands: Band[]) {
  if (!a.measure && bands.length !== 1) throw new Error(`${action}: an action with no measure has exactly one band`);
  bands.forEach((b, i) => {
    const last = i === bands.length - 1;
    if (last && b.up_to !== undefined) throw new Error(`${action}: the last band must have no ceiling`);
    if (!last && b.up_to === undefined) throw new Error(`${action}: only the last band can have no ceiling`);
    const prev = i > 0 ? bands[i - 1]?.up_to : undefined;
    if (prev !== undefined && b.up_to !== undefined && b.up_to <= prev) throw new Error(`${action}: bands out of order`);
    if (rank(b.level) < rank(a.min_level)) throw new Error(`${action}: band ${i} below the product floor (${a.min_level})`);
    if (b.level === "approve_then_do") {
      if (b.approvers.length === 0) throw new Error(`${action}: band ${i} asks for approval with no approver`);
      if (b.required_roles.some((r) => !b.approvers.includes(r))) throw new Error(`${action}: band ${i} requires a role that can't approve`);
      if (b.min_approvals < b.required_roles.length) throw new Error(`${action}: band ${i} needs more approvals than min_approvals`);
    }
    for (const f of a.floor) {                                // the band covers (prev, up_to]
      if (b.up_to !== undefined && b.up_to < f.from) continue;
      if (rank(b.level) < rank(f.min_level)) throw new Error(`${action}: band ${i} below the floor from ${f.from} (${f.min_level})`);
      if (b.level === "approve_then_do" && b.min_approvals < f.min_approvals)
        throw new Error(`${action}: band ${i} needs at least ${f.min_approvals} approvals from ${f.from}`);
    }
  });
}

export type EffectiveRule = { blocked: null | "never_global" | "disabled_by_client"; measure?: Action["measure"]; per: Action["per"]; bands: Band[] };

// merges product + client and checks the floor
export function effectiveRule(action: string, client: ClientConfig | null): EffectiveRule {
  const never = [Band.parse({ level: "never_do" })];
  if (rules.never_global.includes(action)) return { blocked: "never_global", per: "request", bands: never };
  const a = rules.actions[action];
  if (!a) throw new Error(`action without a governance rule: ${action}`); // new action without onboarding = error
  const own = client?.actions?.[action];
  if (own?.disabled) return { blocked: "disabled_by_client", per: "request", bands: never };
  const bands = own?.bands ?? a.bands;
  checkBands(action, a, bands);
  return { blocked: null, measure: a.measure, per: a.per, bands };
}

// run before SAVING a client config: refuses unknown fields, unknown actions, bands below the floor, options the product doesn't offer
export function validateClientConfig(raw: unknown): ClientConfig {
  const c = ClientConfig.parse(raw);
  for (const name of Object.keys(c.actions ?? {})) if (!rules.actions[name]) throw new Error(`unknown action: ${name}`);
  for (const name of Object.keys(rules.actions)) effectiveRule(name, c);
  const o = rules.client_defaults.options;
  const wheres = [c.approval?.where, ...Object.values(c.actions ?? {}).map((x) => x.approval?.where)];
  for (const w of wheres) if (w && !o.approval.includes(w)) throw new Error(`approval place not offered: ${w}`);
  const channels = [
    ...Object.values(c.call ?? {}).flat(),
    ...[c.notice?.default, ...Object.values(c.notice?.by_action ?? {}), ...Object.values(c.notice?.by_role ?? {})].flatMap((n) => n?.where ?? []),
  ];
  for (const ch of channels) if (!o.channels.includes(ch)) throw new Error(`channel not offered: ${ch}`);
  return c;
}

// client first, then product; the badge is always on; reminder defaults to half the deadline
export function clientChannels(action: string, client: ClientConfig | null) {
  const p = rules.client_defaults;
  const a = { ...p.approval, ...client?.approval, ...client?.actions?.[action]?.approval };
  const expire_hours = a.expire_hours ?? 48;
  return {
    approval: { where: a.where ?? "product", expire_hours, remind_hours: a.remind_hours ?? expire_hours / 2 },
    call: (role: string) => [...new Set([...(client?.call?.[role] ?? client?.call?.default ?? p.call?.[role] ?? p.call?.default ?? []), "badge" as const])],
    notice: (role: string) =>
      client?.notice?.by_action?.[action] ?? client?.notice?.by_role?.[role] ??
      p.notice?.by_action?.[action] ?? p.notice?.by_role?.[role] ??
      client?.notice?.default ?? p.notice?.default ?? { when: "immediately" as const, where: ["product" as const] },
  };
}

// ---------- the gate ----------
const Request = z.object({
  tenantId: z.string().uuid(),
  action: z.string().min(1),
  requestId: z.string().min(1),            // stable id of the action (e.g. the payment id); also the provider's idempotency key
  requester: z.string().min(1),            // user, scheduled job or agent
  data: z.record(z.string(), z.unknown()).default({}),
});

export type OpenRequest = {                // latest state of a request that was already opened
  status: "awaiting_approval" | "escalated" | "rejected" | "expired";
  band: number; snapshot: Band; measured: number;   // band frozen when it was opened (or escalated)
};

export type Deps = {
  withLock: <T>(tenantId: string, action: string, fn: () => Promise<T>) => Promise<T>; // one DB transaction + pg_advisory_xact_lock
  clientConfig: (tenantId: string) => Promise<{ id: number; config: unknown } | null>;  // most recent governance_config row
  openRequest: (tenantId: string, action: string, requestId: string) => Promise<OpenRequest | null>;
  periodSum: (tenantId: string, action: string, per: "day" | "week" | "month", exceptRequestId: string) => Promise<number>;
  approvals: (tenantId: string, action: string, requestId: string, band: number) => Promise<{ user: string; role: string }[]>;
  alreadyExecuted: (tenantId: string, action: string, requestId: string) => Promise<boolean>;
  openApproval: (p: { tenantId: string; action: string; requestId: string; band: number; snapshot: Band; missing: number;
                      missingRoles: string[]; channels: ReturnType<typeof clientChannels>; data: unknown }) => Promise<void>;
  record: (row: Record<string, unknown>) => Promise<void>; // insert into governance_decisions (the hash is set by the database)
};

export async function gate(input: z.input<typeof Request>, deps: Deps) {
  const r = Request.parse(input);
  return deps.withLock(r.tenantId, r.action, async () => {
    if (await deps.alreadyExecuted(r.tenantId, r.action, r.requestId)) throw new Error(`action already executed: ${r.action}/${r.requestId}`);

    const cfg = await deps.clientConfig(r.tenantId);
    const client = cfg ? ClientConfig.parse(cfg.config) : null;
    const rule = effectiveRule(r.action, client);
    const channels = clientChannels(r.action, client);
    const base = { tenant_id: r.tenantId, action: r.action, request_id: r.requestId, requester: r.requester,
                   rules_version: rules.version, config_version: cfg?.id ?? null };

    let current = 0, measured = 0;
    if (rule.measure) {
      const raw = r.data[rule.measure] ?? (rule.measure === "quantity" ? 1 : undefined);
      current = z.number().int().nonnegative().safe().parse(raw);                  // money in whole cents; "", "12" or 1.5 = error
      measured = current + (rule.per === "request" ? 0 : await deps.periodSum(r.tenantId, r.action, rule.per, r.requestId));
    }

    const open = rule.blocked ? null : await deps.openRequest(r.tenantId, r.action, r.requestId);
    let idx: number, band: Band, decision: Decision, reason: string | null = null;
    let approvedBy: string[] = [];

    if (rule.blocked) {
      idx = 0; band = rule.bands[0]!; decision = "denied"; reason = rule.blocked;
    } else if (open && (open.status === "rejected" || open.status === "expired")) {
      idx = open.band; band = open.snapshot; decision = "denied"; reason = open.status;
    } else {
      // an open request keeps the band it was opened (or escalated) with; a new one is placed by its measure
      idx = open ? open.band : rule.bands.findIndex((b) => b.up_to === undefined || measured <= b.up_to);
      band = open ? open.snapshot : rule.bands[idx]!;
      if (open) measured = open.measured;
      if (band.level === "never_do") { decision = "denied"; reason = `band ${idx}`; }
      else if (band.level !== "approve_then_do") decision = "allowed";
      else {
        const votes = (await deps.approvals(r.tenantId, r.action, r.requestId, idx))
          .filter((v) => v.user !== r.requester && band.approvers.includes(v.role));
        approvedBy = [...new Set(votes.map((v) => v.user))];
        const missingRoles = band.required_roles.filter((role) => !votes.some((v) => v.role === role));
        decision = approvedBy.length >= band.min_approvals && missingRoles.length === 0 ? "allowed" : "awaiting_approval";
        if (decision === "awaiting_approval")
          await deps.openApproval({ tenantId: r.tenantId, action: r.action, requestId: r.requestId, band: idx, snapshot: band,
                                    missing: Math.max(band.min_approvals - approvedBy.length, 0), missingRoles, channels, data: r.data });
      }
    }

    const row = { ...base, band: idx, level: band.level, measured_value: measured, request_value: current };
    if (!(decision === "awaiting_approval" && open)) // the request is recorded once when it opens, not on every call
      await deps.record({ ...row, decision, reason, data: { ...r.data, band_snapshot: band, approved_by: approvedBy } });

    const inform = decision === "allowed" && band.level !== "do" ? band.inform : [];
    return {
      decision, level: band.level, band: idx, reason,
      inform: inform.map((role) => ({ role, notice: channels.notice(role) })),
      markExecuted: (result: Record<string, unknown>) => deps.record({ ...row, decision: "executed", data: result }),
      markFailed: (error: string) => deps.record({ ...row, decision: "failed", reason: error }),
    };
  });
}

// ---------- expiry (scheduled job, for each request past expire_hours) ----------
export async function expire(req: { tenantId: string; action: string; requestId: string; requester: string; band: number; snapshot: Band; measured: number },
                             deps: Pick<Deps, "clientConfig" | "record" | "openApproval"> & { notifyRequester: (p: typeof req & { result: string }) => Promise<void> }) {
  const cfg = await deps.clientConfig(req.tenantId);
  const client = cfg ? ClientConfig.parse(cfg.config) : null;
  const rule = effectiveRule(req.action, client);
  const next = rule.blocked ? undefined : rule.bands[req.band + 1];
  const base = { tenant_id: req.tenantId, action: req.action, request_id: req.requestId, requester: req.requester,
                 rules_version: rules.version, config_version: cfg?.id ?? null, measured_value: req.measured };
  if (req.snapshot.on_expire === "escalate" && next?.level === "approve_then_do") {   // escalating into the last band = deny when there is none
    await deps.record({ ...base, band: req.band + 1, level: next.level, decision: "escalated", data: { band_snapshot: next } });
    await deps.openApproval({ tenantId: req.tenantId, action: req.action, requestId: req.requestId, band: req.band + 1, snapshot: next,
                              missing: next.min_approvals, missingRoles: next.required_roles, channels: clientChannels(req.action, client), data: {} });
    await deps.notifyRequester({ ...req, result: "escalated" });
  } else {
    await deps.record({ ...base, band: req.band, level: req.snapshot.level, decision: "expired" });
    await deps.notifyRequester({ ...req, result: "expired" });
  }
}
```

Usage, always on the line before the action (`provider`, `notify` and `alert` are your own functions):

```ts
const g = await gate({ tenantId, action: "pay_supplier", requestId: payment.id, requester: user.id,
                       data: { amount_cents: payment.amount_cents } }, deps);
if (g.decision !== "allowed") return { status: g.decision, reason: g.reason }; // nothing goes out; if awaiting, the request is already open

let res;
try {
  res = await provider.pay(payment, { idempotencyKey: payment.id }); // the provider also refuses a duplicate
} catch (e) {
  await g.markFailed(String(e));          // recorded; doesn't count in the period sum
  await alert({ tenantId, action: "pay_supplier", requestId: payment.id, error: String(e) }); // error log / alerts
  throw e;
}
await g.markExecuted({ ref: res.id });
for (const { role, notice } of g.inform)   // after execution, with the result, on the channel and timing the client chose
  await notify({ tenantId, role, notice, action: "pay_supplier", requestId: payment.id, data: { ref: res.id, amount_cents: payment.amount_cents } })
    .catch((e) => alert({ tenantId, action: "pay_supplier", requestId: payment.id, error: `notice failed: ${e}` })); // a failed notice doesn't undo the action
```

Reference queries for `deps` (Postgres):

```sql
-- openRequest: latest state of the request, and the band frozen when it was opened or escalated
select decision as status from <schema>.governance_decisions
 where tenant_id = $1 and action = $2 and request_id = $3
   and decision in ('awaiting_approval', 'escalated', 'rejected', 'expired')
 order by id desc limit 1;
select band, data -> 'band_snapshot' as snapshot, measured_value as measured from <schema>.governance_decisions
 where tenant_id = $1 and action = $2 and request_id = $3 and decision in ('awaiting_approval', 'escalated')
 order by id desc limit 1;

-- periodSum: value of each request allowed in the period (once per request), except this one and the ones that failed
-- $3 = 'day' | 'week' | 'month'; use the tenant's time zone instead of UTC if the client thinks in local months
select coalesce(sum(v), 0) as total from (
  select distinct on (d.request_id) d.request_value as v from <schema>.governance_decisions d
   where d.tenant_id = $1 and d.action = $2 and d.decision = 'allowed' and d.request_id <> $4
     and d.created_at >= date_trunc($3, now() at time zone 'UTC') at time zone 'UTC'
     and not exists (select 1 from <schema>.governance_decisions f
                      where f.tenant_id = d.tenant_id and f.action = d.action and f.request_id = d.request_id and f.decision = 'failed'
                        and not exists (select 1 from <schema>.governance_decisions e
                                         where e.tenant_id = d.tenant_id and e.action = d.action and e.request_id = d.request_id and e.decision = 'executed'))
   order by d.request_id, d.id desc) x;

-- approvals: one row per person who approved this request in this band (written by the approval endpoint)
select approver as "user", data ->> 'role' as role from <schema>.governance_decisions
 where tenant_id = $1 and action = $2 and request_id = $3 and band = $4 and decision = 'approved';

-- alreadyExecuted
select 1 from <schema>.governance_decisions
 where tenant_id = $1 and action = $2 and request_id = $3 and decision = 'executed';

-- withLock: run the gate inside one transaction that starts with
select pg_advisory_xact_lock(hashtext($1 || ':' || $2));  -- tenant_id, action

-- Approvals screen: requests still waiting (latest state per request)
select * from (
  select distinct on (action, request_id) request_id, action, decision, band, measured_value, data, created_at
    from <schema>.governance_decisions
   where tenant_id = $1 and decision in ('awaiting_approval', 'escalated', 'allowed', 'rejected', 'expired', 'denied')
   order by action, request_id, id desc) latest
 where decision in ('awaiting_approval', 'escalated');
```

Mandatory points:
- **Idempotency:** a stable `requestId`, also sent to the provider as its idempotency key. The gate refuses a request that already has an `executed` row, and the unique index `governance_one_execution` refuses it in the database even under concurrency.
- **Lock:** the gate runs inside one transaction holding `pg_advisory_xact_lock` per tenant and action (`withLock`), so two requests at the same time can't both read the period sum before either is recorded.
- **Bands:** the bands are the ones defined in onboarding (product and client); the code only places the request in one of them by its measure. The band applied, the measured value and the request's own value go into the log row. The period sum adds up `request_value` of the requests allowed in the period, once per request, without the failed ones.
- **Open request:** once a request is opened (or escalated), it keeps that band and its approvers (`band_snapshot`), even if the client changes the configuration or the period sum moves. A `rejected` or `expired` request is final: calling the gate again returns `denied`; a new attempt needs a new `requestId`.
- **Several approvers:** each approval is one `approved` row with one approver, written by the approval endpoint. Only distinct people count, with one of the band's roles, from the same tenant, other than the requester; every role in `required_roles` must be among them. A rejection (`rejected`) closes the request.
- **Client configuration:** read from the tenant's most recent `governance_config` row. Saving a new config goes through `validateClientConfig` (unknown fields, unknown actions, bands below the floor or out of order, approval with no approver, a place or channel the product doesn't offer: all refused).
- **Do and inform / the band's informed roles:** the notice goes out after execution, with the result, to each role in `inform`, through the channel and at the time the client chose. A failed notice doesn't undo the action: it becomes an alert.
- **Approval:** `awaiting_approval` opens the request in the client's `approval.where` and calls each role in `approvers` through the channels the client set for that role (see 1.4).
  - `product`: the **Approvals** screen = the requests whose latest state is `awaiting_approval` or `escalated` (last query above), showing band, amount and how many approvals and which required roles are missing. Approve / Reject buttons.
  - `internal`: a card in the owner's internal tool showing exactly what will be done; the card calls the approval endpoint as the approver.
  - `external`: the client's system calls the same endpoint with the approver's own token.
  - A single endpoint `POST /governance/approve` (and `/reject`): requires the approver's session, checks on the server that the user has one of the band's roles in the same tenant, is not the requester, hasn't voted on this request yet and that the request is still waiting (not expired); records `approved` (or `rejected`) with the band, the approver and `data.role`.
  - Email, WhatsApp, Slack and Teams carry only the summary and the link to the screen; the link doesn't approve.
  - The action only runs on a new call to the gate, which now finds enough approvals.
- **Reminder and expiry:** a scheduled job resends the call at `remind_hours` and, after `expire_hours`, calls `expire` for the request: `deny` records `expired` and notifies the requester; `escalate` records `escalated` with the next band frozen and opens it for that band's approvers. With no next band, or a next band that isn't an approval, escalating = denying. Nothing is deleted and expiry never approves.
- **Digests:** `daily_digest` / `weekly_digest` are read from the log (`decision='executed'` in the period, per informed role) by whatever builds the digest, with no separate queue.
- **Chained hash:** computed by the database trigger (`governance_chain`), per tenant, under a lock; `governance_verify(tenant)` returns the rows where the chain is broken.
- **AI agents:** the agent never calls the provider directly; the tool it receives is the function already behind the gate. AI can write the text; it doesn't decide amount, band or approval.
- **One way out:** all provider SDKs are imported in a single module, and a lint rule (e.g. `no-restricted-imports`) forbids importing them anywhere else.

### 2.3 Tests the pull request must have

Run them against a real Postgres (a test database or an embedded one), not only mocks, so the indexes, triggers and row-level security are tested too.

1. An action without a rule in `rules.json` throws; an invalid `rules.json` fails at startup.
2. `do` → `allowed`, row recorded, nobody informed.
3. `do_and_inform` → `allowed`, executes and informs each role of the band once, **after** execution.
4. `approve_then_do` without approval → `awaiting_approval`, request opened, provider **not** called.
5. `approve_then_do` with enough approvals → `allowed`.
6. `never_do` → `denied` even with an approval recorded; an action in `never_global` or disabled by the client → `denied`, recorded with the reason (not an exception).
7. Bands: a value at a band's ceiling stays in it; one cent above falls into the next; a non-integer, empty or text value throws; a config whose last band has a ceiling is refused.
8. Period: with `per: month`, the sum of the month's allowed requests + the request changes the band; the previous month doesn't count; the same request isn't counted twice; a failed request doesn't count.
9. Several approvers: with `min_approvals: 2`, one approval → still awaiting; the same person twice counts once; the requester doesn't count; two people without a required role → still awaiting; with it → `allowed`.
10. Client config: with no config, the product defaults apply; with a config, its bands and channels apply; a config below `min_level` or the value `floor`, out of order, with approval and no approver, with an unknown field, or with a place or channel the product doesn't offer is refused when saving.
11. Channels per client: client A calls the CEO by WhatsApp and client B by email, for the same action; a role with no channel of its own uses the client default and then the product default; the badge is always there; the reminder defaults to half the deadline; a client's default doesn't override the product's per-action notice.
12. Open request: after the client changes the configuration, an open request keeps its band; a new request uses the new one; a `rejected` request returns `denied` even if approvals arrive later.
13. Expiry: `deny` records `expired` and the gate then returns `denied`; `escalate` records `escalated`, and approvals in the next band make it `allowed`.
14. The same `requestId` executed twice → the second is refused, by the gate and by the unique index.
15. Tenant B can't read tenant A's decisions or config, and can't insert (row-level security).
16. Approving without a session, with a role outside the band, from another tenant, one's own request, twice, or an expired request → refused by the endpoint.
17. `UPDATE`, `DELETE` and `TRUNCATE` on `governance_decisions` and `governance_config` fail.
18. `governance_verify` returns nothing on an intact log and returns the row when one was changed.
19. A failure in the provider records `failed` and alerts; a failure in the notice doesn't undo the action.
20. Lint: importing a provider SDK outside the providers module fails the build.

## Part 3 — Reviewing a spec or pull request

Used by any agent or human reviewer, for each spec, task or pull request, checking against `governance/rules.json`:
- Does every action with an external effect mentioned in the spec exist in `rules.json`? If not, the spec goes back to onboarding (don't invent the rule inside the spec).
- Are the `never_global` actions and the actions a client disabled refused, and recorded?
- Does the spec use the bands (defined in onboarding; the code only places the request by its measure) instead of a single fixed limit?
- Do bands, approvers, required roles, number of approvals, channels and informed roles come from the client's `governance_config` with the product defaults, not from a constant? Is the floor checked when the config is saved?
- Is the level implemented in each band the one in `rules.json` / config? A spec that executes on its own something in an `approve_then_do` band is a violation.
- Does the spec call the gate before the action, handle `awaiting_approval` and `denied`, record `executed` or `failed`, and inform the band's roles after executing?
- Is approval only on an authenticated screen or the approval endpoint, never a reply in a channel or a link that approves? Do notices never ask for an action?
- Stable `requestId` and idempotency key sent to the provider? Tenant isolation in every query?
- Amounts in cents, input validated by a schema (zod or the equivalent in your stack), deterministic calculation?
- Log and config insert only, no updates to history? Failures go to alerts, not to the approval queue?
- Does an AI agent reach the provider only through the gate?

Each "no" is a violation, named by the corresponding `GOV-*` rule.

## Don't

- Don't write a rule the owner hasn't approved; the product onboarding ends with the owner's OK and the client onboarding with the client admin's OK.
- Don't put a limit, band, company name, schema, approver or channel in the code.
- Don't let a client configure below the product floor.
- Don't delete or rewrite rows in the log or the config; a correction is a new row.
- Don't put secrets in the code or in git, and don't let AI calculate amounts or choose the band.
- Don't turn on any automatic sending as part of the implementation: the gate goes in with the actions at the strictest level that was approved.
