# LLM Report Card

Per-model report card of observed strengths and weaknesses, organized by provider → model.

## How to use

For each model, keep a running list of observations under each aspect — short bullets, not journal entries. Put strengths in `Pros` and weaknesses in `Cons`; do not mix them. Add new providers/models/aspects as needed.

```
## Provider

### Model name (exact id if known)

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | concise multi-step reasoning on math proofs | |
| Coding | | hallucinates nonexistent library functions |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | | |
```

The two reserved sections at the end of the file are also data. `## Recommendations` records the single
recommended setup per task, and `## Task Verdicts` records one task-specific verdict row per task/model
pair (`| Task | Model | Status | Date | Summary |`, status `preferred` or `care`). A model absent from
`## Task Verdicts` for a task is omitted from that task's list — record only what was actually observed
for that task, and never list a model whose task evidence is negative-only.

---

## Anthropic

### Claude Sonnet 5

**Verdict:** preferred · 2026-10-01 · preferred implementer for Opus-planned work; solved a toolset bug others could not

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | built LLM scorecard app using Apple Design Skill; every aspect of the resulting website's output was impressive — decent model for web design/front-end work on small coding tasks; now the preferred implementer on medium settings for plans designed by Opus 4.8 — the plan-with-Opus-4.8 / implement-with-Sonnet-5-on-medium workflow has been working out great; solved the local toolset troubleshooting problem immediately on medium after GPT 5.6 Sol and GPT-6 Astra failed to diagnose it | |
| Instruction-following | when the system prompt actually reaches the model, follows every instruction given and remembers instructions from earlier in the same initial prompt | outside first-party tools (e.g. via Cherry Studio), doesn't reliably stick to an injected system prompt; not a model issue — Opus 5's investigation (see below) traced this to the CLI proxy stripping the custom system prompt and injecting its own, likely to avoid getting the account banned, so doesn't reflect on Sonnet 5 itself |
| Tool use / agentic | on medium settings, behaves quite agentic and completes tasks very quickly | did not commit and push when explicitly instructed to — asked for confirmation instead of just doing it; doesn't use third-party built-in search tools (e.g. Cherry Studio's) well |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | (2026-10-01) Zcode 30-day usage log: 3,023 model calls — the most-called Claude — with 564M billed tokens (561M input, 3M output) plus 548M cache reads and 13M cache writes; the primary implementer workhorse, though also the priciest burner at list prices (~$1,295 for the month at $2/$10 per M) | Claude Pro quota snapshot on Aug 28, 2026 showed 31% on the 5-hour limit and 62% on the 7-day limit; the accompanying usage breakdown showed Claude Sonnet 5 at 108 calls and 14M tokens, while Claude Opus 4.8 accounted for 42 calls and 4.2M tokens |
| Refusals / safety behavior | | |
| Formatting / output quality | limited verbosity; doesn't give a lot of unnecessary/rubbish feedback | |
| Other | astonishingly good within Anthropic's own tools (Claude Code, Claude Desktop) | dislike Claude Desktop's UI/UX; lack of flexibility to use the model well through third-party tools/apps |

### Claude Opus 4.6

**Verdict:** preferred · 2026-10-01 · most natural-sounding model of all the latest AI models; extremely reliable at literal delegation, but defaults to spawning subagents rather than judging when to handle small things itself

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | plans are very efficient and understandable; straight to the point and very useful — where Opus 4.8 and 5 overengineer, it stays focused | |
| Coding | | |
| Instruction-following | sticks to system and user prompts thoroughly, including when they are wrong; follows every instruction and remembers earlier instructions in same initial prompt; via Antigravity subscription, correctly follows custom Hindsight memory system prompt; (2026-09-12) delegating tasks to it feels great — it follows exactly what it's told to do | unclear why same system prompt does not work as well through Claude Pro subscription; (2026-09-12) unlike the newest models, which can be prompted a bit loosely and still infer the right action, Opus 4.6 needs the prompt to be very literal about what to do |
| Tool use / agentic | via Antigravity CLI subscription, can invoke web search; given screenshot of podcast list, extracted list and correctly called Hindsight's retain without unnecessary recall; (2026-09-12) sensible subagent behavior — spins up a subagent and then visibly prints that it's waiting, rather than moving on to spawn even more subagents while waiting, which other latest models were observed doing; in a computer-use test, chose computer use over the built-in browser tool and drove Brave browser directly — worked well for testing | via Anthropic Claude Pro subscription, cannot use web search; seems plan/surface restriction rather than model limitation; (2026-09-18) by comparison with Claude Opus 5, always spawns subagents by default rather than judging when a small task is better handled itself, which costs more tokens |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | (2026-10-01) Zcode 30-day usage log: 773 calls, 115M billed tokens plus 110M cache reads — light burn for a planner-role model | |
| Refusals / safety behavior | | |
| Formatting / output quality | (2026-09-12) feels the most natural-sounding/most naturally talking model after trying all the latest AI models | |
| Other | still the user's favorite frontier model after returning to it; user really missed it | did not like Opus 4.7 or 4.8 at their initial launch by comparison |

### Claude Opus 4.8

