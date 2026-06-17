<!--
        ╔══════════════════════════════════════════════════╗
        ║                                                  ║
        ║            T   H   E      H   E   I   S   T      ║
        ║                                                  ║
        ║                A Thinking Crew                   ║
        ║                                                  ║
        ╚══════════════════════════════════════════════════╝
-->

# THE HEIST — A Thinking Crew for Your IDE

> *"Every great heist starts with a plan."* — The Professor

A drop-in toolkit of **6 Money-Heist-themed AI skills** for GitHub Copilot, Claude, or any LLM. Six master thinkers in your IDE — one Professor who calls the right crew for the job.

**Bella ciao to bad decisions.**

---

## The Crew

| Codename | Sub-tool | Role | Catchphrase |
|---|---|---|---|
| 🎩 [`@professor`](professor.agent.md) | **THE PLAN** | Mastermind — picks the right crew for the job | *"Every great heist starts with a plan."* |
| 🥃 [`/berlin`](prompts/berlin.prompt.md) | **THE ROAST** | Aristocratic critic — destroys your idea before it ships | *"Your idea has the elegance of a chainsaw."* |
| 🎰 [`/tokyo`](prompts/tokyo.prompt.md) | **THE VISION** | Reckless visionary — sees the future where it failed | *"It's three months from now. We failed. Let's talk."* |
| ⛏️ [`/helsinki`](prompts/helsinki.prompt.md) | **THE DIG** | The digger — five feet deeper. always. | *"Five feet deeper. Always."* |
| 💎 [`/nairobi`](prompts/nairobi.prompt.md) | **THE VAULT** | The forger — signs the decision, locks it, forever | *"In the vault. Signed. Locked. Permanent."* |
| 🎓 [`/rio`](prompts/rio.prompt.md) | **THE TEST** | The apprentice — teach it. if you stumble, you don't know it. | *"Teach me. If you stumble, you don't know it."* |

---

## Why the Crew Works

Every great heist has specialists. So does every hard decision. Each crew member owns a stage of the **decision/learning loop**:

```
   Have an idea           →  /berlin       THE ROAST     (destroy it before it ships)
   Have a plan            →  /tokyo        THE VISION    (imagine it failed)
   Hit a problem          →  /helsinki     THE DIG       (find the real root)
   Made a decision        →  /nairobi      THE VAULT     (lock it in forever)
   Learned something      →  /rio          THE TEST      (prove you actually know it)

   Not sure which?        →  @professor    THE PLAN      (he picks the right crew)
```

One Professor + five specialists = a complete thinking partner.

---

## The Install Job

### 🎯 VS Code (GitHub Copilot agent mode)

1. Copy this folder into your repo:
   - `the-heist/professor.agent.md` → `.github/agents/professor.agent.md`
   - `the-heist/prompts/*.prompt.md` → `.github/prompts/`
2. Reload VS Code.
3. In Copilot chat:
   - Type `@professor` for the mastermind to dispatch the right crew
   - Or call a specialist directly: `/berlin`, `/tokyo`, `/helsinki`, `/nairobi`, `/rio`

### 🎯 Claude / generic LLM

Each `.prompt.md` is **self-contained Markdown**. Paste the body into Claude as a system prompt. No tooling. No install. Job done.

---

## The Crew at Work — Quick Hits

```text
@professor   I'm thinking of rewriting our auth in Rust to be faster.
             → Professor: "This sounds like an idea. Calling Berlin."
             → Berlin lights it up.

/berlin      We're going to deploy a new caching layer next sprint.
             → "Your caching layer? Let me count the ways it dies."

/tokyo       Our team is launching the new pricing model on Sept 1.
             → "It's Dec 1. The launch failed. Here's why."

/helsinki    The API returns 500s every Monday morning.
             → "You think it's the API. It's not the API. Dig."

/nairobi     We picked Postgres over DynamoDB for the new service.
             → "Sign here. And here. Locked in ADR-007."

/rio         I just learned how Raft handles leader election.
             → "Teach me in one sentence. Go."
```

---

## The Score

Every great heist has a score. Yours:

- ✅ **Six specialized skills** in one folder
- ✅ **Zero install** — pure Markdown, drop-in for Copilot or Claude
- ✅ **Universal** — works in every repo, every language, every domain
- ✅ **Memorable** — your team will *actually use it* because they remember the names
- ✅ **Composable** — chain crew members: `/tokyo` before launch → `/nairobi` to log the decision → `/helsinki` when it breaks

---

## The Crew Code

MIT licensed. Copy. Fork. Modify. The Professor expects nothing less.

> *"The plan is everything. But what good is a plan without a crew to run it?"*
> — The Professor

🎵 *Bella ciao, bella ciao, bella ciao, ciao, ciao…*
