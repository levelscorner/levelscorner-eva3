# Course repos

Course code from EAG V3 (The School of AI), kept in one place. Each folder was its own repo,
a fork of the school's repo, and its history comes with it. Only `glc_v2` has commits of mine;
the rest is course code with no commits of mine.

My own work from the course is in the folders above this one (`s03-first-agent`, `s14-ui-app`,
`s17-ratchet`) and in the two capstone repos, which stay separate:
[agentswitch-web-agent](https://github.com/levelscorner/agentswitch-web-agent) and
[agentswitch-store-agent](https://github.com/levelscorner/agentswitch-store-agent).

| Folder | Session | What it is |
|---|---|---|
| `glc_v1` | 11 | Gateway for LLMs and channels: 22 slots to fill (15 channel adapters, 7 voice providers) on a working text, vision, embedding and cost gateway |
| `glc_v2` | 12 | The gateway containerised and deployed on Modal, deliberately attackable, so students pen-test it and report findings |
| `S13Code` | 13 | Live graph, memory, semantic chunking and an agent-to-agent runtime |
| `S14Code` | 14 | Agent-generated declarative UI: component catalog, event stream, human approval, validated surfaces |
| `S15Code` | 15 | Budget-aware planning over the live graph, capability tiers, traces to OpenTelemetry, a rubric judge |
| `S16Code` | 16 | An event-driven autonomous agent: durable waiting, relevance gate, autonomy governor, liveness and refusal telemetry |
| `glc_v5` | 16 | The gateway: provider keys, model routing, budgets, metering, channels and voice. Paired with `S16Code` |
| `S17Code` | 17 | An agent that writes code: anchored edits, bounded command runner, protected test suite, validator that runs as its own agent |
| `S18Code` | 18 | An honest evaluation harness for coding agents: what a benchmark can and cannot say |