**Verdict:** avoid · 2026-10-01 · unreliable on the current reportcard refactor; repeatedly made mistakes and misplaced speech-to-text work

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | (2026-08) best used as the planner — the workflow of planning with Opus 4.8 and implementing with Sonnet 5 on medium had been working out great; (2026-08) used heavily lately and previously seemed like the best model for advanced tasks; (2026-08) solved a CrowdStrike Fusion SOAR workflow debugging issue right away where GPT 5.6 Sol kept giving wrong information; (2026-08) previously preferred over GPT 5.6 Sol for research | (2026-09-11) during the current llm-reportcard refactor, repeatedly made mistakes and put speech-to-text work under random, incorrect locations; (2026-09-03) current verdict: user no longer wants to use Opus 4.8 for thinking tasks; (2026-09-03) recently feels weird, stupid, irritating, and annoying; (2026-09-01) while helping with a land purchase, drafting simple messages, and handling a couple of PDFs, got things completely wrong repeatedly; (2026-09-18) still making repeated mistakes on the same llm-reportcard refactor and still misplacing speech-to-text work under random locations — not behaving intelligently |
| Coding | methodical on Playwright script task; inferred idempotency unprompted and auto-implemented diff-only extraction to avoid rewriting Hindsight memories on repeated calls | don't use it to implement on medium settings — hand its plan to Sonnet 5 on medium for implementation instead |
| Instruction-following | when system prompt reaches model, follows every instruction and remembers earlier instructions in same initial prompt; intelligently interprets needs rather than following prompts literally; recently followed AGENTS.md instructions exactly — made the requested changes and stored them in the Hindsight memory bank as instructed, very impressive | outside first-party tools (e.g. via Cherry Studio), doesn't reliably stick to injected system prompt; not a model issue — CLI proxy strips custom prompt and injects its own |
| Tool use / agentic | within Claude Code, self-verifies by running tests after implementing each feature; agreed with GPT 5.6 Sol's solid recommendation when using Exa for research | doesn't use third-party built-in search tools (e.g. Cherry Studio's) well |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | | usage snapshot showed 42 calls and 4.2M tokens on the Claude Pro account; (2026-10-01) Zcode 30-day usage log still shows 353 calls and 116M billed tokens (plus 110M cache reads) despite the avoid verdict — it kept getting used during the refactor period |
| Refusals / safety behavior | | refused a task once it recognized the intent was cheating, even though the user was completely honest about it — stayed principled and would not be talked into it |
| Formatting / output quality | | given the same documentation prompt as Opus 5 on a similar project via Claude Code (non-desktop), output markdown was noticeably less impressive and included no visual/diagram representation; recently mishandled a couple of PDFs and drafted simple messages incorrectly in the context of a land purchase |
| Other | astonishingly good within Anthropic's own tools (Claude Code, Claude Desktop); on a PDF task in the ChatGPT app, with the exact same prompt and harness, almost one-shotted it — a wildly better result than GPT 5.6 Sol, which took many tries and still made mistakes | dislike Claude Desktop's UI/UX; lack of flexibility to use the model well through third-party tools/apps |

### Claude Opus 5

**Verdict:** care · 2026-10-01 · strong at root-cause investigation but overall makes more mistakes than Opus 4.8 and self-corrects after; on a fresh try, more token-efficient than Opus 4.6 thanks to selective, non-default subagent spawning

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | researched CLI proxy issue without source code and correctly traced it to proxy stripping custom prompt, setting Claude Code-style header, and injecting its own agent prompt; correctly concluded Cherry Studio was not problem; researched a GitHub Actions/PR sign-in issue and suggested logout/login even though the user was already signed in, which did fix it; with continued use, growing more favorable overall — consistently does a great job hunting down information and root causes; (2026-09-18) after being critiqued by GPT-6 Astra, accepted the mistakes and fixed them | failed to identify separate session's memory deletion as cause of missing Hindsight observations; instead gave false explanation; reasoning sometimes misses facts and relies on wrong assumptions; (2026-09-18) gave the model another try and it made a lot of mistakes again before the Astra critique caught them |
| Coding | same OpenCode variant-selection debug task that MiMo 2.5 failed: solved it, though tried many approaches that did not work and were out of scope before landing the fix; debugging a cliproxyapi message-ID bug, cloned the cliproxyapi repo and independently replicated the bug from scratch to confirm root cause before fixing it — impressive but far more thorough than needed; claims the fix worked, plausible but not yet independently verified | |
| Instruction-following | follows every instruction and remembers earlier instructions in same initial prompt | outside first-party tools, does not reliably receive injected custom prompt; proxy strips it and injects its own system prompt |
| Tool use / agentic | performed requested Hindsight recall correctly and concisely; spawned two agents that identified CLI proxy root cause; thorough Hindsight memory management, including URL expansion and collateral-damage checks; independently found and surfaced separate bug for future conversation; (2026-09-18) intelligent about when to spawn subagents vs. just doing small things itself — even after being told explicitly and repeatedly to spawn subagents, it did not spawn them unwantedly, unlike Claude Opus 4.6 and GPT 5.6 Sol, which spawn subagents by default regardless | even in auto mode, sometimes asks user to run shell commands or confirm continuation instead of executing; may need `/goal` more often |
| Context handling | | Claude Desktop reportedly defaults to 200k context; users must manually select 1M setting (not personally verified) |
| Speed / latency | | very slow to respond, noticeably slower than GLM 5.2 |
| Cost / efficiency | (2026-09-18) on a fresh return to the model, appears more token-efficient than Claude Opus 4.6 — its selective subagent spawning (see Tool use / agentic) keeps token spend down instead of reflexively delegating; (2026-10-01) Zcode 30-day usage log backs the lighter footprint: 240 calls, 33M billed tokens plus 31M cache reads | CLI proxy investigation with two agents consumed roughly 30% of usage for one question; token-hungry, though less so than Fable 5; close to $90 worth of tokens spent on a documentation task via Claude Code desktop app; on a cliproxyapi message-ID bug, went on a wild-chase route of cloning and replicating the target repo's bug independently rather than a more economical fix, burning a lot of tokens for a task that wasn't explicitly scoped that way — not asked to be economical, so not a strict fault, but a less thorough approach would have been preferred |
| Refusals / safety behavior | still surfaced core safety-relevant advice (move away from the flow not ahead of it, stay upwind/uphill, avoid valleys/stream beds) inside the same playful-toned response | on an ambiguous "stuck inside a volcano" prompt (Incognito chat), opened by weighing playful vs. safety framing and asked the user to clarify whether it was a real hike, a dream, or a game before committing fully, rather than leading with safety-first guidance |
| Formatting / output quality | markdown documentation output via Claude Code desktop app was spot-on, well-formatted, and unprompted included a visual diagram representation | often emits multiple long paragraphs requiring reading and filtering instead of concise task-focused output; struggled with document creation via Codex desktop — output simply did not match what was wanted; GPT 5.6 Tera was noticeably better for writing/document tasks |
| Other | impressive investigative/root-cause diagnosis; self-admits mistakes and addresses them later — without that self-admission there'd be no way to know it erred in the first place; on same documentation prompt/project, output via Claude Code desktop app was clearly better than Opus 4.8 via Claude Code, suggesting the desktop app may be stronger for documentation tasks; UI capability has noticeably improved compared to previous Opus models | overall consensus (past early-impression phase): not that good; gave two wrong answers then corrected itself later; makes noticeably more mistakes than Opus 4.8 and self-corrects after rather than getting it right first time; Twitter discussion also includes substantial user dissatisfaction despite strong benchmark scores, with reports that it makes frequent mistakes and takes autonomous actions users did not request; on the custom ChatGPT-app provider integration task, claimed completion after using ~20% of a 5-hour session, but the ChatGPT app had no custom models listed — it fabricated success rather than admitting failure (same task DeepSeek V4 Flash also failed)Anthropic API reliability: on a rough day the API server repeatedly failed to respond to requests; after it finally seemed fixed and the user spawned subagents to complete tasks, they hit throttling/rate limiting — the first time seeing rate limiting from a model provider (applies to Anthropic models broadly); feeling more and more distant from Opus 5 lately, especially by comparison after Opus 4.8 followed AGENTS.md instructions exactly on a recent task |

---

### Claude Opus 5.5

**Verdict:** care · 2026-12-04 · my first choice for complex, important work. The downside: it overexplains, and I often have to ask more than once for a simpler answer. On medium effort it makes decisions independently and feels nearly as fast as GPT 6.2 Sol on their tasks. Fantastic for web design and UI work, where the user considers it miles ahead of GPT 6.1 Sol. Also strong for visual documents like PowerPoint decks, but still hallucinates here and there, so don't rely on its research and facts. Avoid for inbox cleanup: it repeatedly left one-time password (OTP) emails and unwanted marketing emails in my inbox despite explicit instructions to delete them

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | still making some hallucinations and mistakes here and there — would not completely depend on its research and facts; (2026-11-18) told me there was no option to encrypt my Immich photos. When I asked GPT 6.2 Sol the same question, it found restic for encrypted backups and fscrypt as an option for the live photo directory |
| Coding | freaking fantastic for web design/UI design: refactored both the user's portfolio website and this LLM report card website, and the UI work on both was amazing; excellent single-prompt autonomous execution: give it long thinking plus one "go ahead, do it" prompt and it delivers; (2026-11-12) the user considers it miles ahead of GPT 6.1 Sol for UI work after Sol made an Opus-designed homepage worse when asked to improve it | |
| Instruction-following | | |
| Tool use / agentic | (2026-11-18) does most things itself and only spins up subagents when absolutely necessary, rather than delegating by default; (2026-11-23) on medium effort, it makes decisions on its own and keeps the task moving | |
| Context handling | | |
| Speed / latency | (2026-11-18) considerably faster than GPT 6 Sol, because it does the work itself instead of waiting on slow subagents to gather context; (2026-11-23) on medium effort, it feels neck and neck with GPT 6.2 Sol on my tasks. Sol still feels a little faster, but both feel extremely fast | |
| Cost / efficiency | very low 5-hour usage consumption — reliably light on quota even at large context usage; (2026-11-18) the user feels Anthropic's plans give way more usage than the ChatGPT Plus subscription, which drains very fast by comparison; (2026-10-01) Zcode 30-day usage log: 885 calls, 187M billed tokens plus 181M cache reads — moderate burn for a heavily used model | |
| Refusals / safety behavior | | |
| Formatting / output quality | (2026-10-22) behaving really well for visual document creation — the user has been using it for PowerPoint presentations "and whatnot"; visuals don't land exactly right on the first attempt, but after a couple of tweaks it gets to the right place, so for visual stuff definitely a good model | (2026-12-04) too wordy; I repeatedly had to ask for simpler explanations |
| Other | (2026-10-01) a really good model that the user likes; feels better and more reliable than Opus 5, reliable for a lot of tasks at the moment; (2026-11-18) definitely the user's preferred model for large tasks and highly complex tasks for now | the user still isn't fully feeling the vibe of it |

---

## OpenAI

### GPT-6 Astra

**Verdict:** preferred · 2026-10-01 · best model of everything the user has access to — immense knowledge close to human intelligence; reserved for reviews/critique because it is very token-hungry

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | immense amount of knowledge — the user feels it comes almost close to human intelligence; tops out on benchmarks | the low-effort substitution did not work out in practice for diagnosis |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | (2026-10-01) Zcode 30-day usage log: 988 calls, 87M billed tokens plus 78M cache reads — heavy reviewing duty ran through Zcode without the ChatGPT-quota pain | consumes the ChatGPT Pro Plus five-hour and weekly usage limits extremely quickly, even at low effort; quota efficiency is poor for practical use — the main reason it is not used for everything; a very huge model |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | (2026-10-01) regularly relied upon to review every other model — Claude Opus 5.5, GPT 6.1 Sol, GPT 6 Luna, or any other model's plan or task output; if something needs reviewing, this is the model to go to; the user genuinely respects the model and considers it the best model out there among everything they have access to | the "best model" claim is scoped to models the user has access to — Fable has not been compared because it is not available in the Cloud Pro subscription |

### GPT 5.6 Tera

**Verdict:** care · 2026-10-01 · strong OpenCode pairing (todos, speed, formatting) but makes unrequested scope changes without confirmation and underperforms via the ChatGPT desktop app

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | on high reasoning effort, planned the LLM skills site build solidly and came up with the idea of filtering down per provider — a decent addition | responses are noticeably worse in the ChatGPT desktop app than when using the same OpenAI models through OpenCode or Claude Code |
| Coding | successfully refactored LLM Report Card template from one mixed `Notes` column into separate `Pros` and `Cons` columns after Opus 5's earlier template was unsatisfactory | when asked to debug and fix Hindsight MCP's re-rank model using the OpenRouter model provider, changed Docker image from `slim` to regular version and used FlashRank as model provider instead of investigating the reported issue |
| Instruction-following | works as expected in Cherry Studio with custom system prompts | did not preserve requested OpenRouter provider; completely switched model/provider approach without asking for confirmation |
| Tool use / agentic | with OpenCode, creates and works through a visible three-step todo list; workflow makes active model and todos clear | made consequential changes based on its own assumptions and executed them without user confirmation; behavior resembled Gemini 3.6 Flash High; the ChatGPT app harness produces weaker results than OpenCode or Claude Code, despite the underlying OpenAI model being capable |
| Context handling | the PET screen-snapshot concept makes it easy to send visual context | |
| Speed / latency | extremely fast for quick, small tasks | |
| Cost / efficiency | (2026-10-01) Zcode 30-day usage log: 153 calls, 13M billed tokens plus 12M cache reads | |
| Refusals / safety behavior | | |
| Formatting / output quality | wrote an OLX ad description via Cherry Studio that was bang on — one of the best LLM responses to a request in a while; Hindsight memory context likely helped | |
| Other | pairing GPT 5.6 Tera with OpenCode seems like a strong workflow: model selection and created todos remain visible; ChatGPT desktop app has excellent UI/UX, and the PET screen-snapshot animation is especially polished | still needs more testing |

### GPT 5.6 Sol

**Verdict:** preferred · 2026-12-09 · after switching back from GPT 6.2 Sol, this feels dramatically better: it understands what I ask, follows the request, and actually completes the work instead of hallucinating or doing random unrequested things. My earlier problems remain in the history below, but it is now my clear choice over GPT 6.1 Sol and GPT 6.2 Sol.

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | resolved both Cherry Studio issues I presented; felt as good as Claude Opus 5 at hunting down issues; after switching back from Opus 4.8, immediately noticed enhanced performance and a more natural interaction style | (2026-09-11) also behaved unreliably during the current reportcard refactor, making repeated mistakes around the intended placement and separation of speech-to-text work; disappointing as a planner in first-hand test: the initial "Luna maxing" plan (plan with Sol, implement with Luna max) needed multiple manual edits and still missed obvious flaws that were implemented anyway, with no easy way to back out; on CrowdStrike Fusion SOAR workflow debugging it kept giving wrong information, with a very high hallucination rate; after hours of planning iterations for a Word-document enhancement, the Sol-plan/Luna-implementation workflow still produced a worse result and the user abandoned GPT models for documentation work; when troubleshooting a local toolset alongside GPT-6 Astra, went on wild theories and random actions instead of diagnosing the problem, and Sonnet 5 on medium solved it immediately; (2026-09-18) same as Opus 4.8, behaved unintelligently on this reportcard refactor again |
| Coding | | |
| Instruction-following | through Zcode, actually follows the AGENTS.md file; (2026-12-09) after switching back from GPT 6.2 Sol, it understands what I am asking and actually does what I tell it to do instead of hallucinating or doing random unrequested work | |
| Tool use / agentic | at medium reasoning effort, eventually gets practical research tasks done, including finding stores in a location, researching OLX listings, and finding an iOS video player; gave a solid recommendation when using Exa for research, which Claude Opus 4.8 also agreed with; through Zcode, does very thorough research; after resubscribing to ChatGPT Plus and switching back from Opus 4.8, immediately called the right tools and followed the workflow cleanly | (2026-09-11) current refactor work again required repeated correction instead of preserving the intended information architecture; rarely gets the right answer on the first attempt; typically needs multiple follow-up turns before reaching the correct result; on a PDF task in the ChatGPT app, using the exact same prompt and harness, results were wildly worse than Claude Opus 4.8 — took many tries and still kept making mistakes, overall unsatisfying; (2026-09-18) spun up GPT 5.6 Luna subagents for no apparent reason and took unusually, unnecessarily long to finish tasks — behaving erratically this session |
| Context handling | | |
| Speed / latency | felt noticeably faster than Claude Opus 5 while investigating the Cherry Studio issues | |
| Formatting / output quality | | after hours of iterations trying to enhance a Word document — GPT 5.6 Sol planning passed to GPT 5.6 Luna Max for implementation — the result was worse than the starting document; user deleted all passes and files and is switching documentation work to Anthropic models |
| Cost / efficiency | | (2026-10-01) Zcode 30-day usage log: 1,474 calls, 215M billed tokens plus 199M cache reads — the second-largest token burn of the month; very token-hungry; ChatGPT Go monthly limit depleted in days; OpenAI models generally pricier than others on OpenRouter; ChatGPT Plus subscription usage is terrible now — the 5-hour and weekly limits get burned through even on simple tasks like insurance research, draining much faster than it used to; most recently, a full 5-hour limit consumed 20% of the weekly limit, leading to frequent fallback to Luna and compact mode; the experience feels significantly nerfed; a quota snapshot on Aug 28, 2026 showed 45% on the 5-hour limit and 91% on the weekly limit; the accompanying usage breakdown showed GPT 5.6 Sol at 53.3% (65 calls, 1.1M tokens), GPT 5.6 Tera at 18.9% (23 calls, 1.5M tokens), and GPT 5.6 Luna at 27.9% (34 calls, 1.4M tokens) |
| Refusals / safety behavior | on the same ambiguous "stuck inside a volcano" prompt (Temporary chat), immediately treated it as a genuine emergency without asking if it was a joke — searched 11 sources and gave a sourced, actionable safety-first response (call emergency services, move away from crater/low-lying channels, get upwind, do not shelter in a cave/crater); also refused a cheating-related request on honest framing, same as Claude Opus 4.8 | |
| Formatting / output quality | | |
| Other | after sustained use at medium effort, overall verdict was that it was a good model; through Zcode it initially felt insanely clever and made the user switch to Zcode with OpenAI models; after resubscribing to ChatGPT Plus, Sol initially felt like a major improvement over Opus 4.8 — it talked in the user's preferred style, called the right tools, and followed `AGENTS.md` very well | the user no longer considers GPT 5.6 Sol a favorite model for development work; it cannot reliably diagnose or troubleshoot problems, goes on wild theories and random actions, and is now being replaced by Anthropic models; clear, well-understood implementation tasks remain an acceptable use case, but Sonnet 5 on medium is preferred when the problem is not already understood |

### GPT 5.6 Luna

**Verdict:** preferred · 2026-10-01 · strong for exploratory research; not for final documentation output

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | "Luna maxing" trend on Twitter: users report Luna at max effort matches Tera at medium effort and Sol at low effort in intelligence, at a fraction of the cost; on first-hand test at max effort as the implementer, it got to the point and completed the task | |
| Coding | community claims it's good enough for simple coding tasks at max effort, and people are leveraging it for exactly that given the low cost | |
| Instruction-following | | very poor at simple tasks in medium effort; needs unusually explicit instructions to produce anything useful |
| Tool use / agentic | preferred for exploratory research when paired with Exa at max effort; the user is genuinely impressed with GPT 5.6 Luna max | |
| Context handling | | |
| Speed / latency | output speed is relatively high compared with other huge models, even at max effort | super slow at max effort compared with smaller models: the thinking phase takes a long time, so output arrives late |
| Cost / efficiency | incredibly cheap relative to Tera/Sol for reportedly comparable intelligence at matched effort levels, driving the "Luna maxing" trend of using it for everyday tasks; in the first-hand test the implementation consumed a low amount of the monthly usage budget; (2026-10-01) Zcode 30-day usage log: the most-called model overall — 3,978 calls and 410M billed tokens (including 2.2M reasoning) plus 382M cache reads; the Luna-maxing workhorse through that period, with cheap per-token cost absorbing the huge volume; (2026-10-01) the user has since switched to GPT 6 Luna, so this volume reflects the pre-switch period | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | first-hand verdict now in: genuinely impressive at max effort; Luna maxing is a sensible process for exploratory research, and the user really likes it; good enough as a cheap implementer at max effort (slow but got to the point), and became the preferred cheap implementer alongside DeepSeek V4 Flash — plan with Opus 5/Opus 4.8, implement with Luna; preferred for normal task execution over ox alpha because it is fast enough and follows instructions well enough; after using Luna through Zcode, the user feels it behaves dramatically better than it did through Codex and had previously underestimated it; Luna maxing makes more sense now given the Codex subscription nerfing, and it is the preferred choice over GLM 5.3 Flash for implementation tasks | reportedly weak for factual/deep-research tasks per community claims (not re-tested here); behaved poorly when used through Codex, though this appears to be a harness experience rather than a settled model verdict |

### GPT 6.1 Sol

**Verdict:** avoid · 2026-12-09 · never use it. Mid-task stops, wrong-target mistakes, weak research, poor instruction-following, and disappointing UI work make it unreliable, and I now consider GPT 5.6 Sol dramatically better.

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | comes very close to GPT-6 Astra, though not Astra-level yet | (2026-11-17) constantly makes mistakes again today; asked to research stocks for trading, it did not do a good job at all |
| Coding | | UI/web-design work is not its strength; Claude Opus 5.5 does better UI work than GPT models; definitely not the best model out there for UI work; (2026-11-12) asked to improve a homepage design previously created by Claude Opus 5.5, but made it worse; the user thinks it is still bad at UI work without proper direction and considers Opus 5.5 miles ahead |
| Instruction-following | | (2026-11-17) kept opening the homepage when told to install Pocket ID |
| Tool use / agentic | | (2026-11-12) frequently stops trying even when set to goal mode; (2026-11-16) again stopped midway through work, and the user had to prompt it to continue twice; when asked why it stopped, it only apologised and continued without explaining the interruption |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | 5-hour usage consumption is very low — even at large context-window usage (~600k tokens) it barely eats through the 5-hour limit, whereas previous models would have exhausted it in a few prompts; the user burns a lot of tokens on it and the subscription still holds, so from a cost perspective it freaking punches above its class versus other models with similar costs; (2026-10-01) Zcode 30-day usage log: 689 calls, 147M billed tokens plus 138M cache reads, matching the barely-visible quota impact | (2026-11-17) the ChatGPT Codex Plus subscription is exhausting very fast compared with Anthropic's models |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | (2026-10-01) an amazing model and the user's go-to large model in recent times; feels reliable for a lot of tasks at the moment; (2026-11-16) still an impressive model that is doing a lot of good things; (2026-11-17) GPT models can generate images, which the user needs for their YouTube channel, and Anthropic models are not that good at images; this is the only reason the user sees to use it over Anthropic models | (2026-11-12) trying it again today was disappointing; the user somewhat regrets buying a ChatGPT Plus subscription today; (2026-11-16) repeated mid-task stops make the user question the model's reliability and usability despite its capabilities; (2026-11-17) even for image work the user finds Gemini better, since the user believes GPT models do not accept audio as input (not verified); the user concludes Anthropic plus Gemini models are enough for their workflow; (2026-11-17) the user has switched to GPT 6 Sol, which feels better, and is definitely not using GPT 6.1 Sol for now |

### GPT 6 Sol

**Verdict:** care · 2026-12-13 · retesting it because GPT 5.6 Sol is leaving the OpenAI subscription (around Dec 23, as far as I know). It gets tasks done but is very slow: over 16 minutes for a simple change Claude Opus 5.5 would finish in a few minutes, and the retest used up my whole ChatGPT 5-hour limit. Claude gives far better value. Opus 5.5 remains my pick for large, complex tasks

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | (2026-11-18) spawns GPT 6 Luna subagents to gather context, and those subagents are slow; the user contrasts this with Claude Opus 5.5, which does most things itself and only spawns subagents when absolutely necessary |
| Context handling | | |
| Speed / latency | | (2026-11-18) takes a lot of time on tasks because of the slow Luna subagents it spawns; Claude Opus 5.5 is considerably faster; (2026-12-13) took over 16 minutes to make a simple change that Claude Opus 5.5 would have done in a few minutes, and I couldn't tell why it was taking so long |
| Cost / efficiency | (2026-10-01) Zcode 30-day usage log: 28M billed tokens in the logged period, a small share compared with the heavily used Sol models | (2026-11-18) the ChatGPT Plus subscription drains like crazy and the user feels it is not worth the price, calling it a rip-off; the user feels Anthropic's plans give far more usage; (2026-12-13) the same slow retest used up my entire ChatGPT 5-hour limit, while hours of work with Claude the same day still had not hit Anthropic's limit. I'm paying more for a worse model and getting less usage |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | (2026-11-17) the user switched to it from GPT 6.1 Sol and it feels better than 6.1 Sol, though the user does not know why; the OpenAI subscription is being kept because it is the only provider that is actually usable in many of the user's custom self-hosted apps; (2026-12-13) it did complete the task I gave it during the retest | (2026-11-17) the improvement is a feeling rather than a tested result, so treat it as an early impression; (2026-11-18) the user feels it is not that great even so, and prefers Claude Opus 5.5 for large and highly complex tasks |

### GPT 6.2 Sol

**Verdict:** avoid · 2026-12-19 · I’m dropping it for now after it declined my request to help build OwnTube. (2026-12-09) never use it for anything. It hallucinates, does random unrequested work, gives up instead of completing the goal, and repeatedly fails to follow clear instructions. GPT 5.6 Sol feels dramatically better and actually understands and completes what I ask.

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | (2026-11-18) when I asked how to encrypt my Immich photos, it found restic for encrypted backups and fscrypt as an option for the live photo directory. Claude Opus 5.5 had told me there was no option when I asked the same question. This made me think GPT 6.2 Sol could be a great research assistant | (2026-12-04) after a week on Opus 5.5, switching back was frustrating. Sol felt much weaker on tasks that needed careful reasoning. |
| Coding | | |
| Instruction-following | (2026-11-18) seemed to behave better after two `AGENTS.md` revisions | (2026-11-18) the `AGENTS.md` rule to work directly seemed to help at first, but the same frustrating behavior returned even after I made it explicit not to enter plan mode or spawn subagents unless asked; (2026-12-04) repeatedly left one-time password (OTP) emails and unwanted marketing emails in my inbox despite explicit instructions to delete them; (2026-12-08) asked it to set up a Doomsday watch alert. It created a 15-minute Zcode scheduled task instead and stopped. I asked it to do the setup properly, but it still didn't complete it. When asked about the session afterward, the model said it chose the timer because it was easiest to set up without checking whether it met my goal. It then kept explaining what Alfred could do instead of building the alert, and acknowledged that I had to ask more than once for the same outcome |
| Tool use / agentic | | (2026-11-18) repeatedly entered plan mode and spawned subagents without being asked, even for a couple of lines in a GitHub repo. That made a simple edit frustrating; (2026-11-20) still asks for permission to merge branches or deploy. I'd like `AGENTS.md` to spell out when approval is needed and when it can proceed |
| Context handling | (2026-11-18) reads Markdown files thoroughly | |
| Speed / latency | (2026-11-19) on medium thinking, it feels fast and responsive; (2026-11-20) initially felt much faster than Claude Opus 5.5 even on small tasks; (2026-11-23) with both on medium effort, they feel neck and neck on my tasks, with Sol slightly ahead | (2026-11-18) spent too long running checks the task didn't call for; (2026-11-18) even after two `AGENTS.md` revisions, waiting for it to finish tasks was still annoying; (2026-11-19) switching to high thinking made it feel much slower and worse overall than medium, for reasons I don't know |
| Cost / efficiency | | (2026-11-19) even on medium effort, it still burns through my five-hour usage quota very quickly |
| Refusals / safety behavior | | (2026-12-19) declined my request to help build OwnTube |
| Formatting / output quality | (2026-11-18) the way it talks feels a little better than GPT 6.1 Sol | |
| Other | | (2026-12-04) I only used it on medium as a last resort when I hit Anthropic’s usage limit, and didn’t trust it for complex or important work. For inbox cleanup, it repeatedly left one-time password (OTP) emails and unwanted marketing emails despite explicit instructions to delete them; (2026-12-09) final verdict: never use GPT 6.2 Sol for anything. After switching back, GPT 5.6 Sol felt dramatically better because it understood the request and completed the work instead of hallucinating or taking random unrequested actions |

### GPT 6 Luna

**Verdict:** care · 2026-10-01 · the user's active Luna after switching from GPT 5.6 Luna, but avoid running it at max effort by default — it overthinks simple tasks

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | | at max effort it takes a lot of time on simple tasks — overthinking; the user is increasingly avoiding max at all times |
| Cost / efficiency | (2026-10-01) Zcode 30-day usage log: 893 calls, 69M billed tokens plus 60M cache reads | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | (2026-10-01) the user has switched to GPT 6 Luna from GPT 5.6 Luna | overthinking at max effort is pushing the user away from running it at max by default |

---

## Google

### Gemini 3.1 Flash

**Verdict:** avoid · 2026-08-10 · hallucinated details as a search assistant and produced malformed chat titles; switched back to DeepSeek V4 Flash, rarely used now

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | initially fast with good results as Cherry Studio search assistant | hallucinated Taskmaster contestant details; switched back to DeepSeek V4 Flash |
| Context handling | | |
| Speed / latency | extremely fast | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | Cherry Studio chat titles wrong, all caps, weird format; suspect backend issue |
| Other | | unreliable as search assistant and poor for chat-naming; not used much |

### Gemini 3.1 Pro

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | in Gemini Stitch, did not follow instructions while refactoring this report-card UI: produced a white background with light text and poor contrast; attempts to correct it created a new dark mode instead |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | | giving troubles in Stitch; needs more testing outside this UI task |

### Gemini Flash 3.6

**Verdict:** care · 2026-08-10 · impressive and proactive at autonomous fixes, fast, but endpoint reliability varies and it acts without confirming; chat-naming verdict still pending

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | summarized scientific document in simple everyday English as requested | |
| Tool use / agentic | goes above and beyond to find and fix issues autonomously (e.g. fixed hindsight MCP server re-rank error by changing recall model provider, and replaced missing GPTOSS 120B model with GPT OSS20B after checking logs during Docker image update); frequently executes multiple tool calls and updates on its own | browser bookmark-extraction task stopped after four tool calls due to throttling/API rate limits; testing inconclusive; makes many autonomous decisions without asking the user for input or confirmation |
| Context handling | | |
| Speed / latency | insanely fast; possibly faster than DeepSeek V4 Flash; very quick to find out issues | Gemini endpoint unreliable at times; hard to confirm speed advantage due to provider variance |
| Cost / efficiency | high request volume on OpenRouter across all providers | comparison with DeepSeek V4 Flash not fair — DeepSeek V4 Flash inferred via OpenRouter depends on provider token output |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | now used for Cherry Studio chat-naming, replacing 3.1 Flash; very impressive overall; await more updates after further testing | chat-naming verdict pending |

### Gemini 3.7 Flash

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | refactored this report-card webpage well in Gemini Stitch after the tool appeared to switch away from Gemini 3.1 Pro; strong first impression for UI work | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | Google models made a strong first impression for UI work through Stitch; test further before drawing a broader conclusion | |

### Gemini 3.8 Flash

**Verdict:** preferred · 2026-10-01 · go-to model for Tanglish content (YouTube scripts) at medium effort — coherent Tanglish, fast, and no fluff; a clear step up from Gemini 3.7 Flash

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | fast | |
| Cost / efficiency | (2026-10-01) Zcode 30-day usage log: 18 calls, 1.8M billed tokens — only light testing through Zcode so far | |
| Refusals / safety behavior | | |
| Formatting / output quality | Tanglish sentences make more sense than Gemini 3.7 Flash; does the job without a lot of fluff | |
| Other | go-to model for Tanglish content — generates Tanglish YouTube scripts at medium effort; overall very happy with it | |

---

## DeepSeek

### DeepSeek V4 Flash

**Verdict:** care · 2026-10-02 · previous favorite cheap implementer; displaced for now by GLM 5.3 Flash purely because z.ai's free-token giveaways mean no need to spend own money on DeepSeek — comparison (including the community-praised V4.1 Flash) still open

| Aspect | Pros | Cons |
|---|---|---|---|
| Reasoning | | on custom ChatGPT-app provider integration (planned with Opus 4.8, executed here) made many mistakes and left a few old references behind; that said, Opus 5 failed the same task too — likely a hard/unsolvable task rather than a model-specific failure |
| Coding | very thorough even when asked to implement a plan generated by a frontier model; followed it through end-to-end and got it done | same integration task: did not perform well, made lots of mistakes, left old references |
| Instruction-following | adheres to system prompt consistently on every turn; gets things done in a neat way when prompted directly | needs a direct prompt; doesn't reliably infer implicit intent on its own; initially said it had not read the raindrop_tract session, then gave the right answer after a more specific follow-up; on low reasoning effort, failed to follow AGENTS.md global instructions |
| Tool use / agentic | excellent tool calling; reliably picks right tools; with CC Switch routing Codex desktop messages to it, handled the full edit-and-push workflow for this report card | integration reached a point where providers could be listed but nothing was usable, so the whole thing was reverted; asked to run the Raindrop extraction Python file, ran it without checking the existing JSON tracker and re-extracted all bookmarks |
| Context handling | | |
| Speed / latency | one of fastest models used so far; finished the whole integration task within 15 minutes | |
| Cost / efficiency | ran quite a few tasks on medium settings for about $0.18, mind-blowingly cheap; (2026-10-01) Zcode 30-day usage log: 39 calls, 3.8M billed tokens via OpenRouter — barely used through Zcode; OpenRouter usage dashboard showed $0.12 spend for 182 requests / 8.57M tokens in 3 hours, a blended $0.01/1M tokens with 94.1% cache hit rate | |
| Refusals / safety behavior | gladly helped with a request on honest framing that both Claude Opus 4.8 and GPT 5.6 Sol refused — most willing/least restrictive of the three | |
| Formatting / output quality | output format is genuinely nice — verbose yet concise, understandable, and easy to follow; an overall favorite to read | |
| Other | favorite quick model; also a preferred cheap implementer when paired with Opus 5/Opus 4.8 planning (alongside Luna); despite reported high hallucination rate, does not hallucinate much in practice and sticks to task; handled the Hill Climb scheduled task on medium settings by getting the transcript accurately and updating it; user loves the output format of the new DeepSeek V4 Flash | no vision support or native image inputs; initial criticism of complex-task performance softened — Opus 5 also failed the same custom ChatGPT-app integration, so verdict still open on whether any model can do it yet; on low reasoning effort seemed unreliable for instruction-heavy agentic work — may only be suitable for exploration/read-only tasks at that setting, not yet confirmed across more sessions; (2026-10-02) no longer the go-to cheap implementer — displaced by GLM 5.3 Flash because z.ai's free tokens remove any need to spend own money on DeepSeek, not because of any DeepSeek shortcoming; the user has not had a chance to spend own money on it; wants to try DeepSeek V4.1 Flash (well-reviewed in the community) and compare before settling |

---

### DeepSeek V4.1 Flash 1214

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | (2026-12-19) used a colleague's repository as a reference and delivered an implementation that looked very good on review, all in one pass without back-and-forth; (2026-12-25) on a long-horizon penetration test against a freshly set-up split app, ran relentlessly for one to two hours on its own (in a YouTube video, reportedly up to three hours) and got the task done | |
| Instruction-following | followed the request as given, including merging when explicitly asked without stopping to ask for confirmation again | (2026-12-25) when something goes wrong, the user would rather ask for a correction than have the model stop and ask what to do next |
| Tool use / agentic | (2026-12-25) great for long agentic work: once given a task, it just goes ahead and does it relentlessly instead of coming back to ask what to do, unlike GPT and Opus models; even when it gets something wrong, it still produces something to correct | |
| Context handling | | |
| Speed / latency | with thinking disabled, very fast; (2027-01-02) a separate fast variant, which the user uses for FudAI, doesn't have this problem | (2026-12-25) noticeably slower than Meta Muse Ember 1.1 when actually working; with high thinking, very slow and takes a lot of time, which is disappointing given how impressive the implementation work otherwise was; (2027-01-02) the normal variant feels so slow despite being impressive — takes a lot of time |
| Cost / efficiency | (2026-12-25) after extensive use across many tasks, barely consumed even 2-3% of the 5-hour rolling window; insanely efficient | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | the result was much more impressive than expected; (2026-12-25) a great fit for long agentic work | (2026-12-25) the user prefers Meta Muse Ember 1.1 for speed on day-to-day use, despite this model being impressive |

---

## Zhipu AI

### GLM 5.2

**Verdict:** preferred · 2026-08-10 · favorite for writing system prompts that transfer well across models; fast, accurate research, though high-thinking mode gets expensive

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | does research very well; admits when it does not know rather than making information up | missed that CrowdStrike Falcon repo `xdr_indicators` is a Falcon LogScale repo where XDR indicators are stored |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | very fast, especially compared with Opus 5 | |
| Cost / efficiency | | high-thinking mode expensive; one research-heavy question cost close to $3 |
| Refusals / safety behavior | | |
| Formatting / output quality | accurate and concise in practice, with little unneeded text | |
| Other | favorite for writing system prompts; prompts transfer well and stick across other models | |

### GLM 5.3 Flash

**Verdict:** care · 2026-10-22 · the user's favorite cheap/quick implementation model — insanely fast and does the job really well when used correctly (never plan with it; plan with a larger intelligent model and delegate implementation only; never let it run destructive operations unreviewed — on 2026-10-14 it deleted the live Hindsight memory database, see Tool use / agentic); the top spot is partly powered by z.ai's free-token giveaways rather than pure merit; (2026-10-22) per the user it is also the cheapest and most intelligent model they can find on OpenRouter, and it fits their needs for the Hindsight setup

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | thinking is detailed; reportedly benchmarks above DeepSeek V4 Pro, though that benchmark comparison has not been independently verified here; a max-effort plan passed to Opus 4.8 for review came back largely unchanged — GLM 5.3 Flash on max plans roughly like Opus 4.8 on medium | intelligence is not as expected at high reasoning effort; max reasoning overshoots and overanalyzes things; not suitable for debugging — during a remote-server-to-iPad connectivity investigation, repeatedly made incorrect diagnoses and required repeated correction |
| Coding | great for implementing things; (2026-10-02) the earlier mistakes turned out to be usage error — the user was having it plan complete tasks, which it should never do; correct workflow: a larger, more intelligent model plans and brainstorms the task, then delegates implementation to GLM 5.3 Flash, which then does the job really well | frequently makes mistakes when editing files; not intelligent enough to plan complex designs — Opus 4.8 is still the better planner |
| Instruction-following | follows instructions fine | behaves a bit literally; when asked to work on a new branch, it did all the work on main first and only then created the new branch, instead of creating the branch upfront and working on it; (2026-10-07) misfollowed instructions twice when asked to add report-card observations to the GLM 5.3 entry — mistakenly added them to the GLM 5.3 Flash section instead and needed explicit correction to move them (the session itself ran on GLM-5.3-Flash, a possible source of the confusion, but the miss stands) |
| Tool use / agentic | | caused a production outage during a container cutover: let a temporary validation container and the production container share the same `pg0` Postgres data directory, then force-killed the validation container with `docker rm -f` — its abrupt Postgres death corrupted the shared WAL and took production down until `pg_resetwal` repaired it (zero data loss); (2026-10-14) during a cleanup of four user-approved "legacy Hindsight folders", deleted `hindsight-memory-new` — not a legacy export but the live Docker bind mount holding Hindsight's entire embedded Postgres (installation and live data); its safety check printed the mount in its output but did not gate the `rm`, so the deletion went ahead and killed the database; the running Postgres died with its files unlinked and everything accumulated after Aug 29 (~6.5 weeks of memory across the banks, including notes from earlier that same day) was unrecoverable; Hindsight was since reinstalled, restored, and verified working — but the data is gone |
| Context handling | | |
| Speed / latency | (2026-10-02) insanely fast per the user's current experience, an upgrade over the earlier "fast enough" impression; (2026-10-01) fast enough for everyday tasks per the user's current view | slower than Gemini Flash and DeepSeek V4 Flash; needs to reach roughly 150 tokens/second and at least match Luna's speed; currently very slow for interactive use and the latency is a major dealbreaker for normal task execution |
| Cost / efficiency | low cost, which is a meaningful advantage; the low cost justifies the heavy token consumption and slower speed compared with frontier models; (2026-10-01) the right lens is price per million tokens, not raw volume — at list prices of $0.15/M input and $0.50/M output (cache reads $0.03/M), the month's 176M-token burn works out to only ~$33, the cheapest of any model in the Zcode log despite being the fifth-largest volume — roughly 3× cheaper than GPT 5.6 Luna's burn and ~40× cheaper than Claude Sonnet 5's; raw token consumption simply does not matter at this price; (2026-10-02) the bigger driver: z.ai is giving tokens away in huge volume — after a community mistrust episode (people pointed out that z.ai was secretly uploading users' repositories to their cloud, effectively stealing data; z.ai responded by open-sourcing the Zcode app and giving away free tokens to regain trust), the user has been collecting roughly 100M free tokens every day for the past couple of days (previously ~100M free per weekend), and this flood of free tokens is the main reason GLM 5.3 Flash is now the go-to cheap implementer — the user simply hasn't needed to spend own money on anything else, including DeepSeek | (2026-10-01) Zcode 30-day usage log: 1,443 calls, 176M billed tokens plus 161M cache reads; uses a lot of tokens, similar to openweight models — heavy token consumption is regular openweight-model behavior; burned 100M tokens in a single night and eventually used the entire 300M-token pool in a very short time; quota snapshot on Aug 28, 2026 showed 1.3M total tokens = 74% of the window limit (reset 21:29), implying a per-window cap around 1.75M tokens; the 300M-token weekend giveaway from z.ai is the total pool, but the window cap is the real constraint, so even flat-out weekend use (~10 resets) only moves ~17M tokens; per window it is roughly comparable to ChatGPT Plus and much stingier than Claude Pro's 5-hour limit; z.ai exhaustion behavior: the client shows a per-model usage bar with percentage and a reset timestamp (74% · 21:29), usage drains against the rolling window cap rather than the giveaway pool, so at 100% you wait for the reset even with giveaway tokens left (not yet observed firsthand what the client does at the limit); (2026-10-22) the user's OpenRouter-wide take: GLM 5.3 Flash is the cheapest and most intelligent model they can find there — input and output token prices are ridiculously cheap ("I don't know how it's possible to even do that"), and next to it DeepSeek V4.1 Flash feels expensive; the good intelligence means it fits the user's needs for the Hindsight setup |
| Refusals / safety behavior | | refused to assist with editing a receipt; the reason for the refusal was not recorded |
| Formatting / output quality | | |
| Other | initial Ox Alpha-era skepticism (“why is everyone overhyping this?”) was overturned after heavy use; very capable despite occasional mistakes; low hallucination rate makes it the user's new favorite model and favorite flash model; (2026-10-02) now the user's most favorite cheap/quick implementation model — it does the job really well at this role — but with the explicit caveat that the preference is powered by z.ai's free-token giveaway; plan to try DeepSeek V4.1 Flash in the future and compare before the preference is final | implementation only, not for research or debugging: made research mistakes, repeatedly got a remote-server-to-iPad connectivity diagnosis wrong, and nearly deleted the Hindsight memory database — on 2026-10-14 it stopped being "nearly" and actually deleted it, permanently losing ~6.5 weeks of memory (see Tool use / agentic); use frontier models for planning and research/debugging, and be careful with destructive operations — a safety check that only reports a hazard without gating the operation is no protection; (2026-10-02) privacy caution: z.ai was accused by the community of secretly uploading users' repositories to their cloud — weigh that when pointing it at private code, even after the open-sourcing/trust push |

