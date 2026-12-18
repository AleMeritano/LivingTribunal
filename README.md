<p align="center"><img src="logo.png" alt="LivingTribunal logo" width="128"></p>

# ⚖️ LivingTribunal

> Put your ideas on trial **beyond reasonable doubt**.

LivingTribunal is a [Claude Code](https://claude.com/claude-code) plugin that puts an idea, a proposal, a decision or a finished piece of work on trial before a court of AI agents:

| Role | Model | Job |
|---|---|---|
| 🧑‍⚖️ **Judge** | Opus | Reads the record and the jury's verdict, writes a reasoned judgment and **prioritized improvements** |
| 🗡️ **Prosecutor** | Sonnet | Argues the idea does *not* hold up. Investigates your code and the web, cites evidence |
| 🛡️ **Defense** | Sonnet | Defends the idea, concedes real weaknesses and proposes remedies |
| 👥 **Jury** (6 or 12) | Haiku | By default citizens from deliberately unrelated trades (ER doctor, accountant, firefighter, plumber, teacher…); with `--expert`, professionals from the field of the case. They judge only what was said in court, each through their own eyes |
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
4. **Deliberation** — each juror votes `GUILTY` / `NOT GUILTY` with a certainty level, reasoning, the doubt they are left with, one piece of advice from their trade and, if they have one, a question for you.
5. **Reopened hearing** — if the jurors' doubts are facts you could clear up (including what you intend to do: when, how, with whom) and they matter — the vote is close, a juror's certainty is 3 or less, or two or more jurors ask the same thing — the court calls you back once and the jurors vote again. A unanimous verdict with reservations can be reopened too. It happens at most once.
6. **Judgment** — a **2/3** majority is needed to overturn the presumption. The judge cannot overturn the jury (only dissent in a note), but always writes improvement orders: even an acquitted idea comes out better.

### Possible dispositions
`ACQUITTED` · `ACQUITTED WITH RESERVATION` · `CONVICTED WITH RESERVATION` · `CONVICTED`
("with reservation" = the margin was one vote, or the jury was unsure).

### The witness stand
- **On by default.** The trial pauses while it waits for your answers; answer briefly, skip any question, or reply "no testimony" to go on without.
- **Off** with `--no-witness`, or by saying so ("without witness", "don't ask me anything"): the trial runs start to finish without stopping.
- **Never in `--quick`** trials.
- You are an **interested party**: the lawyers may point out vague or convenient answers, and the jurors weigh your testimony accordingly. Questions are about facts, never about why your idea is good.

### Lay jury or expert panel
- **Lay** (default) — jurors from trades far from the subject. Good for ideas and decisions where common sense, risk and the people affected matter most.
- **`--expert [field]`** — every juror works in the field of the case or right next to it, from a different seat: for a software choice a backend engineer, an architect, a CS teacher, an SRE…; for the look of a website a UI designer, a UX researcher, an art director, a marketing manager… The field is inferred if you leave it out, and the pool has example panels for software, visual/web design and marketing/business (any other field is built the same way). Expert jurors may open the exhibits to check a claim, and the lawyers argue at a technical level. Asking in plain words works too: *"with a technical jury"*.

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
/living-tribunal:tribunal moving the API from REST to tRPC --expert
/living-tribunal:tribunal the Japanese water-path design of my site --expert design --jury 12
```

Or in plain words: *"put this idea on trial"*. The trial runs in the language you write in.

| Option | Italian alias | Effect |
|---|---|---|
| `--jury 6\|12` | `--giuria` | Number of jurors (default 12; 6 with `--quick`) |
| `--expert [field]` | `--esperti` | Expert panel from the field of the case instead of a lay jury |
| `--strict` | `--severo` | Burden of proof on the defendant |
| `--quick` | `--rapido` | No rebuttals, no witness, 6 jurors: a single round of statements |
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

- **The jury is almost free**: Haiku costs 1/20 of Sonnet, so the default of 12 jurors costs only a few cents more than the 6 of a quick trial.
- Most of the cost is the **judge and the lawyers**. `--quick` cuts about 20-25%.
- The **witness stand** costs almost nothing: your answers are a few hundred tokens of extra reading. A reopened hearing re-runs only the jury (Haiku), so a few cents.
- On a Pro/Max plan you don't pay per token but draw from your usage limit: roughly what 15-30 minutes of coding with Opus uses. Exact limits are not public; check your actual usage after your first trial.

## What it runs, reads and sends

LivingTribunal is made only of instructions (Markdown): it ships no scripts, no MCP servers, no hooks and no binaries, and it does not change any setting.
- **Writes** the record of each trial to `.tribunal/<date>-<case>/` in your working directory, and nothing else.
- **Reads** the files you put on trial (the prosecutor and the defense read and search the paths in the case file; expert jurors may open them too). Jurors and the judge otherwise read only the trial folder.
- **Web**: the prosecutor and the defense may run web searches and fetch pages (at most about 10 lookups each) to find precedents and data, and cite the URLs. What they send is the search query, derived from the case.
- **Models**: every role runs as a Claude subagent in your own session (Opus, Sonnet, Haiku), under your account and its usual data terms. Nothing is sent to any other service.
- **You** are asked questions only on the witness stand, and can always decline.

## Similar projects

The courtroom format for testing ideas has occurred to more than one person. If LivingTribunal isn't what you need, have a look at [**court-skill**](https://github.com/alexyc9381/court-skill) by Alex Chen — a jury of 12 Claudes with a prosecutor, a defense and a judge; Python bookkeeping and tests.

What LivingTribunal focuses on:
- **One model per role** — Opus only where judgment matters, Haiku for the jury, to keep usage down.
- **Burden of proof** — a 2/3 rule, a `--strict` mode that reverses it, and "with reservation" verdicts when the doubt came close.
- **Improvements every time** — orders ranked by impact and effort, whether the idea is convicted or acquitted, plus grounds and a flow for appeal.
- **You on the witness stand** — the lawyers and the jury can ask you for the facts the record is missing, instead of guessing.
- **Lawyers who investigate** — they read your repository and the web and cite sources, so it works for judging finished work, not just ideas.
- **Jurors deliberately far from the subject**, drawn from a pool of 28 trades — or, with `--expert`, a panel of professionals from the field.

## Structure

```
.claude-plugin/
  plugin.json            plugin manifest
  marketplace.json       lets Claude Code install it from GitHub
logo.svg, logo.png       plugin icon (cosmic scales)
agents/
  tribunal-judge.md      Opus
  tribunal-prosecutor.md Sonnet
  tribunal-defender.md   Sonnet
  tribunal-juror.md      Haiku
skills/tribunal/
  SKILL.md               the procedure (the clerk)
  references/jurors.md   pool of 28 lay jurors + example expert panels
```

To add jurors, edit `skills/tribunal/references/jurors.md`.

## Contributing

Issues with ideas and bug reports are welcome. This is a personal project, so pull requests may not be merged.

## License

MIT

## About the name

The name is a tribute to the Living Tribunal, the cosmic judge of Marvel Comics. LivingTribunal is an independent open-source project: it is not affiliated with, endorsed or sponsored by Marvel or The Walt Disney Company. "Living Tribunal" and all related characters are the property of their respective owners. The logo is an original drawing and does not depict the character.

---

### Italiano

LivingTribunal mette sotto processo un'idea, una proposta o un lavoro fatto: giudice Opus, accusa e difesa Sonnet, giuria di 12 giurati Haiku (6 nel rito breve `--rapido`): di default cittadini con mestieri lontani dal tema, oppure con `--esperti` professionisti del settore (sviluppatori per una scelta software, designer e marketing per l'estetica di un sito). Servono i 2/3 della giuria per ribaltare la presunzione ("oltre ogni ragionevole dubbio"); il giudice scrive sempre una sentenza motivata e le prescrizioni di miglioramento. Il processo si svolge nella lingua in cui scrivi; le opzioni `--giuria`, `--esperti`, `--severo`, `--rapido` e `--senza-testimone` funzionano come `--jury`, `--expert`, `--strict`, `--quick` e `--no-witness`. Di default gli avvocati possono chiamarti al banco dei testimoni per farti domande di fatto, e la giuria può riaprire l'udienza una volta quando ha dubbi che solo tu puoi chiarire (anche sulle tue intenzioni), persino con un verdetto unanime; con `--senza-testimone` (o `--rapido`) il processo va avanti senza fermarsi.

Il nome è un omaggio al Living Tribunal, il giudice cosmico dei fumetti Marvel; LivingTribunal è un progetto indipendente, non affiliato né approvato da Marvel o da The Walt Disney Company.
