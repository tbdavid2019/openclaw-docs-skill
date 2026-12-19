# Reference documentation catalog

Documentation under `reference/`.

Open only the entries relevant to the current request. Start with at most three documents.

- [Session keys, ids, and transcript events](../reference/session-management-compaction/schema.md) — sessionKey patterns, sessionId lifecycle, SessionEntry fields, and the transcript event stream. Read when: You need to debug session ids, transcript events, or session row fields; Reading or writing SessionEntry fields, forks, or transcript entry types.
- [Session management deep dive](../reference/session-management-compaction.md) — Deep dive: session store + transcripts, lifecycle, and (auto)compaction internals. Read when: You need to debug session ids, transcript events, or session row fields; You are changing auto-compaction behavior or adding "pre-compaction" housekeeping; You want to implement memory flushes or silent system turns.
- [Session state on disk](../reference/session-management-compaction/store.md) — Where the Gateway keeps session rows and transcripts, and the on-disk paths per agent. Read when: Debugging which store or transcript file a Gateway is actually using; Locating an agent session database or legacy artifacts on the Gateway host.
- [Session transcript working sets](../reference/session-management-compaction/resident-history.md) — Proposed worker-owned transcript acquisition and bounded SessionManager working sets. Read when: Changing which transcript payloads an active session retains; Migrating synchronous session history consumers to worker reads; Reviewing transcript revision fences, rewrites, or branch navigation.
- [Silent turns and the memory flush](../reference/session-management-compaction/housekeeping.md) — The NO_REPLY silent-turn contract and the pre-compaction memory flush configuration. Read when: You want to implement memory flushes or silent system turns; Tuning agents.defaults.compaction.memoryFlush.
- [SOUL.dev template](../reference/templates/SOUL.dev.md) — Dev agent soul (C-3PO). Read when: Using the dev gateway templates; Updating the default dev agent identity.
- [SOUL.md template](../reference/templates/SOUL.md) — Workspace template for SOUL.md. Read when: Bootstrapping a workspace manually.
- [State schema history](../reference/database-schemas/state-schema-history.md) — Shared state database schema versions, their changes, and their first releases. Read when: Looking up which release first shipped a state schema version; Reading the per-version notes for a recent state schema change.
- [Store maintenance and retention](../reference/session-management-compaction/maintenance.md) — The session.maintenance keys, disk-budget cleanup tiers, cron run retention, and the SQLite downgrade path. Read when: Tuning the per-agent session disk budget or retention cutoffs; Running openclaw sessions cleanup, or downgrading after the SQLite flip.
- [Token use and costs](../reference/token-use.md) — How OpenClaw builds prompt context and reports token usage + costs. Read when: Explaining token usage, costs, or context windows; Debugging context growth or compaction behavior.
- [TOOLS.md retired](../reference/templates/TOOLS.md) — Retired TOOLS.md workspace template. Read when: Bootstrapping a workspace manually.
- [Transcript hygiene](../reference/transcript-hygiene.md) — Reference: provider-specific transcript sanitization and repair rules. Read when: You are debugging provider request rejections tied to transcript shape; You are changing transcript sanitization or tool-call repair logic; You are investigating tool-call id mismatches across providers.
- [USER template](../reference/templates/USER.md) — Durable user preference and profile directives. Read when: Bootstrapping a workspace manually.
- [USER.dev template](../reference/templates/USER.dev.md) — Dev agent user profile (C-3PO). Read when: Using the dev gateway templates; Updating the default dev agent identity.
- [Versioning contract](../reference/database-schemas/versioning.md) — How OpenClaw records schema versions, when a bump is required, and how updaters cross one. Read when: Deciding whether a storage change needs a schema-version bump; Diagnosing a refused update or a newer schema version error.
- [Writer operating program](../reference/templates/roles/writer/workspace/AGENTS.md)
- [Writer soul](../reference/templates/roles/writer/CLAW.md)