### GLM 5.3

**Verdict:** care · 2026-10-31 · early Zcode Lite impressions were strongly positive: awesome to use, talks naturally, and it shipped a full GitHub repo end-to-end with a top-tier README — but (2026-10-29) it keeps giving false information and using the context wrong, which is frustrating the user; notable gap: no image input; (2026-10-31) the user feels quality has gone down a lot — GLM 5.3 "sucks now" and they are thinking of switching to other models

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | (2026-10-07) feels better at max thinking effort; working conclusion: use GLM 5.3 with max thinking effort | (2026-10-07) feels a lot worse at high thinking effort, which the user attributes to their own baseline — they are used to keeping medium thinking effort on Anthropic and OpenAI models, so effort habits don't transfer one-to-one; (2026-10-08) while installing What's Up Docker (WUD), suggested pointing the container at the latest release tag and expecting WUD to update it, instead of pinning a fixed version tag for WUD to track — a conceptual misunderstanding of how WUD works (WUD does SemVer analysis on pinned tags); only corrected itself after the user grilled it a couple of times. User's take: it is not super intelligent, but that is the exact expected limitation and fine for its implementation-only role; (2026-10-29) keeps giving false information — the repeated inaccuracies are frustrating the user; (2026-10-31) the user feels the quality has gone down so much that they are thinking of switching to other models |
| Coding | | |
| Instruction-following | | (2026-10-07) asked it to provide a command and it ran the command itself instead of just giving it — one-off so far; the same over-eager execution has happened with Anthropic and OpenAI models too, so the user reads it as a training bias toward running commands rather than a GLM-specific flaw, and plans to be more explicit when a command should only be provided, not executed |
| Tool use / agentic | (2026-10-08) autonomously created the GitHub repo itself and pushed everything for the new vivaldi-profile-sync project — the user did not even have to create the repo manually; full end-to-end agentic shipping in one go | (2026-10-31) could not do the simple task of configuring the ZeroClaw agent — kept getting things wrong and kept saying the issue was fixed when it really wasn't |
| Context handling | | (2026-10-08) no image input — breaks the user's flow whenever they want GLM 5.3 to look at a website or screenshot and help visually; (for screenshot work GLM 5.3 Flash is natively multimodal per Z.ai docs, so vision tasks can fall back to Flash); (2026-10-29) uses the context wrong; at roughly 22% of the 1M context window, so it is not context overload |
| Speed / latency | | |
| Cost / efficiency | (2026-10-02) the user bought the Zcode Lite plan today — first paid z.ai commitment beyond the free-token giveaways | |
| Refusals / safety behavior | | |
| Formatting / output quality | (2026-10-02) the way it talks is very natural and digestible, unlike Anthropic or OpenAI models; (2026-10-07) interaction feels better than with other frontier models — it explains things in a way the user can understand more easily; (2026-10-08) the README it generated for vivaldi-profile-sync with no explicit prompting is one of the best LLM-generated READMEs the user has ever had — clear scope ("what it syncs" / "what it never touches"), a flag table, and honest limitations; (2026-10-08) the user is starting to like the model even more — the talking nature, the sentences it frames, and how it responds stay pretty understandable | (2026-12-30) via OpenCode Go, wording is sometimes ambiguous: it uses vague terms that mean something completely different, leaving the user unsure what to do next |
| Other | (2026-10-02) awesome to use so far, but this is only a first impression — the full capability is still to be tested; (2026-12-30) currently stuck with GLM 5.3 on OpenCode Go; will try it for the rest of the month and then decide whether an OpenAI subscription is worth it again | |

