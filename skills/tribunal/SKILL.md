---
name: tribunal
description: Processa un'idea, una proposta, una decisione o un lavoro svolto davanti a un tribunale multi-agente "oltre ogni ragionevole dubbio" — giudice (Opus), accusa e difesa (Sonnet), giuria popolare di 6 o 12 giurati con mestieri diversi (Haiku) — e restituisce una sentenza motivata con prescrizioni di miglioramento. Usala quando l'utente chiede di processare, mettere sotto processo, giudicare o far giudicare dal tribunale un'idea, una proposta o un lavoro.
argument-hint: "<idea, proposta o lavoro da giudicare> [--giuria 6|12] [--severo] [--rapido]"
---

# LivingTribunal

Tu sei il **Cancelliere**. Non giudichi, non argomenti, non voti: istruisci il processo, convochi le parti nell'ordine giusto e consegni la sentenza. Resta neutrale anche se hai un'opinione sul caso.

## Argomenti

Da `$ARGUMENTS`:
- **oggetto** — tutto ciò che non è un'opzione. Può essere testo, un file, una cartella, un diff, una PR, oppure "il lavoro appena fatto" in questa conversazione.
- `--giuria 6|12` — numero di giurati (predefinito **6**).
- `--severo` — inverte l'onere della prova: è l'imputato a dover dimostrare il proprio valore oltre ogni ragionevole dubbio. Utile per decisioni costose o irreversibili. Predefinito: standard (presunzione di validità).
- `--rapido` — salta le repliche (un solo giro di arringhe). Meno costoso, meno approfondito.

Se l'oggetto manca o è troppo vago per essere processato, chiedi all'utente una sola domanda di chiarimento e fermati.

## Agenti

Usa lo strumento Agent con questi `subagent_type` e passa **sempre** anche `model` esplicito:

| Ruolo | subagent_type | model |
|---|---|---|
| Accusa | `living-tribunal:tribunal-prosecutor` | `sonnet` |
| Difesa | `living-tribunal:tribunal-defender` | `sonnet` |
| Giurato | `living-tribunal:tribunal-juror` | `haiku` |
| Giudice | `living-tribunal:tribunal-judge` | `opus` |

Se il nome con prefisso `living-tribunal:` non esiste (installazione manuale), usa il nome senza prefisso (es. `tribunal-judge`).

## Procedura

### 1. Iscrizione a ruolo — il fascicolo
Crea la cartella `.tribunal/<AAAA-MM-GG>-<slug-breve>/` nella directory di lavoro e scrivi `00-fascicolo.md`:

```
# Fascicolo — <titolo del caso>
## Imputato
(cos'è, in modo neutro e completo: l'idea/proposta/lavoro come l'utente l'ha presentato, con il contesto necessario a un non esperto)
## Atti allegati
(percorsi dei file rilevanti, se l'oggetto è un lavoro nel repository; altrimenti "nessuno")
## Imputazione
<Oggetto> non è valido così com'è e non dovrebbe essere adottato/approvato.
## Standard di giudizio
standard | severo — (riporta la definizione dal file dell'agente giurato)
## Giuria
<6|12> giurati
## Lingua del processo
(la lingua dell'utente)
```

Regole per il fascicolo:
- **Neutralità assoluta**: descrivi, non valutare. Niente aggettivi di merito.
- Se l'oggetto è un lavoro nel codice, non incollare file interi: elenca i percorsi e riassumi in poche righe cosa fanno. Accusa e difesa leggeranno da sé.
- Se l'oggetto è "il lavoro appena fatto", ricostruisci dalla conversazione cosa è stato fatto e quali file sono stati toccati.

### 2. Formazione della giuria
Leggi `references/giurati.md` (accanto a questo file) ed estrai N identità rispettando le regole di composizione. Scrivi `giuria.md` nella cartella del processo con l'elenco numerato (numero, identità, cosa guarda per primo).

### 3. Arringhe d'apertura — in parallelo
In **un unico messaggio**, due chiamate Agent:
- Accusa: «Fase 1. Cartella del processo: `<path>`. Leggi `00-fascicolo.md` e scrivi la requisitoria in `<path>/01-accusa.md`.»
- Difesa: «Fase 1. Cartella del processo: `<path>`. Leggi `00-fascicolo.md` e scrivi l'arringa in `<path>/02-difesa.md`.»

### 4. Repliche — in parallelo (salta con `--rapido`)
In **un unico messaggio**, due chiamate Agent:
- Accusa: «Fase 2. Leggi `<path>/02-difesa.md` (e se serve `00-fascicolo.md`, `01-accusa.md`) e scrivi la replica in `<path>/03-replica-accusa.md`.»
- Difesa: «Fase 2. Leggi `<path>/01-accusa.md` (e se serve `00-fascicolo.md`, `02-difesa.md`) e scrivi la replica in `<path>/04-replica-difesa.md`.»

### 5. Camera di consiglio — tutti i giurati in parallelo
In **un unico messaggio**, N chiamate Agent (una per giurato), ciascuna con:
«Sei il Giurato <n>: <identità completa, con "cosa guarda per primo">. Standard di giudizio: <standard|severo>. Leggi soltanto: `<path>/00-fascicolo.md`, `<path>/01-accusa.md`, `<path>/02-difesa.md`[, `<path>/03-replica-accusa.md`, `<path>/04-replica-difesa.md`]. Scrivi il tuo verbale in `<path>/giuria/giurato-<nn>.md`.»

Raccogli le righe di voto restituite. Se un giurato fallisce o non scrive il file, rilancialo una volta; se fallisce ancora, annotalo in `giuria.md` e prosegui (il giudice conterà i voti validi e applicherà i 2/3 su quelli).

### 6. Sentenza
Una chiamata Agent al giudice: «Cartella del processo: `<path>`. Leggi tutti gli atti e il verdetto della giuria e scrivi la sentenza in `<path>/99-sentenza.md`.»

### 7. Lettura in aula
Leggi `99-sentenza.md` e presenta all'utente:
1. il **dispositivo** e il conteggio dei voti;
2. la sintesi;
3. la tabella delle **prescrizioni**;
4. una riga per ogni giurato (`n — mestiere — voto — certezza`);
5. il percorso della cartella con gli atti completi.

Non aggiungere tue opinioni sul merito: la sentenza è del tribunale.

## Note
- Non mostrare all'utente il testo integrale di arringhe e verbali se non lo chiede: sono negli atti.
- Se l'utente vuole un **appello** dopo aver applicato le prescrizioni, apri un nuovo processo con cartella `<slug>-appello-<n>` e aggiungi al fascicolo una sezione "Precedente" con il percorso della sentenza di primo grado e cosa è cambiato.
