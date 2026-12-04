<div align="center">

# ⚓ Shipshape

### One skill. Three senior reviewers. One honest verdict before you ship.

**Shipshape** is an AI agent skill that puts your project in front of a review board —
a **design engineer**, a **security engineer**, and a **startup co-founder** — and
gives you a prioritized, no-BS report before you launch, demo, or show your work.

[![Skill](https://img.shields.io/badge/type-agent%20skill-111)](#)
[![Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-d97757)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

---

## The problem

Vibe-coded projects ship with the same three problems, every time:

1. 🎨 They **look AI-generated** — the purple gradient, three centered cards, emoji icons, default fonts.
2. 🔒 They have **security holes** nobody checked — exposed keys, no auth checks, injectable inputs.
3. 🚀 Nobody asked the hard question: **is this even worth building?**

You usually find out *after* you've shown it to someone who matters. Shipshape finds out first.

## What it does

When you ask your AI assistant to run Shipshape, it reviews your project through three lenses — and you can run all three or just one.

| Lens | Plays the role of… | Catches |
|:----:|--------------------|---------|
| 🎨 **Design** | A design engineer with real taste | The generic "AI slop" look, weak typography / spacing / color, pointless or janky motion, missing states, low polish |
| 🔒 **Security** | An application security engineer | End-to-end holes: frontend (XSS), auth & sessions, broken access control (IDOR), injection, API abuse, leaked secrets, vulnerable deps, missing headers |
| 🚀 **Founder** | A technical co-founder / angel investor | Whether it's worth building: real problem, reachable user, differentiation, pricing & unit economics, go-to-market, the risks that kill it |

Every finding comes with **where it is**, a **concrete fix**, and a **severity**, all sorted onto one list so you know exactly what to fix first.

## Install

**Option A — [skills.sh](https://skills.sh) (recommended):**

```bash
npx skills add Lkzam/shipshape
```

**Option B — Claude Code plugin:**

```
/plugin marketplace add Lkzam/shipshape
/plugin install shipshape@shipshape
```

**Option C — manual:** copy the skill into your skills folder.

```bash
# global (all projects)
cp -r shipshape/skills/shipshape ~/.claude/skills/

# or project-local
cp -r shipshape/skills/shipshape .claude/skills/
```

## Usage

Point it at a repo, a folder, or a live URL. Natural language works — you don't need to memorize commands:

```
Run a shipshape review on this project.
```
```
Use shipshape, but just the design pass — make this landing page look less like AI.
```
```
/shipshape https://my-app.vercel.app   → is this secure and would you invest?
```

| You say… | Shipshape runs |
|----------|----------------|
| "ship review" · "review my project" · `/shipshape` | 🎨 + 🔒 + 🚀 and a consolidated report |
| "make this look less like AI" · "polish the UI" | 🎨 Design only |
| "is this secure?" · "audit the security" | 🔒 Security only |
| "would you invest?" · "is this worth building?" | 🚀 Founder only |

## What a report looks like

```md
# Shipshape review — Acme Dashboard (2026-12-04)

## Verdict
Promising, but not ready to show. The product idea is sharp; what's letting it
down is a committed API key (fix this first) and a landing page that reads as a
template. The dashboard UX itself is genuinely good.

## 🎨 Design — 6/10
| Sev    | Where         | Before                              | After                                   | Why                        |
|--------|---------------|-------------------------------------|-----------------------------------------|----------------------------|
| HIGH   | Hero          | indigo→purple gradient, centered    | flat brand color + real product shot    | removes the #1 "AI" tell   |
| MEDIUM | Body text     | 16px, line-height 1.2, full width   | 1.5 line-height, ~65ch, real type scale | readability + craft        |

## 🔒 Security — 3/10
| Sev     | Conf      | Finding                          | Where                 | Fix                                 |
|---------|-----------|----------------------------------|-----------------------|-------------------------------------|
| BLOCKER | confirmed | Stripe live key committed        | config/stripe.js:3    | rotate, move to env, purge history  |
| HIGH    | likely    | Order route has no owner check   | GET /api/orders/:id   | verify order.userId === session.userId |

## 🚀 Founder — 7/10 · Vote: FUND IF
Strong wedge, clear user. Kill risk: the "channel" is "we'll go viral." 
Condition to fund: one repeatable acquisition channel with real numbers.

## Fix first (top 5)
1. [BLOCKER] Rotate & remove the committed Stripe key — config/stripe.js:3
2. [HIGH] Add server-side ownership check on /api/orders/:id
3. [HIGH] Replace the gradient hero with a real product screenshot
4. [MEDIUM] Name one concrete acquisition channel
5. [MEDIUM] Fix body typography across the marketing pages
```

## How it works

Shipshape is a single orchestrator skill with three rubric files. The agent scopes
your target, runs each lens against its rubric, and merges everything into one
ranked report — leading with the highest `impact ÷ effort` fixes.

```
shipshape/
├── .claude-plugin/
│   ├── marketplace.json        # lets Claude Code install it as a plugin
│   └── plugin.json
├── skills/
│   └── shipshape/
│       ├── SKILL.md            # the orchestrator: scope → run lenses → consolidate
│       └── references/
│           ├── design-review.md    # 🎨 anti-"AI slop" + craft rubric
│           ├── security-review.md  # 🔒 end-to-end security checklist
│           └── founder-review.md   # 🚀 the investor / co-founder memo
├── README.md
└── LICENSE
```

**Design principles behind it:** be honest, not nice · never fabricate a finding ·
prioritize ruthlessly · only ever audit what you own.

## Credits & inspiration

Shipshape stands on the shoulders of three skills worth studying on their own:

- 🎨 [**emilkowalski/skills**](https://github.com/emilkowalski/skills) — design-engineering taste and motion craft.
- 🚀 [**Jakeschincariol/founder-skill**](https://github.com/Jakeschincariol/founder-skill) — treating an idea like a board of directors would.
- 🔒 [**mukul975/Anthropic-Cybersecurity-Skills**](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) — security skills for AI agents.

Shipshape distills these three perspectives into one pre-ship review pass.

## License

[MIT](LICENSE) — use it, fork it, ship it.

<div align="center">
<sub>Built to answer one question before anyone else asks it: <b>is this shipshape?</b></sub>
</div>