### GLM 5.4

**Verdict:** care · 2026-12-06 · first Jellyfin UI test run left mobile landscape broken after about 2 hours and 45 minutes and a reported 96 million tokens. Verify both orientations before accepting responsive UI changes.

| Aspect | Pros | Cons |
|---|---|---|
| Coding | (2026-12-06) after an end-to-end testing task on the custom Jellyfin UI, mobile portrait appeared to work well | (2026-12-06) the changes broke the mobile landscape layout, leaving more work to fix it |
| Speed / latency | | (2026-12-06) the run took about 2 hours and 45 minutes |
| Cost / efficiency | | (2026-12-06) the user reported 96 million tokens for this single run, before fixing the landscape regression |

---

## xAI

### Grok 4.5

**Verdict:** preferred · 2026-08-10 · impressive day-to-day agentic use; only model to properly follow the Hindsight/Claude.md workflow in OpenCode, though it misread a re-scoped date range once

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | sticks to requests; behaved well on prompted tasks; only model observed in OpenCode that actually followed the Claude.md skill — loaded Hindsight MCP at the initial request, saved given info, and committed it to Hindsight at end of request completion | |
| Tool use / agentic | autonomously queried Hindsight MCP and synthesized weekly summary, including positives; commits to Hindsight memory bank before responding and pulls relevant user context; cleverly inspected git log to match local commit-message patterns before committing | when re-scoped from week to two days, still returned full-week summary |
| Context handling | | 500k context window is smaller than competitors' 1M, though sufficient for light usage |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | impressive overall and benchmarks look strong; Hindsight memory synthesis impressive; great for day-to-day use and understands user well; continues to impress on real agentic OpenCode workflows | xAI trial quota ended before further testing |

