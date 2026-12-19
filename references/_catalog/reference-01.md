# Reference documentation catalog

Documentation under `reference/`.

Open only the entries relevant to the current request. Start with at most three documents.

- [@openclaw/ai package](../reference/openclaw-ai.md) — The @openclaw/ai npm package: reusable model transports, isolated runtimes, and host policy ports. Read when: You want to reuse OpenClaw's model transports in another application; You are changing packages/ai or the AI transport host ports; You are reviewing what the openclaw release publishes to npm besides the root package.
- [Agent schema history](../reference/database-schemas/agent-schema-history.md) — Per-agent database schema versions, their changes, and their first releases. Read when: Looking up which release first shipped an agent schema version; Planning the creator namespace or participant identity migration.
- [AGENTS.dev template](../reference/templates/AGENTS.dev.md) — Dev agent AGENTS.md (C-3PO). Read when: Using the dev gateway templates; Updating the default dev agent identity.
- [AGENTS.md template](../reference/templates/AGENTS.md) — Workspace template for AGENTS.md. Read when: Bootstrapping a workspace manually; Editing the bootstrap loader. Follow the root AGENTS.md rule to omit explanatory source comments and preserve the seeded workspace text..
- [API usage and costs](../reference/api-usage-costs.md) — Audit what can spend money, which keys are used, and how to view usage. Read when: You want to understand which features may call paid APIs; You need to audit keys, costs, and usage visibility; You're explaining /status or /usage cost reporting.
- [BOOT.md template](../reference/templates/BOOT.md) — Workspace template for BOOT.md. Read when: Adding a BOOT.md checklist.
- [BOOTSTRAP.md template](../reference/templates/BOOTSTRAP.md) — First-run ritual for new agents. Read when: Bootstrapping a workspace manually.
- [Chief of staff operating program](../reference/templates/roles/coordinator/workspace/AGENTS.md)
- [Chief of staff soul](../reference/templates/roles/coordinator/CLAW.md)
- [Compaction behavior and settings](../reference/session-management-compaction/compaction.md) — What compaction does, when it runs, its settings, and where it surfaces. Read when: You are changing auto-compaction behavior or adding "pre-compaction" housekeeping; Tuning compaction thresholds or reserves.
- [Credits](../reference/credits.md) — Project origin, contributors, and license. Read when: You want the project backstory or contributor credits.
- [Database layout](../reference/database-schemas/layout.md) — Which SQLite database holds what, and the tables behind individual features. Read when: Locating the global state database or a per-agent database on disk; Checking which table backs a feature such as the update ledger or meeting transcripts.
- [Database schemas](../reference/database-schemas.md) — OpenClaw database locations, schema versions, integrity checks, and downgrade recovery. Read when: Diagnosing a newer database schema error; Checking database compatibility before an update or downgrade; Proposing a SQLite or persistent-store change; Preparing storage operations for another database backend; Recovering a database for an older OpenClaw release.
- [Default AGENTS.md](../reference/AGENTS.default.md) — Default OpenClaw agent instructions and skills roster for the personal assistant setup. Read when: Starting a new OpenClaw agent session; Enabling or auditing default skills.
- [Device model database](../reference/device-models.md) — How OpenClaw vendors Apple device model identifiers for friendly names in the macOS app. Read when: Updating device model identifier mappings or NOTICE/license files; Changing how Instances UI displays device names.
- [IDENTITY template](../reference/templates/IDENTITY.md) — Agent identity record. Read when: Bootstrapping a workspace manually.
- [IDENTITY.dev template](../reference/templates/IDENTITY.dev.md) — Dev agent identity (C-3PO). Read when: Using the dev gateway templates; Updating the default dev agent identity.
- [Integrity, troubleshooting, and recovery](../reference/database-schemas/integrity-and-recovery.md) — Integrity checks, common database errors, and the supported downgrade recovery path. Read when: Diagnosing a quarantined database or a Gateway that refuses to start; Recovering a database for an older OpenClaw release.
- [Memory configuration reference](../reference/memory-config.md) — Built-in memory search and indexing configuration. Read when: You want to configure memory search providers or embedding models; You want to understand hybrid search, MMR, or temporal-decay defaults; You want to enable multimodal memory indexing; You see a memory file-watching pressure warning.
- [Per-person and companion storage](../reference/database-schemas/personal-data.md) — Where personal GitHub connections, personal model accounts, Apple companion journals, and native chat drafts live. Read when: Checking where per-person credentials and selections are stored; Understanding Apple companion delivery journals and their migration behaviour; Changing how the iOS or macOS chat composer keeps unsent drafts.
- [Prompt caching](../reference/prompt-caching.md) — Prompt caching knobs, merge order, provider behavior, and tuning patterns. Read when: You want to reduce prompt token costs with cache retention; You need per-agent cache behavior in multi-agent setups; You are tuning automation cadence and cache-ttl pruning together.
- [Researcher operating program](../reference/templates/roles/researcher/workspace/AGENTS.md)
- [Researcher soul](../reference/templates/roles/researcher/CLAW.md)
- [Retired HEARTBEAT.md workspace file](../reference/templates/HEARTBEAT.md) — Migration guide for the retired HEARTBEAT.md workspace file. Read when: Migrating an older workspace that still has HEARTBEAT.md.
- [Reviewer operating program](../reference/templates/roles/reviewer/workspace/AGENTS.md)
- [Reviewer soul](../reference/templates/roles/reviewer/CLAW.md)
- [Rich output protocol](../reference/rich-output-protocol.md) — Rich output protocol for structured media, embeds, audio hints, and replies. Read when: Changing assistant output rendering in the Control UI; Debugging `[embed ...]`, structured media, reply, or audio presentation directives.
- [RPC adapters](../reference/rpc.md) — RPC adapters for external CLIs (signal-cli, imsg) and gateway patterns. Read when: Adding or changing external CLI integrations; Debugging RPC adapters (signal-cli, imsg).
- [Secret Placeholder Conventions](../reference/secret-placeholder-conventions.md) — Secret-scanner-safe placeholder conventions for docs and examples. Read when: Writing docs that include tokens, API keys, or credential snippets; Updating examples that may be scanned by secret-detection tooling.
- [SecretRef credential surface](../reference/secretref-credential-surface.md) — Supported and unsupported SecretRef credentials. Read when: Verifying SecretRef credential coverage; Auditing whether a credential is eligible for `secrets configure` or `secrets apply`; Verifying why a credential is outside the supported surface.
