# ⚖️ LivingTribunal

> Put your ideas on trial **beyond reasonable doubt**.

LivingTribunal is a [Claude Code](https://claude.com/claude-code) plugin that puts an idea, a proposal, a decision or a finished piece of work on trial before a court of AI agents:

| Role | Model | Job |
|---|---|---|
| 🧑‍⚖️ **Judge** | Opus | Reads the record and the jury's verdict, writes a reasoned judgment and **prioritized improvements** |
| 🗡️ **Prosecutor** | Sonnet | Argues the idea does *not* hold up. Investigates your code and the web, cites evidence |
| 🛡️ **Defense** | Sonnet | Defends the idea, concedes real weaknesses and proposes remedies |
| 👥 **Lay jury** (6 or 12) | Haiku | Citizens from deliberately unrelated trades (ER doctor, accountant, firefighter, plumber, teacher…). They judge only what was said in court, each through their own eyes |
| 📜 **Clerk** | your session | Prepares the case file, empanels the jury, summons the parties, examines the witness, reads out the judgment |
| 🙋 **Witness** | you | The author of the defendant: called to the stand when the lawyers or the jury need facts only you know |

## How a trial runs

```
case file ──▶ prosecution ∥ defense ──▶ witness ──▶ rebuttals ∥ ──▶ 6/12 jurors ∥ ──▶ judge ──▶ judgment
              (Sonnet ×2)              (you)       (Sonnet ×2)      (Haiku ×N)  │      (Opus)
                                                                      ▲          │
                                                                      └─ reopened hearing (you, at most once)
```

1. **Case file** — the clerk describes the defendant neutrally and frames the charge: *"it is not sound as it stands"*.
2. **Statements** — prosecution and defense work in parallel, then rebut each other.
3. **Witness stand** — between statements and rebuttals, the lawyers may call **you** to testify: a few questions of fact they could not answer from the record ("what budget do you have?", "who is going to maintain this?"). Your answers go on the record and both sides use them in their rebuttals. If nobody has questions, you are not called.
4. **Deliberation** — each juror votes `GUILTY` / `NOT GUILTY` with a certainty level, reasoning, the doubt they are left with and one piece of advice from their trade.
5. **Reopened hearing** — if the jury ends up close to doubt (one vote from the threshold, or low certainty) and their doubts are facts you could clear up, the court calls you back once and the jurors vote again. It happens at most once.
6. **Judgment** — a **2/3** majority is needed to overturn the presumption. The judge cannot overturn the jury (only dissent in a note), but always writes improvement orders: even an acquitted idea comes out better.

### Possible dispositions
`ACQUITTED` · `ACQUITTED WITH RESERVATION` · `CONVICTED WITH RESERVATION` · `CONVICTED`
("with reservation" = the margin was one vote, or the jury was unsure).

### The witness stand
- **On by default.** The trial pauses while it waits for your answers; answer briefly, skip any question, or reply "no testimony" to go on without.
- **Off** with `--no-witness`, or by saying so ("without witness", "don't ask me anything"): the trial runs start to finish without stopping.
- **Never in `--quick`** trials.
- You are an **interested party**: the lawyers may point out vague or convenient answers, and the jurors weigh your testimony accordingly. Questions are about facts, never about why your idea is good.

### Standard of judgment
- **standard** (default) — the idea is presumed sound; to convict it, the prosecution must convince 2/3 of the jury beyond reasonable doubt.
- **`--strict`** — the burden is reversed: the idea must prove its worth. Use it for costly or irreversible decisions.

## Install

In Claude Code:

```
/plugin marketplace add AleMeritano/LivingTribunal
/plugin install living-tribunal@living-tribunal
```

Restart the session afterwards so the skill and agents are loaded.

## Use

```
/living-tribunal:tribunal Quit my job to open a Ligurian street-food truck in Milan
/living-tribunal:tribunal PR #42 --jury 12
/living-tribunal:tribunal the refactoring we just did --quick
/living-tribunal:tribunal docs/db-migration-proposal.md --strict
/living-tribunal:tribunal the pricing page redesign --no-witness
```

Or in plain words: *"put this idea on trial"*. The trial runs in the language you write in.

| Option | Italian alias | Effect |
|---|---|---|
| `--jury 6\|12` | `--giuria` | Number of jurors (default 6) |
| `--strict` | `--severo` | Burden of proof on the defendant |
| `--quick` | `--rapido` | No rebuttals and no witness: a single round of statements |
| `--no-witness` | `--senza-testimone` | You are never called to testify; the trial runs without pauses |

The full record goes to `.tribunal/<date>-<case>/` in your working directory (case file, statements, rebuttals, every juror's record, judgment). Add `.tribunal/` to your `.gitignore` if you don't want to version it.

**Appeal**: after applying the orders, ask for an appeal — a new trial opens in `<case>-appeal-<n>` and takes the previous judgment into account:

```
/living-tribunal:tribunal appeal: I applied orders 1-3, retry the case
```

## What it costs

Estimates for a typical trial (a 1-2 page idea or an average PR), at API list prices (Opus $4/$20, Sonnet $2/$10, Haiku $0.10/$0.50 per million input/output tokens). Most of the input is re-read context that caching discounts, so the real figure is usually lower.

| Item | Tokens (approx.) | List cost |
|---|---|---|
| Prosecution + defense, with rebuttals (Sonnet) | ~380k in / 16k out | ~$0.90 |
| 6 jurors (Haiku) | ~300k in / 6k out | ~$0.03 |
| 12 jurors (Haiku) | ~600k in / 12k out | ~$0.06 |
| Judge (Opus) | ~250k in / 5k out | ~$1.10 |
| Clerk (main session, if Opus) | ~50k in / 4k out | ~$0.30 |
| **Total** | | **~$1–2.40** |

- **The jury is almost free**: Haiku costs 1/20 of Sonnet, so going from 6 to 12 jurors adds a few cents.
- Most of the cost is the **judge and the lawyers**. `--quick` cuts about 20-25%.
- The **witness stand** costs almost nothing: your answers are a few hundred tokens of extra reading. A reopened hearing re-runs only the jury (Haiku), so a few cents.
- On a Pro/Max plan you don't pay per token but draw from your usage limit: roughly what 15-30 minutes of coding with Opus uses. Exact limits are not public; check your actual usage after your first trial.

## Similar projects

The courtroom format for testing ideas has occurred to more than one person. If LivingTribunal isn't what you need, have a look at [**court-skill**](https://github.com/alexyc9381/court-skill) by Alex Chen — a jury of 12 Claudes with a prosecutor, a defense and a judge; Python bookkeeping and tests.

What LivingTribunal focuses on:
- **One model per role** — Opus only where judgment matters, Haiku for the jury, to keep usage down.
- **Burden of proof** — a 2/3 rule, a `--strict` mode that reverses it, and "with reservation" verdicts when the doubt came close.
- **Improvements every time** — orders ranked by impact and effort, whether the idea is convicted or acquitted, plus grounds and a flow for appeal.
- **You on the witness stand** — the lawyers and the jury can ask you for the facts the record is missing, instead of guessing.
- **Lawyers who investigate** — they read your repository and the web and cite sources, so it works for judging finished work, not just ideas.
- **Jurors deliberately far from the subject**, drawn from a pool of 28 trades.

## Structure

```
.claude-plugin/
  plugin.json            plugin manifest
  marketplace.json       lets Claude Code install it from GitHub
agents/
  tribunal-judge.md      Opus
  tribunal-prosecutor.md Sonnet
  tribunal-defender.md   Sonnet
  tribunal-juror.md      Haiku
skills/tribunal/
  SKILL.md               the procedure (the clerk)
  references/jurors.md   pool of 28 jurors to draw from
```

To add jurors, edit `skills/tribunal/references/jurors.md`.

## Contributing

Issues with ideas and bug reports are welcome. This is a personal project, so pull requests may not be merged.

## License

MIT

---

### Italiano

LivingTribunal mette sotto processo un'idea, una proposta o un lavoro fatto: giudice Opus, accusa e difesa Sonnet, giuria popolare di 6 o 12 giurati Haiku con mestieri lontani dal tema. Servono i 2/3 della giuria per ribaltare la presunzione ("oltre ogni ragionevole dubbio"); il giudice scrive sempre una sentenza motivata e le prescrizioni di miglioramento. Il processo si svolge nella lingua in cui scrivi; le opzioni `--giuria`, `--severo`, `--rapido` e `--senza-testimone` funzionano come `--jury`, `--strict`, `--quick` e `--no-witness`. Di default gli avvocati possono chiamarti al banco dei testimoni per farti domande di fatto, e la giuria può riaprire l'udienza una volta se resta nel dubbio; con `--senza-testimone` (o `--rapido`) il processo va avanti senza fermarsi.