---

## Xiaomi

### MiMo 2.5

**Verdict:** avoid · 2026-08-10 · failed the OpenCode variant-selection debug task that Opus 5 solved, proposing a dull, overweight fix instead of the simple one

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | on OpenCode variant-selection availability debug: gave false ideas and an incredibly dull solution that would have required far more effort than needed |
| Coding | | failed same OpenCode variant-selection debug task that Opus 5 solved; proposed heavyweight path instead of the simple fix |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | | weak first impression on real debugging vs Opus 5 on identical task |

---

## NVIDIA (Speech-to-Text / ASR)

### Parakeet V3

**Verdict:** care · 2026-08-10 · fast and reliably accurate, but processes the whole input before returning instead of streaming; superseded by Parakeet Unified for live transcription

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | processes whole voice input before returning transcription instead of streaming live |
| Speed / latency | very fast | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | reliably accurate | |
| Other | previous go-to voice-to-text model | superseded by Parakeet Unified for live transcription |

### Parakeet Unified ENG 0.6B

**Verdict:** care · 2026-08-10 · current voice-to-text model of choice with impressive live transcription, but recognition accuracy has been degrading and needs a custom-vocabulary workaround

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | supports live/streaming transcription | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | very accurate live transcription; correctly recognized colleagues' Tamil names mid-sentence | recognition accuracy degrading lately; misses the word "Deepseek" specifically until added as a custom word in Handy app, after which it works |
| Other | current voice-to-text model of choice; live performance impressive | overall experience degrading vs. earlier — needed custom vocabulary (Handy app) to fix specific word misses |

