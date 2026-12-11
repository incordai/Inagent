# Inagent — Autonomous Personal & Company Agent Runtime

**Inagent** is Incord's local-first autonomous agent runtime built in Rust, supervised by Watchman on `127.0.0.1:9186` and paired with Inmem (`127.0.0.1:9180`) for User DNA, AI DNA, and shared project memory. It handles multi-channel triage, human-in-the-loop approvals with 30-second undo, connector dispatch (WhatsApp, Discord, Email, Social), daily briefings, autonomous research, and calendar scheduling.

> This public repository hosts **documentation, public issue tracking, and SDK integration guides** for Inagent. Core engine source remains private (`Inagent-core`); install Watchman Desktop or connect via the official thin SDK below.

---

## Install via Official SDK

### TypeScript / Node.js (`@incordai/sdk`)
```bash
npm install @incordai/sdk
```

```ts
import { IncordClient } from "@incordai/sdk";

// Connects to local Inagent (http://127.0.0.1:9186) or Incord Cloud
const incord = new IncordClient();

// 1. Check health & pending human approvals
const health = await incord.inagent.health();
const approvals = await incord.inagent.approvals();

// 2. Dispatch a draft or message through policy-checked connectors
await incord.inagent.dispatch(
  {
    platform: "whatsapp",
    recipient: "+15551234567",
    body: "Release v0.2.2 is live.",
    draft_only: true,
  },
  { idempotencyKey: "msg-release-022" },
);

// 3. Trigger daily briefing or undo a recent action within 30s
const briefing = await incord.inagent.dailyBriefing();
```

### Python (`incord-sdk`)
```bash
pip install incord-sdk
```

```python
from incord import IncordClient

incord = IncordClient()
health = incord.inagent.health()
approvals = incord.inagent.approvals()
briefing = incord.inagent.daily_briefing()
```

---

## Key Capabilities
- **Approval-gated autonomy + 30-second Undo** — Every risky outbound action requires approval or stays undoable within a 30-second safety window, paired with Watchman's configurable guard escalation limits.
- **Multi-channel connectors** — Native Rust WhatsApp, Discord, Email (IMAP/SMTP), X/Social scheduling with browser cookies, live GitHub OAuth repos/issues, connectors context API, and Google Calendar free/busy + booking.
- **Grounded in Inmem DNA & Inveda live data** — Drafts replies and briefings in the owner's voice with zero paid search API tax.

## Links
- **Official SDK v0.2.2 (TypeScript & Python):** https://github.com/incordai/incord-sdk
- **npm:** https://www.npmjs.com/package/@incordai/sdk
- **PyPI:** https://pypi.org/project/incord-sdk/
- **Documentation:** https://incord.ai/docs
- **Benchmarks:** https://incord.ai/benchmarks · https://github.com/incordai/watchman-benchmarks
- **Watchman v1.0.8 (Desktop + Linux Headless CLI bundling Inagent + Inmem + Insi + Inveda + Incode + Inbrowse):** https://incord.ai/download
- **Security & Vulnerability Reports:** security@incord.ai
