# ⚖️ LivingTribunal

> Processa le tue idee **oltre ogni ragionevole dubbio**.

LivingTribunal è un plugin per [Claude Code](https://claude.com/claude-code) che mette sotto processo un'idea, una proposta, una decisione o un lavoro già fatto, davanti a un tribunale di agenti AI:

| Ruolo | Modello | Compito |
|---|---|---|
| 🧑‍⚖️ **Giudice** | Opus | Legge gli atti e il verdetto della giuria, scrive la sentenza motivata e le **prescrizioni di miglioramento** |
| 🗡️ **Pubblico Ministero** | Sonnet | Sostiene che l'idea *non* regge. Indaga nel codice e sul web, porta prove |
| 🛡️ **Difensore** | Sonnet | Difende l'idea, ammette i punti deboli e propone rimedi |
| 👥 **Giuria popolare** (6 o 12) | Haiku | Cittadini con mestieri lontanissimi (medica, ragioniere, vigile del fuoco, idraulico, maestra…). Giudicano solo ciò che è stato detto in aula, ognuno con il suo sguardo |
| 📜 **Cancelliere** | la tua sessione | Istruisce il fascicolo, sorteggia la giuria, convoca le parti, legge la sentenza |

## Come si svolge un processo

```
fascicolo ──▶ accusa ∥ difesa ──▶ repliche ∥ ──▶ 6/12 giurati ∥ ──▶ giudice ──▶ sentenza
             (Sonnet ×2)        (Sonnet ×2)      (Haiku ×N)        (Opus)
```

1. **Fascicolo** — il cancelliere descrive l'imputato in modo neutro e formula l'imputazione: *"non è valido così com'è"*.
2. **Arringhe** — accusa e difesa lavorano in parallelo, poi si replicano a vicenda.
3. **Camera di consiglio** — ogni giurato vota `COLPEVOLE` / `NON COLPEVOLE` con un grado di certezza, una motivazione, il dubbio che gli resta e un consiglio dal proprio mestiere.
4. **Sentenza** — serve una maggioranza di **2/3** per vincere contro la presunzione. Il giudice non può ribaltare la giuria (può solo dissentire in una nota), ma scrive sempre le prescrizioni: anche un'idea assolta esce migliorata.

### Dispositivi possibili
`ASSOLTO` · `ASSOLTO CON RISERVA` · `CONDANNATO CON RISERVA` · `CONDANNATO`
("con riserva" = il margine è stato di un voto o la giuria era poco sicura).

### Standard di giudizio
- **standard** (predefinito) — l'idea è presunta valida; per condannarla l'accusa deve convincere 2/3 della giuria oltre ogni ragionevole dubbio.
- **`--severo`** — onere invertito: è l'idea a dover dimostrare il proprio valore. Usalo per decisioni costose o irreversibili.

## Installazione

Dal terminale:

```bash
claude plugin marketplace add AleMeritano/LivingTribunal
claude plugin install living-tribunal@living-tribunal
```

Oppure dentro Claude Code: `/plugin marketplace add AleMeritano/LivingTribunal`, poi `/plugin install living-tribunal@living-tribunal`.

Per provarlo in locale prima di pubblicarlo, usa il percorso della cartella al posto di `<user>/LivingTribunal`.

## Uso

```
/living-tribunal:tribunal Voglio lasciare il lavoro per aprire un food truck di cucina ligure a Milano
/living-tribunal:tribunal la PR #42 --giuria 12
/living-tribunal:tribunal il refactoring che abbiamo appena fatto --rapido
/living-tribunal:tribunal docs/proposta-migrazione-db.md --severo
```

Oppure in linguaggio naturale: *"metti sotto processo questa idea"*.

| Opzione | Effetto |
|---|---|
| `--giuria 6\|12` | Numero di giurati (predefinito 6) |
| `--severo` | Onere della prova sull'imputato |
| `--rapido` | Niente repliche: un giro di arringhe solo |

Gli atti completi finiscono in `.tribunal/<data>-<caso>/` nella cartella di lavoro (fascicolo, arringhe, repliche, verbale di ogni giurato, sentenza). Aggiungi `.tribunal/` al tuo `.gitignore` se non vuoi versionarli.

**Appello**: dopo aver applicato le prescrizioni chiedi un appello — si apre un nuovo processo che tiene conto della sentenza precedente.

## Quanto costa

Stime per un processo tipico (idea di 1-2 pagine o una PR media), sui prezzi API di listino (Opus $4/$20, Sonnet $2/$10, Haiku $0.10/$0.50 per milione di token in/out). Gran parte dell'input sono riletture del contesto che la cache abbatte, quindi la cifra reale è di solito più bassa.

| Voce | Token (circa) | Costo di listino |
|---|---|---|
| Accusa + difesa, con repliche (Sonnet) | ~380k in / 16k out | ~$0.90 |
| 6 giurati (Haiku) | ~300k in / 6k out | ~$0.03 |
| 12 giurati (Haiku) | ~600k in / 12k out | ~$0.06 |
| Giudice (Opus) | ~250k in / 5k out | ~$1.10 |
| Cancelliere (sessione principale, se Opus) | ~50k in / 4k out | ~$0.30 |
| **Totale** | | **~$1–2.4** |

- **La giuria costa quasi niente**: Haiku costa 1/20 di Sonnet, quindi passare da 6 a 12 giurati aggiunge pochi centesimi.
- Il grosso della spesa sono **giudice e avvocati**. `--rapido` taglia circa il 20-25%.
- Con un abbonamento Pro/Max non paghi a token ma consumi dalla soglia di utilizzo: un processo pesa più o meno come una sessione di coding di 15-30 minuti con Opus. Le soglie esatte non sono pubbliche: dopo il primo processo controlla il consumo reale.

## Struttura

```
.claude-plugin/
  plugin.json            manifesto del plugin
  marketplace.json       permette l'installazione da GitHub
agents/
  tribunal-judge.md      Opus
  tribunal-prosecutor.md Sonnet
  tribunal-defender.md   Sonnet
  tribunal-juror.md      Haiku
skills/tribunal/
  SKILL.md               la procedura (il cancelliere)
  references/giurati.md  albo di 28 giurati da cui si sorteggia
```

Per aggiungere giurati, modifica `skills/tribunal/references/giurati.md`.

## Licenza

MIT

---

### English

LivingTribunal is a Claude Code plugin that puts an idea, proposal or finished piece of work on trial: an Opus judge, a Sonnet prosecutor and defender, and a jury of 6 or 12 Haiku jurors with deliberately unrelated professions. A 2/3 jury majority is needed to overturn the presumption ("beyond reasonable doubt"); the judge writes a reasoned verdict plus prioritized improvements either way. Prompts and output are in Italian by default, and the trial runs in the language of the case.