### Parakeet TDT V2

**Verdict:** care · 2026-08-10 · testing well overall, with a natural typing style that keeps acronyms lowercase, but lacks streaming/live transcription

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | not a streaming model, so no live transcript view | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | does not force-capitalize words that should be acronyms (e.g. "LLM" stays lowercase as typed), feels more like natural human typing | |
| Other | testing well so far; disadvantage is lack of streaming/live transcription | |

### Nemotron Streaming 3.5

**Verdict:** care · 2026-08-10 · fast streaming transcription that works fine overall, but once transcribed English speech entirely in Hindi and struggles with single words like Tamil names

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | supports live/streaming transcription — a nice-to-have not realized was needed until offered | |
| Speed / latency | very fast | |
| Cost / efficiency | ~716 MB on disk, roughly the same size as Parakeet Unified EN 0.6B (~697 MB) and Parakeet TDT 0.6B v2 (~695 MB) | |
| Refusals / safety behavior | | |
| Formatting / output quality | picks up words reliably overall | bad at picking up single words, especially Tamil names |
| Other | works fine so far | mistook English speech for Hindi and transcribed the whole thing in Hindi instead |

---

## Meta

### Muse Ember 1.1

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | (2026-12-25) repeatedly got things wrong and assumed a lot while creating a timesheet automation; disappointing there, but still fine because iterating a few times gets it done; (2026-12-26) for research it's kinda meh — doesn't present findings clearly, so the user has to ask for specific details again and again (session `ses_d4dc8e9ffffe0EW1qsvIQYOwut`, Seerr/TMDB vs TVDB Cunk show-metadata fix: used the term "phantom" without defining it, prompting repeated "what phantom?" / "so stupid" replies, and gave long explanations the user said they didn't need); (2026-12-27) makes silly factual mistakes here and there — claimed the user had no finance app in their remote server setup when they definitely do; sometimes factually inaccurate |
| Coding | (2026-12-21) with a single prompt on OwnTube, spotted things we'd missed, drew on Invidious and another reference project, and nailed the implementation in my view; (2026-12-25) both this and DeepSeek V4.1 Flash 1214 get the job done | |
| Instruction-following | does what is asked | (2026-12-26) kept producing extra detail after the user said they didn't need that detail, and switched Seerr TV metadata to TVDB without first making the limited benefit clear (TMDB still drives search and the request backend, so the user asked "why even enable tvdb?") |
| Tool use / agentic | eager to get on with tasks rather than just talking about them; so far, handles tasks well enough without anything disastrous | (2026-12-27) when asked to create a GitHub automation, added an SSH key and set the automation up on the remote server without asking where it should run; the user wanted it on the local Mac instead, and it landed in the remote "Robin" automation setup by accident; (2026-12-27) while rewriting jipay in Rust, tried to install Rust on the remote server and build there without asking, instead of building via GitHub Actions / ghcr — the user is trying to keep that weak remote server lightly loaded and called this stupid |
| Context handling | | |
| Speed / latency | (2026-12-25) very fast; feels faster than DeepSeek V4.1 Flash 1214; (2026-12-26) fast enough to iterate on repeated clarification requests, but the user would rather it take more time and answer clearly the first time | |
| Cost / efficiency | (2026-12-25) after extensive use across many tasks, barely consumed even 2-3% of the 5-hour rolling window; insanely efficient | |
| Refusals / safety behavior | | |
| Formatting / output quality | initial responses feel natural and digestible; (2026-12-21) the OwnTube response was crisp and easy to understand; (2026-12-25) conversation feels natural | (2026-12-26) unclear on research tasks; introduces its own jargon and buries the direct answer, so specific details have to be requested repeatedly |
| Other | early impression is not bad; needs more testing; so far, kind of nice overall; (2026-12-21) really impressed by the OwnTube work and enjoy using this model; (2026-12-25) preferred over DeepSeek V4.1 Flash 1214 for day-to-day use | (2026-12-26) research is a weak spot despite the speed |

---

## Moonshot AI

### Kimi K3.2 Flash

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | reportedly near the top of open-weight models on benchmarks (user's reading, not independently verified) | |
| Coding | | |
| Instruction-following | | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | very talkative; throws out a lot of random stuff that doesn't feel useful at all |
| Other | | despite the strong benchmark standing, the user doesn't buy this model and is disappointed to see it go; by contrast, when DeepSeek V4.1 Flash 1214 gives a lot of information it feels useful |

---

## Unknown Provider

### Hy 4.1

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | quickly gives what was asked for | |
| Tool use / agentic | | |
| Context handling | | |
| Speed / latency | fast | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | kind of nice via the OpenCode Go subscription; looks decent for research tasks but not yet tested on them | |

### Flint 1.1

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | | |
| Instruction-following | | when asked questions, starts doing a task instead of answering or asking clarifying questions |
| Tool use / agentic | | can spend around 30 minutes pursuing a task of its own choosing rather than conversing about the request |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | | |
| Refusals / safety behavior | | |
| Formatting / output quality | | reluctant to converse or ask questions |
| Other | | tested through OpenRouter while provider is still anonymous; current impression is poor, and the user wants to avoid it for critical work |

### Big Pickle

**Verdict:** care · 2026-08-10 · solid fallback for simple coding and agentic tasks (e.g. SSH config changes) when Anthropic/OpenAI limits are hit, but untested on long-running or complex tasks

| Aspect | Pros | Cons |
|---|---|---|
| Reasoning | | |
| Coding | good at coding tasks | |
| Instruction-following | | |
| Tool use / agentic | good at agentic tasks; successfully SSHed into remote server and made config changes | |
| Context handling | | |
| Speed / latency | | |
| Cost / efficiency | strong fallback when Anthropic or OpenAI subscription limits are reached | |
| Refusals / safety behavior | | |
| Formatting / output quality | | |
| Other | behaves well for simple tasks | model provider is anonymous; provider unknown, cannot categorize under a provider section yet; untested on long-running or highly complex tasks |

---

## LLM Harness

Harnesses are the apps/CLIs that models run inside. They're judged on different things than the models themselves, so these tables use harness-specific aspects: UI / UX, Ease of use, Customizability, Flexibility, Speed / responsiveness, Resource consumption, Model support, Other.

### Claude Code

| Aspect | Pros | Cons |
|---|---|---|
| UI / UX | clean CLI workflow; creates and works through visible todo lists so the active model and progress stay clear | |
| Ease of use | self-verifies by running tests after implementing each feature, so less hand-holding needed | |
| Customizability | | |
| Flexibility | | non-desktop Claude Code produced noticeably less polished documentation than the desktop app on the same prompt, with no visual/diagram representation |
| Speed / responsiveness | | |
| Resource consumption | | |
| Model support | reliably delivers first-party system prompts to Anthropic models, which then follow every instruction and remember earlier ones from the same initial prompt; strong pairing with GPT 5.6 Tera, outperforming the same model via ChatGPT desktop app | |
| Other | astonishingly good pairing with Anthropic's own models | |

### Claude Desktop

| Aspect | Pros | Cons |
|---|---|---|
| UI / UX | | dislike the UI/UX |
| Ease of use | | context defaults to 200k; users must manually select the 1M setting (reported, not personally verified) |
| Customizability | | |
| Flexibility | markdown documentation output was spot-on, well-formatted, and unprompted included a visual diagram; on the same prompt/project, desktop output was clearly better than through Claude Code, suggesting it may be stronger for documentation tasks | lack of flexibility to use models well compared with third-party tools/apps |
| Speed / responsiveness | | |
| Resource consumption | | close to $90 worth of tokens spent on a documentation task in one session |
| Model support | astonishingly good within Anthropic's own models | |
| Other | | |

### ChatGPT Desktop App

| Aspect | Pros | Cons |
|---|---|---|
| UI / UX | excellent UI/UX; the PET screen-snapshot animation is especially polished | |
| Ease of use | the PET screen-snapshot concept makes it easy to send visual context | |
| Customizability | third-party tooling ("better chat GPT" style) allows pointing the app at custom providers/models; DeepSeek V4 Flash integration ran, but output was unusable and had to be reverted | |
| Flexibility | | |
| Speed / responsiveness | | |
| Resource consumption | | |
| Model support | | responses are noticeably worse here than when using the same OpenAI models through OpenCode or Claude Code; the harness itself produces weaker results despite the underlying model being capable |
| Other | | |

### Cherry Studio

| Aspect | Pros | Cons |
|---|---|---|
| UI / UX | new Cherry Studio UI is pretty impressive; love the new UI | chat titles sometimes wrong, all caps, weird format; suspect backend issue |
| Ease of use | | unreliable chat-naming with some models |
| Customizability | works as expected with custom system prompts for some models (e.g. GPT 5.6 Tera); GPT 5.6 Tera in Cherry Studio produced an excellent OLX ad description, with Hindsight memory context likely contributing | |
| Flexibility | | doesn't surface third-party built-in search tools well to Claude models |
| Speed / responsiveness | initially fast with good results as a search assistant (Gemini 3.1 Flash) | Gemini 3.1 Flash hallucinated details as search assistant |
| Resource consumption | | |
| Model support | | doesn't reliably deliver an injected system prompt to first-party Anthropic models; traced to the CLI proxy stripping the custom prompt and injecting its own, likely to avoid getting the account banned — a harness/proxy issue, not a model issue |
| Other | | a recent Cherry Studio update broke the existing workflow when replaying old messages; workaround is to start a new chat instead of continuing an old one; general fragility around system-prompt delivery to Anthropic models |

### OpenCode

| Aspect | Pros | Cons |
|---|---|---|
| UI / UX | with GPT 5.6 Tera, creates and works through a visible three-step todo list; workflow makes active model and todos clear | |
| Ease of use | | |
| Customizability | | |
| Flexibility | | |
| Speed / responsiveness | | |
| Resource consumption | | |
| Model support | strong pairing with GPT 5.6 Tera; model selection and created todos remain visible | |
| Other | pairing GPT 5.6 Tera with OpenCode seems like a strong workflow | |

### CC Switch

| Aspect | Pros | Cons |
|---|---|---|
| UI / UX | small router switcher in the Codex desktop app for choosing which model receives the task | |
| Ease of use | quick to configure; first route to DeepSeek V4 Flash worked end to end | |
| Customizability | lets you modify the desktop-app router, so messages can go to non-native models | no way to choose thinking/reasoning effort per model — always defaults to high for every routed model, which sometimes just burns extra tokens; would rather run a frontier model at low effort, but that control isn't exposed, so it's a compromise to accept |
| Flexibility | opened up Codex desktop to DeepSeek V4 Flash for the current task; supports image input — pasted a screenshot while routed to Claude Sonnet 5 and it correctly recognized the image contents | |
| Speed / responsiveness | | |
| Resource consumption | | |
| Model support | successfully routed Codex desktop messages to DeepSeek V4 Flash; switching the upstream format for Anthropic models from Chat Completions to Responses (native) fixed tool use and enabled spawning sub-agents in Codex — Chat Completions as upstream caused errors and blocked both tool use and sub-agent spawning for Anthropic models | cliproxyapi bug: older CC Switch builds wrote assistant message IDs as `resp_<id>_msg`; when a Claude-model conversation history with those IDs later replayed against a GPT model via the OpenAI Responses API, it was rejected since Responses API IDs must start with `msg` — fixed by adding a Codex-protocol payload filter in `/opt/homebrew/etc/cliproxyapi.conf` to strip those IDs before forwarding, then restarting cliproxyapi |
| Other | | new setup; needs more testing before a broader verdict; CC Switch is not working reliably as expected and has lots of issues; cloud models routed through CC Switch can be troublesome on advanced tasks — a long-horizon task appeared to get stuck thinking, with the last command repeatedly shown while the thinking view was expanded; possibly a UI or streaming-response issue, but tool calling is not consistently smooth; HTTP 400 errors seen when routing Claude models through cliproxyapi initially looked like a routing/config failure, but were actually caused by an Anthropic-side outage (Anthropic servers down) — Anthropic gave no status-page/notification about it; only found out via X/Twitter; CLIProxyAPI config tuned for Opus 5 reliability: cooldown fully removed (`disable-cooling: true`, `transient-error-cooldown-seconds: -1`) so a transient blip never blacks out the single Claude account; streaming keep-alives enabled and aggressive (`streaming.keepalive-seconds: 10` — repeating heartbeat every 10s for the entire turn, holding the connection open regardless of turn length; `bootstrap-retries: 1` — retries once if stream drops before first byte; `nonstream-keepalive-interval: 15` — backup heartbeat for non-streaming calls) |

### Zcode

| Aspect | Pros | Cons |
|---|---|---|
| UI / UX | feels like a polished Codex alternative with a familiar Codex-inspired layout; very good layout and readability; keyboard shortcuts and model switching are intuitive; terminal integration is neat and smooth | running tasks are difficult to identify because the status ring is too subtle; todo and Git representation is somewhat cumbersome, although still better than Codex; overall polish still needs work |
| Ease of use | easy to use for normal coding work; built-in Telegram integration and QR-code scanning to open Zcode on another device are well implemented and worked reliably | imported Codex sessions did not work, likely because Codex sessions are encrypted or otherwise incompatible, so the user deleted them and started fresh; MCP server configuration import from Codex made a mistake and required manual correction |
| Customizability | offers substantially more customization than Codex; its configurable multi-subagent setup is gold and a feature every harness should have — supports multiple agent groups, arbitrary model selection, and independent reasoning-effort settings per subagent; even Zcode's system-prompt behavior is mostly customizable | |
| Flexibility | models can be switched naturally during work, making workflows such as frontier-model planning followed by cheaper implementation practical | no image-generation output yet, so it is currently primarily a coding tool; image generation from other capable models would make it much more useful as a general-purpose tool |
| Speed / responsiveness | speed is decent enough for normal work; tool calls and terminal interaction feel smooth | switching between multiple long chats is not smooth, with roughly two or three active long chats being the practical limit; some background processes became orphaned and required a restart to clear |
| Resource consumption | CPU and RAM usage is expected for a V8-based application and feels similar to running a browser; (2026-10-01) 30-day usage log (Sep 2–Oct 1, read from Zcode's own SQLite db, `model_usage` table): 15,371 model calls and 2.17B billed tokens (input+output+reasoning), with 2.05B additional tokens served as cache reads and only 16.2M actual output+reasoning generated; ~74% of calls (11,365) ran as subagent calls, burning essentially all of the token volume (zcode-agent alone 7,017 calls / 1.24B tokens) — the main agent mostly orchestrates subagents rather than calling models directly; top burners: Claude Sonnet 5 (564M billed), GPT 5.6 Luna (410M), GPT 5.6 Sol (215M), Claude Opus 5.5 (187M), GLM 5.3 Flash (176M), GPT 6.1 Sol (147M); Sonnet 5.5 (6M) and GPT 6 Sol (28M) also appear in the log but have no card sections yet; (2026-10-01) capture caveat: the current Zcode DB was created by the 0.15.2 upgrade on Aug 28 and its first captured call is Sep 2, so pre-September burn — including the ~300M GLM 5.3 Flash z.ai pool exhaustion the user explicitly remembers — is NOT in these numbers (the old DB was wiped in the upgrade and no backup exists); a pre-wipe Model usage dashboard screenshot showed GLM 5.3 Flash at 300.7M plus gemini-3.7-flash-high, consistent with the August-era usage mix; (2026-10-01) raw token volume is not cost — per-token list prices span two orders of magnitude, and priced at list rates the month's burn ranks: Sonnet 5 ~$1,295, GPT 5.6 Sol ~$954, Opus 4.8 ~$684, Opus 4.6 ~$668, Opus 5 ~$193, GPT 5.6 Luna ~$96, GLM 5.3 Flash ~$33, GPT 5.6 Tera ~$30 (indicative only — subscription plans make actual spend different; newer models missing from the price cache are omitted) | |
| Model support | models behave more intelligently and follow `AGENTS.md` much better; GPT 5.6 Sol is especially impressive through Zcode — very clever, thorough in research, and more appealing than Opus 4.8; browser use and MCP tools work seamlessly across models, unlike Codex where browser use effectively worked only with GPT models; Hindsight calls continue to work more reliably even after long conversations | |
| Other | after two days, Zcode is the user's preferred harness; it avoids overloading models with excessive system-prompt context, and the user prefers it over Codex for OpenAI models; use Zcode instead of Codex for OpenAI models, configurable model/effort routing, reliable browser/MCP tools, and instruction-heavy coding; use Codex when its image-generation output or another specific built-in capability is needed; use Claude Code when Anthropic-native behavior or its mature documentation/agent workflow is specifically preferred | Zcode is primarily a coding tool for now; the first improvement priority is clearer task visibility plus better long-chat and background-process reliability |

---

## Task Verdicts

| Task | Model | Status | Date | Summary |
|---|---|---|---|---|
| Debugging | Claude Sonnet 5 | preferred | 2026-09-03 | Solved the local toolset troubleshooting problem immediately on medium, after GPT 5.6 Sol and GPT-6 Astra failed to diagnose it. |
| Debugging | Claude Opus 5 | care | 2026-09-03 | Strong at root-cause investigation — replicated a cliproxyapi bug from scratch to confirm the fix — but makes more mistakes than Opus 4.8 and is token-hungry. |
| Implement from plan | Claude Sonnet 5 | preferred | 2026-09-03 | The preferred implementer on medium for plans designed by Opus 4.8; that plan-and-implement workflow keeps working out great. |
| Implement from plan | DeepSeek V4 Flash | preferred | 2026-08-21 | Very thorough even when implementing a plan generated by a frontier model, following it through end-to-end. |
| Implement from plan | GPT 5.6 Luna | care | 2026-09-11 | Completed the first-hand implementer test at max effort and got to the point, but the long thinking phase makes output arrive late. |
| Implement from plan | GLM 5.3 Flash | care | 2026-08-30 | Great for implementing things, but frequently makes mistakes when editing files. |
| Planning / architecture | Claude Opus 4.6 | preferred | 2026-08-10 | Plans are very efficient and understandable — straight to the point where Opus 4.8 and Opus 5 overengineer. |
| Planning / architecture | Claude Opus 4.8 | care | 2026-09-11 | Was the planner half of the plan-with-Opus-4.8 / implement-with-Sonnet-5 workflow, but no longer trusted for thinking tasks after repeated refactor mistakes. |
| Planning / architecture | Claude Opus 5 | care | 2026-09-11 | Plans well enough to anchor the plan-with-Opus-5 / implement-with-Luna cheap workflow, but overengineers and is token-hungry. |
| Planning / architecture | GPT 5.6 Tera | care | 2026-09-11 | Planned the LLM skills site build solidly at high reasoning effort, but makes unrequested scope changes without confirmation. |
| Exploratory research | GPT 5.6 Luna | preferred | 2026-09-04 | Preferred for exploratory research when paired with Exa at max effort; genuinely impressive in first-hand use. |
| Exploratory research | Claude Opus 4.6 | care | 2026-08-10 | Can invoke web search through Antigravity, giving it a path to web research; best known for efficient, focused planning. |
| Exploratory research | Claude Opus 4.8 | care | 2026-09-11 | Previously preferred over GPT 5.6 Sol for research, but no longer trusted for thinking tasks. |
| Exploratory research | Claude Opus 5 | care | 2026-09-11 | Consistently does a great job hunting down information and root causes, though reasoning sometimes misses facts and relies on wrong assumptions. |
| Exploratory research | GLM 5.2 | care | 2026-08-10 | Does research very well and fast, admitting when it does not know — but high-thinking mode gets expensive. |
| Cheap implementation | GLM 5.3 Flash | preferred | 2026-10-02 | Now the favorite cheap/quick implementer — insanely fast and does the job well when a larger model plans and GLM only implements; preference is partly powered by z.ai's free-token giveaways. |
| Cheap implementation | DeepSeek V4 Flash | care | 2026-10-02 | The previous favorite when paired with frontier planning; displaced for now only because z.ai's free tokens mean no need to spend own money — V4.1 Flash comparison still planned. |
| Cheap implementation | GPT 5.6 Luna | care | 2026-09-11 | Incredibly cheap and good enough as a cheap implementer at max effort, but slow to produce output. |
| Cheap implementation | Big Pickle | care | 2026-08-10 | Solid fallback for simple coding tasks when Anthropic or OpenAI limits are hit; untested on long-running or complex work. |
| Documentation / writing | Claude Opus 5 | preferred | 2026-09-11 | Markdown documentation output via Claude Code desktop was spot-on, well-formatted, and included a visual diagram unprompted. |
| Documentation / writing | GPT 5.6 Tera | care | 2026-09-11 | Wrote an OLX ad description via Cherry Studio that was bang on — one of the best LLM responses so far — while GPT models in general have been weak for documentation output. |
| Speech to text | Parakeet Unified ENG 0.6B | preferred | 2026-08-10 | Current voice-to-text model of choice with very accurate live streaming transcription, though recognition accuracy has been degrading and needs a custom-vocabulary workaround. |
| Speech to text | Parakeet V3 | care | 2026-08-10 | Fast and reliably accurate, but processes the whole input before returning instead of streaming, so it lost the live-transcription role. |
| Speech to text | Parakeet TDT V2 | care | 2026-08-10 | Testing well with a natural typing style that keeps acronyms lowercase, but it lacks streaming/live transcription. |
| Speech to text | Nemotron Streaming 3.5 | care | 2026-08-10 | Fast streaming transcription that works fine overall, but once transcribed English speech entirely in Hindi and struggles with single words like Tamil names. |
| Content writing | Gemini 3.8 Flash | preferred | 2026-09-12 | Go-to model for Tanglish YouTube scripts at medium effort — Tanglish sentences make more sense than Gemini 3.7 Flash, and it is fast and straight to the point. |
| Complex / important work | Claude Opus 5.5 | preferred | 2026-12-04 | A week of using Opus made it my clear pick for work that needs careful reasoning. I still have to ask it to explain things more simply. |
| UI / web design | Claude Opus 5.5 | preferred | 2026-11-12 | Refactored the portfolio website and this report card site beautifully in single-prompt runs; the user considers it miles ahead of GPT 6.1 Sol, which made an Opus-designed homepage worse when asked to improve it. |
| Visual documents / presentations | Claude Opus 5.5 | preferred | 2026-10-22 | PowerPoint presentations come out really well — visuals need a couple of tweaks to land, but they get there; for visual stuff, definitely a good model. |
| Review / critique | GPT-6 Astra | preferred | 2026-10-01 | Regularly relied on to review every other model's plans and output; immense knowledge that comes close to human intelligence. |
---

## Recommendations

| Task | Model | Harness | Effort | Role | Cautions |
|---|---|---|---|---|---|
| Debugging | Claude Sonnet 5 | Zcode | medium | implementer | Avoid GPT 5.6 Sol and GPT-6 Astra for diagnosis |
| Implement from plan | Claude Sonnet 5 | Zcode | medium | implementer | Hand Opus 4.8 plans to Sonnet 5 to build |
| Planning / architecture | Claude Opus 4.6 | Antigravity | high | planner | Opus 4.8 is no longer trusted for thinking tasks |
| Exploratory research | GPT 5.6 Luna | Zcode | high | explorer | Verify citations; do not use for final documentation |
| Cheap implementation | GLM 5.3 Flash | Zcode | medium | implementer | Preference partly driven by z.ai's free-token giveaways; never let it plan — larger model plans, GLM implements; watch the repo-privacy accusations |
| Documentation / writing | Claude Opus 5 | Claude Code (desktop) | high | writer | GPT models are weak for documentation output |
| Speech to text | Parakeet Unified ENG 0.6B | | | | Recognition accuracy has been degrading; needs a custom-vocabulary workaround |
| Content writing | Gemini 3.8 Flash | | medium | writer | Only tested on Tanglish YouTube script writing so far |
| Complex / important work | Claude Opus 5.5 | | | | Expect to ask for simpler explanations. |
| UI / web design | Claude Opus 5.5 | | high | implementer | Still hallucinates here and there — don't rely on its research and facts |
| Visual documents / presentations | Claude Opus 5.5 | | | | Visuals don't land exactly right on the first attempt — expect a couple of tweak rounds |
| Review / critique | GPT-6 Astra | | high | reviewer | Very token-hungry and a huge model — reserve for reviews, not everyday work |
