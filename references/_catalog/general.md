# General documentation catalog

Top-level concepts and cross-cutting documentation.

Open only the entries relevant to the current request. Start with at most three documents.

- [Auth credential semantics](../auth-credential-semantics.md) — Credential eligibility and resolution rules for auth profiles. Read when: Working on auth profile resolution or credential routing; Debugging model auth failures or profile order.
- [Date and time](../date-time.md) — Date and time handling across envelopes, prompts, tools, and channel plugins. Read when: You are changing how timestamps are shown to the model or users; You are debugging time formatting in messages or system prompt output.
- [Docs Guide](../AGENTS.md)
- [Docs map source](../docs_map.md) — Source stub for the generated docs map. Read when: Finding which docs page covers a topic before reading the page.
- [Linux server](../vps.md) — Run OpenClaw on a Linux server or cloud VPS — provider picker, architecture, and tuning. Read when: You want to run the Gateway on a Linux server or cloud VPS; You need a quick map of hosting guides; You want generic Linux server tuning for OpenClaw.
- [Network](../network.md) — Network hub: gateway surfaces, pairing, discovery, and security. Read when: You need the network architecture + security overview; You are debugging local vs tailnet access or pairing; You want the main list of networking docs.
- [OpenClaw](../index.md) — OpenClaw is an open-source AI assistant that runs on your own hardware and meets you in every chat app you already use. Read when: Introducing OpenClaw to newcomers.
- [OpenProse removal and migration](../prose.md) — OpenClaw no longer bundles OpenProse or the /prose command. Move to the maintained upstream Agent Skill and clean stale plugin configuration. Read when: You used the bundled OpenProse plugin or /prose command; You need to clean OpenProse configuration after upgrading OpenClaw; You want to install the maintained upstream OpenProse Agent Skill.
