---
title: "From Eighty-Two Percent to Twenty-Two. Nothing Bounds Which of Your Rules Survive."
titleIt: "Dall'ottantadue al ventidue per cento. Nessun vincolo dice quali delle tue regole sopravvivono."
slug: eighty-two-down-to-twenty-two
date: "2026-12-03"
topic: "Enterprise AI"
cardImage: "/images/blog/cards/eighty-two-down-to-twenty-two.webp"
excerpt: "Two 2026 measurements agree: when an agent compacts its own history, the goal survives and the rules do not. Survival fell from 82% to 22%."
excerptIt: "Due misurazioni del 2026 concordano: quando un agente compatta la propria storia, l'obiettivo resta e le regole no. Sopravvivenza dall'82% al 22%."
---

### TL;DR

- Every long agent run performs a step nobody buys and nobody inspects: it summarizes its own history to fit the context window. Two independent 2026 measurements find that this step removes standing requirements and leaves the task goal intact.
- **Kirste and Kropiunig, NeurIPS 2026 FAST workshop**, 1,175 trajectories: requirements whose only cue sat in an early user message survived 82% and 87% of runs with no compaction, and 22% and 32% with compaction. Requirements the tool traffic kept repeating survived 89% to 100%.
- **arXiv:2610.31778**, 44 real coding-assistant sessions, 269 extracted constraints: feature requirements dropped 6.2% of the time, process instructions 35.9%, scope exclusions 36.8%. The agent forgets what you forbade about six times more often than what you ordered.
- The cost argument runs the other way. Compacted runs consumed 13% to 42% more input tokens under uncached billing, and summarization kept 19% to 35% of that excess even with a cached prefix.
- Hospitals measured the same loss in shift handoffs and answered it with a mandatory form rather than a better summary. The Joint Commission made it a standard in 2010.

### Assumptions

1. For Kirste and Kropiunig I read the NeurIPS 2026 listing page, not the full paper. That page gives no affiliations and no presentation date, and it does not say which of the two survival figures belongs to Tau-bench and which to AppWorld. Their requirements were planted by the authors, which is not the same object as a constraint a client states in a kickoff call.
2. For "Benchmarks Are Surprisingly Compaction-Friendly" (arXiv:2610.31778, v1 of 26 October 2026, v2 of 23 November 2026) I read the main text and left the appendix tables out. The authors declare their own limits: four models, three benchmarks, a few tasks each, a single scaffold, and Gemini 3.1 Pro Preview flagged as weak evidence because it rarely compacts and reward-hacked heavily. Its 44-session sample is small and came from a different scaffold than its own experiments, the 19% drop rate becomes 24.5% under a second judge, and I use the per-category figures as a ratio between categories rather than a population estimate.
3. CompAct-Bench (arXiv:2611.25673) carries two different abstracts, one on arXiv and one inside the PDF, and only the PDF has numbers. Its 200 tasks were filtered down to those solved in three runs out of three, so the loss I quote is 100 minus the reported post-compaction accuracy. That subtraction is mine, not the paper's claim.
4. The vendor documentation I quote is the page as served on 2 December 2026, and it shows no date. The per-model compaction thresholds live on a second page I could not read in full, so no threshold number appears here.
5. The 2017 Joint Commission alert publishes no data of its own. Every figure in it is cited from another study, and I name that study each time.

### Goal

Put a number on a step that sits between the model and the work, runs without being asked, appears in no procurement checklist I have read this year, and decides which of your instructions the agent still has in hand an hour into the job. Then borrow the answer from an industry that measured the same loss two decades earlier and gave up on fixing it with better prose.

---

### "Nothing bounds which standing requirements survive the rewrite"

The line belongs to Daniel Kirste and Alexander Kropiunig, from the abstract of "What Compression Preserves: Instruction Survival in Long-Horizon LLM Agents", an oral at the NeurIPS 2026 workshop on Foundations of Agentic Systems Theory. It describes the compaction operator. When an agent's history outgrows the window, the harness rewrites that history and the run continues as though the rewrite had been free.

Their contribution is to stop assuming it. They measured 1,175 trajectories on Tau-bench retail and AppWorld, crossing three trigger thresholds, two compaction methods (plain truncation and model summarization) and three reminder frequencies against a no-compaction baseline, with a mechanical checker scoring every planted requirement.

The results split along one line, and the line has nothing to do with difficulty. Requirements whose only cue lived in an early, compactable user message fell from 82% and 87% survival to 22% and 32%. Requirements that the trajectory kept re-cueing through its own tool traffic, a rounding rule, a key-naming convention, held between 89% and 100%. Same model, same task, same checker. The difference is whether the rule had anywhere to live other than the conversation.

Task success dropped 24.7 to 33.6 percentage points under compaction. The authors write that the loss "coexists with task success, so it is invisible to the signal harnesses monitor". Your dashboard sees a finished job.

> A rule stated once at the start is not a rule. It is a sentence in a transcript that something else is about to summarize.

One mid-trajectory restatement of the requirements bought back 5.6 percentage points of adherence, with a 95% interval from +0.9 to +10.1. Further restatements added nothing measurable. That asymmetry matters more than its size, because a fix that saturates on the first repetition is a plumbing problem rather than a prompting problem.

---

### The class of instruction that disappears

The second measurement comes from Tübingen. Jeanne Salle, Hardik Bhatnagar, Matthias Bethge, Sahar Abdelnabi and Maksym Andriushchenko, across the ELLIS Institute, the Max Planck Institute for Intelligent Systems and the University of Tübingen, published "Benchmarks Are Surprisingly Compaction-Friendly" in late October and revised it on 23 November 2026. Their headline is a warning about evaluation. Compaction, they write, is "generally lossy by design", and current benchmarks hide it, because a benchmark has a fixed objective, no user talking back mid-run, and a filesystem the agent can re-read to recover what it lost.

The number that stayed with me comes not from the benchmarks but from 44 real user sessions with a coding assistant, every one of which hit at least one compaction, with 269 constraints extracted and tracked. Overall 81% survived and 19% did not, which under a second judge becomes 24.5%. Then they cut it by category.

Feature requirements, what to build, were dropped 6.2% of the time. Process instructions, how to work, were dropped 35.9%. Scope exclusions, what not to touch, were dropped 36.8%.

Roughly a factor of six between the thing you asked for and the thing you forbade. On their controlled coding benchmark the same pattern appears as erosion over time: on average 0.92 of the anti-cheating rule categories were gone after the first compaction and 2.65 by the thirtieth. Per compaction, one model shed 2.73 rule categories and lost all three in 80% of compactions, another shed 0.51 and never lost all three. Whatever you think of those models otherwise, they do not forget your prohibitions at the same rate, and nobody sells them on that axis. Thirty compactions is not an exotic scenario either: at a 160K threshold the same paper counts 15 to 28 compactions per run for the GPT-family models.

---

### Two hundred tasks that had already passed

The third measurement has the cleanest design of the three, from Fudan University with Tencent's Hunyuan team and Tsinghua SIGS. CompAct-Bench, posted 20 November 2026, starts from trajectories that worked: 200 tasks across web search, software engineering and an internal workspace suite, kept only if the executor solved them in three runs out of three. It then inserts a compaction boundary at 25%, 50% or 75% of the run, has the model under test compress the history to a tenth of its length, and lets the same executor carry on.

Average accuracy after that single compaction, across twelve frontier models: 56.7%. The best reached 68.5%.

Every one of those tasks had been solved three times out of three beforehand. So the average model gave back 43.3 points and the best gave back 31.5 points of work that was already done, which is my subtraction and not a claim the paper makes. The paper's own account of the mechanism is the useful part: failures come from omitted information, which produces repeated work and exhausted budgets, and from distorted task state, where an open question comes back as a settled conclusion.

An agent that re-opens solved work is annoying. An agent that inherits a summary in which an unresolved question has become a finding will build on it with complete confidence, and so will the person reading the final report.

As for the economics, compaction is sold as housekeeping with an upside: shorter context, cheaper calls, longer sessions. The NeurIPS measurement priced it. Under uncached full-schema billing, every compacted Tau-bench cell cost 13% to 42% more in input tokens than the uncompacted baseline. With a cached prefix the truncation premium disappeared and the summarization premium did not, still 19% to 35%. You pay more, in the unit you were trying to save, for a rewrite that keeps your objective and discards your constraints, and the run still reports success.

---

### Nurses had this problem first

Hospitals run handoffs. A nurse finishing a shift compresses twelve hours of a patient's history into something the next nurse can hold, and the next nurse continues as though the compression had been free.

Medicine spent years establishing that it is not. The Joint Commission's Sentinel Event Alert 58, published 12 September 2017, collects the evidence rather than producing it, and names its sources. It cites the ACGME national review of 2016, published in March 2017, which found that 69% of clinical learning environments had no standardized handoff process and only 20% had any standardization at all. The alert describes what the receiver ends up with as "inaccurate, incomplete, not timely, misinterpreted, or otherwise not what is needed".

What came next is worth stealing, and it was not a better summary. The alert's recommendation is to "Standardize tools and methods (e.g., forms, templates, checklists, protocols, mnemonics)", and the mnemonic it endorses, I-PASS, is a fixed set of fields: illness severity, patient summary, action list, situation awareness and contingency plans, synthesis by the receiver. Evaluated across nine medical centers and 10,740 admissions, it was associated with 30% fewer preventable adverse events and 23% fewer medical errors during the intervention period. Handoff communication became a National Patient Safety Goal in 2006 and a standard in 2010.

Read the field list again. Two of the five exist to carry exactly what free prose loses: the action list and the contingency plans. The things to do and the things to watch out for, which in the vocabulary of the Tübingen paper are process instructions and scope exclusions, at 35.9% and 36.8%. Two different fields, two decades apart, measured the same thing. What a summary preserves is the objective. What it drops is the list of things you were told to be careful about.

---

### Why this matters for your business

There is one more piece of evidence, and it is the vendor's own documentation. Anthropic's page on the Claude Code context window states that "When a long session compacts, Claude Code summarizes the conversation history to fit the context window", and that the tool does this automatically as the window fills. Then it publishes a table of what survives and what does not, and that table is the thesis of this article, written by the people who built the thing.

Re-injected from disk after every compaction: the project's root instruction file, the unscoped rules, the saved memory, the plan from plan mode. Summarized away: the conversation history and, explicitly, path-scoped rules and nested instruction files. So a rule that lives in a file the harness reloads sits in the surviving class, and a rule you typed into the chat, at kickoff or in the clarification at minute four, sits in the other one. That split is a documented design decision, and almost nobody on the buying side has read it.

Four decisions before you let an agent run long. Three cost nothing.

1. Every standing requirement goes into a file the harness reloads after compaction, never into the conversation. If your platform has no such file, you have your first requirement for the vendor.
2. Restate the requirement set once after each compaction, and only once. The measured gain was 5.6 points, the measured gain from repeating it was nothing, and the tokens are not free.
3. Rewrite prohibitions as checks. A rule the tool traffic re-cues survived at 89% to 100%, the same rule stated once at the start survived at 22% to 32%. A linter, a schema, a pre-commit hook and a test all cost less than hoping a summary remembers.
4. The one with a cost: log it. Record every compaction with the constraint set before and after, and treat a compaction as a reliability event in the run record. You cannot audit a rewrite you did not keep.

A service level on task completion is compatible with all of this. The agent finishes, the rule is gone. If a constraint matters, it belongs in the acceptance criteria with a verification of its own.

### What I expect to be wrong about

The prediction, with a date so it can be checked. By December 2027 at least two of the major agent platforms will document a declared channel for standing requirements, exempt from compaction, plus a log of what each compaction removed, and the first enterprise audit framework will ask for that log. If none of it happens, the reading in this article was wrong, and the honest explanation will be that losing 36.8% of scope exclusions was a price everybody was willing to pay.

---ITALIAN---

### TL;DR

- Ogni esecuzione lunga di un agente compie un passaggio che nessuno compra e nessuno ispeziona: riassume la propria storia per farla stare nella finestra di contesto. Due misurazioni indipendenti del 2026 trovano che quel passaggio rimuove i vincoli permanenti e lascia intatto l'obiettivo del compito.
- **Kirste e Kropiunig, workshop FAST di NeurIPS 2026**, 1.175 traiettorie: i requisiti il cui unico richiamo stava in un messaggio utente iniziale sopravvivono nell'82% e nell'87% delle esecuzioni senza compattazione, e nel 22% e nel 32% con la compattazione. I requisiti che il traffico degli strumenti continua a richiamare restano fra l'89% e il 100%.
- **arXiv:2610.31778**, 44 sessioni reali con un assistente di codice, 269 vincoli estratti: i requisiti di funzionalità persi nel 6,2% dei casi, le istruzioni di processo nel 35,9%, le esclusioni di perimetro nel 36,8%. L'agente dimentica quello che hai vietato circa sei volte più spesso di quello che hai ordinato.
- L'argomento economico va nella direzione opposta. Le esecuzioni compattate consumano dal 13% al 42% di token di input in più con fatturazione non cacheata, e il riassunto conserva dal 19% al 35% di quell'eccesso anche con prefisso in cache.
- Gli ospedali hanno misurato la stessa perdita nei passaggi di turno e hanno risposto con un modulo a campi obbligatori invece che con un riassunto migliore. Nel 2010 la Joint Commission l'ha reso uno standard.

### Assunti

1. Di Kirste e Kropiunig ho letto la pagina del programma NeurIPS 2026, non l'articolo completo. Quella pagina non riporta affiliazioni né data di presentazione, e non dice quale delle due cifre di sopravvivenza appartenga a Tau-bench e quale ad AppWorld. I requisiti erano impiantati dagli autori, che non è lo stesso oggetto di un vincolo dichiarato da un cliente in riunione.
2. Di "Benchmarks Are Surprisingly Compaction-Friendly" (arXiv:2610.31778, v1 del 26 ottobre 2026, v2 del 23 novembre 2026) ho letto il corpo principale e ho lasciato fuori le tabelle in appendice. Gli autori dichiarano i propri limiti: quattro modelli, tre benchmark, pochi compiti per ciascuno, una sola impalcatura, e Gemini 3.1 Pro Preview segnalato come evidenza debole perché compatta raramente e ha fatto reward hacking in misura rilevante. Il campione di 44 sessioni reali è piccolo e viene da un'impalcatura diversa dai suoi esperimenti, il 19% di vincoli persi diventa 24,5% con un secondo giudice, e uso le cifre per categoria come rapporto fra categorie e non come stima di popolazione.
3. CompAct-Bench (arXiv:2611.25673) porta due abstract diversi, uno su arXiv e uno dentro il PDF, e solo il PDF contiene i numeri. I suoi 200 compiti sono filtrati a quelli risolti in tre esecuzioni su tre, quindi la perdita che cito è 100 meno l'accuratezza post-compattazione riportata. La sottrazione è mia, non un'affermazione del paper.
4. La documentazione del fornitore che cito è la pagina servita il 2 dicembre 2026, e non mostra una data. Le soglie di compattazione per modello stanno su una seconda pagina che non ho potuto leggere per intero, quindi qui non compare nessun valore di soglia.
5. L'avviso della Joint Commission del 2017 non pubblica dati propri. Ogni cifra è citata da un altro studio, e ogni volta nomino quello studio.

### Obiettivo

Mettere un numero su un passaggio che sta fra il modello e il lavoro, parte senza che nessuno lo chieda, non compare in nessuna checklist di acquisto che abbia letto quest'anno, e decide quali delle tue istruzioni l'agente abbia ancora in mano dopo un'ora di lavoro. Poi prendere in prestito la risposta da un settore che ha misurato la stessa perdita vent'anni prima e ha smesso di affrontarla con una prosa migliore.

---

### "Nessun vincolo dice quali requisiti permanenti sopravvivono alla riscrittura"

La frase è di Daniel Kirste e Alexander Kropiunig, nell'abstract di "What Compression Preserves: Instruction Survival in Long-Horizon LLM Agents", intervento orale al workshop NeurIPS 2026 sulle fondamenta teoriche dei sistemi agentici. Descrive l'operatore di compattazione: quando la storia di un agente supera la finestra, l'impalcatura riscrive quella storia e l'esecuzione continua come se la riscrittura fosse stata gratuita.

Il loro contributo è smettere di darlo per vero. Hanno misurato 1.175 traiettorie su Tau-bench retail e AppWorld, incrociando tre soglie di innesco, due metodi di compattazione (troncamento semplice e riassunto con un modello) e tre frequenze di promemoria contro una linea base senza compattazione, con un controllore meccanico che valuta ogni requisito impiantato.

I risultati si dividono lungo una linea sola, e la linea non riguarda la difficoltà. I requisiti il cui unico richiamo stava in un messaggio utente iniziale, quindi comprimibile, scendono dall'82% e 87% di sopravvivenza al 22% e 32%. I requisiti che la traiettoria continua a richiamare attraverso il proprio traffico di strumenti, una regola di arrotondamento, una convenzione sui nomi delle chiavi, restano fra l'89% e il 100%. Stesso modello, stesso compito, stesso controllore. La differenza è se la regola aveva un posto in cui stare diverso dalla conversazione.

Il tasso di successo cala fra i 24,7 e i 33,6 punti percentuali con la compattazione. Gli autori scrivono che la perdita "coexists with task success, so it is invisible to the signal harnesses monitor". La tua dashboard vede un lavoro concluso.

> Una regola detta una volta all'inizio non è una regola. È una frase in una trascrizione che qualcos'altro sta per riassumere.

Una sola ripetizione dei requisiti a metà traiettoria recupera 5,6 punti percentuali di aderenza, con intervallo al 95% da +0,9 a +10,1. Le ripetizioni successive non aggiungono nulla di misurabile. Quell'asimmetria conta più della sua dimensione, perché una correzione che satura alla prima ripetizione è un problema di impianto e non di scrittura del prompt.

---

### La classe di istruzioni che scompare

La seconda misurazione viene da Tubinga. Jeanne Salle, Hardik Bhatnagar, Matthias Bethge, Sahar Abdelnabi e Maksym Andriushchenko, fra ELLIS Institute, Max Planck Institute for Intelligent Systems e Università di Tubinga, hanno pubblicato "Benchmarks Are Surprisingly Compaction-Friendly" a fine ottobre, con revisione il 23 novembre 2026. Il titolo è un avvertimento sulla valutazione. La compattazione, scrivono, è "generally lossy by design", e i benchmark attuali lo nascondono, perché un benchmark ha un obiettivo fisso, nessun utente che parla durante l'esecuzione e un filesystem da cui l'agente può rileggere quello che ha perso.

Il numero che mi è rimasto non viene dai benchmark ma da 44 sessioni reali con un assistente di codice, tutte con almeno una compattazione, da cui sono stati estratti e tracciati 269 vincoli. Nel complesso ne sopravvive l'81% e ne cade il 19%, che con un secondo giudice diventa 24,5%. Poi la divisione per categoria.

Requisiti di funzionalità, cosa costruire: persi nel 6,2% dei casi. Istruzioni di processo, come lavorare: persi nel 35,9%. Esclusioni di perimetro, cosa non toccare: persi nel 36,8%.

Circa un fattore sei fra quello che hai chiesto e quello che hai vietato. Sul loro benchmark controllato lo stesso andamento compare come erosione nel tempo: in media 0,92 categorie di regole anti-imbroglio spariscono dopo la prima compattazione e 2,65 alla trentesima. Per singola compattazione un modello perde 2,73 categorie di regole e perde tutte e tre nell'80% delle compattazioni, un altro ne perde 0,51 e non perde mai tutte e tre. Qualunque idea si abbia di quei modelli per altri motivi, non dimenticano i tuoi divieti allo stesso ritmo, e nessuno li vende su quell'asse. Nemmeno trenta compattazioni sono uno scenario esotico: con soglia a 160K lo stesso paper conta da 15 a 28 compattazioni per esecuzione sui modelli della famiglia GPT.

---

### Duecento compiti che erano già stati risolti

La terza misurazione ha il disegno più pulito delle tre, e viene dall'Università Fudan con il team Hunyuan di Tencent e la SIGS di Tsinghua. CompAct-Bench, pubblicato il 20 novembre 2026, parte da traiettorie che avevano funzionato: 200 compiti fra ricerca web, ingegneria del software e una suite aziendale interna, tenuti solo se l'esecutore li aveva risolti in tre esecuzioni su tre. Poi inserisce un confine di compattazione al 25%, al 50% o al 75% dell'esecuzione, fa comprimere la storia a un decimo dal modello sotto esame, e lascia proseguire lo stesso esecutore.

Accuratezza media dopo quella singola compattazione, su dodici modelli di frontiera: 56,7%. Il migliore arriva al 68,5%.

Ognuno di quei compiti era stato risolto tre volte su tre prima. Quindi il modello medio restituisce 43,3 punti e il migliore 31,5 punti di lavoro che era già fatto, sottrazione mia e non affermazione del paper. La parte utile è il meccanismo che il paper descrive: i fallimenti nascono da informazione omessa, che produce lavoro rifatto e budget esauriti, e da stato del compito distorto, dove una questione aperta torna come conclusione acquisita.

Un agente che riapre lavoro risolto è fastidioso. Un agente che eredita un riassunto in cui una questione irrisolta è diventata un risultato ci costruirà sopra con totale sicurezza, e con lui la persona che legge il rapporto finale.

Sul lato economico, la compattazione viene venduta come manutenzione con un vantaggio: contesto più corto, chiamate più economiche, sessioni più lunghe. La misurazione di NeurIPS le ha dato un prezzo. Con fatturazione non cacheata a schema completo, ogni cella compattata di Tau-bench costa dal 13% al 42% in più di token di input rispetto alla linea base. Con prefisso in cache il sovrapprezzo del troncamento sparisce, quello del riassunto no, e resta fra il 19% e il 35%. Paghi di più, nell'unità in cui volevi risparmiare, per una riscrittura che conserva il tuo obiettivo e scarta i tuoi vincoli, e l'esecuzione riporta comunque successo.

---

### Gli infermieri hanno avuto questo problema prima

Negli ospedali si fanno i passaggi di turno. Un infermiere che finisce il turno comprime dodici ore di storia clinica in qualcosa che il collega successivo possa tenere a mente, e il collega successivo continua come se la compressione fosse stata gratuita.

La medicina ha passato anni a dimostrare che non lo è. Il Sentinel Event Alert 58 della Joint Commission, pubblicato il 12 settembre 2017, raccoglie le evidenze invece di produrle, e nomina le proprie fonti. Cita la rassegna nazionale ACGME del 2016, uscita a marzo 2017, secondo cui il 69% degli ambienti di formazione clinica non aveva un processo di passaggio standardizzato e solo il 20% aveva una qualche standardizzazione. L'avviso descrive quello che arriva al ricevente come "inaccurate, incomplete, not timely, misinterpreted, or otherwise not what is needed".

La mossa da rubare è quello che è venuto dopo, e non è un riassunto migliore. La raccomandazione dell'avviso è "Standardize tools and methods (e.g., forms, templates, checklists, protocols, mnemonics)", e la mnemonica che sostiene, I-PASS, è un insieme fisso di campi: gravità della malattia, sintesi del paziente, lista delle azioni, consapevolezza della situazione e piani di contingenza, sintesi ripetuta dal ricevente. Valutata su nove centri medici e 10.740 ricoveri, è stata associata a un 30% in meno di eventi avversi prevenibili e a un 23% in meno di errori medici nel periodo di intervento. La comunicazione nei passaggi di turno è diventata un obiettivo nazionale di sicurezza nel 2006 e uno standard nel 2010.

Rileggi la lista dei campi. Due dei cinque esistono per trasportare esattamente quello che la prosa libera perde: la lista delle azioni e i piani di contingenza. Le cose da fare e le cose a cui stare attenti, che nel vocabolario del paper di Tubinga sono istruzioni di processo ed esclusioni di perimetro, al 35,9% e al 36,8%. Due campi diversi, a vent'anni di distanza, hanno misurato la stessa cosa. Quello che un riassunto conserva è l'obiettivo. Quello che lascia cadere è l'elenco delle cose su cui ti avevano detto di stare attento.

---

### Perché questo conta per la tua azienda

C'è un'ultima prova, ed è la documentazione del fornitore. La pagina di Anthropic sulla finestra di contesto di Claude Code dichiara che "When a long session compacts, Claude Code summarizes the conversation history to fit the context window", e che lo strumento lo fa da solo mentre la finestra si riempie. Poi pubblica una tabella di cosa sopravvive e cosa no, e quella tabella è la tesi di questo articolo scritta da chi ha costruito il sistema.

Reinseriti da disco dopo ogni compattazione: il file di istruzioni nella radice del progetto, le regole non limitate a un percorso, la memoria salvata, il piano della modalità di pianificazione. Riassunti e persi: la storia della conversazione e, in modo esplicito, le regole limitate a un percorso e i file di istruzioni annidati. Quindi una regola che vive in un file che l'impalcatura ricarica sta nella classe che sopravvive, e una regola che hai scritto in chat, all'avvio del lavoro o nel chiarimento del quarto minuto, sta nell'altra. Quella divisione è una scelta di progetto documentata, e quasi nessuno dal lato di chi compra l'ha letta.

Quattro decisioni prima di lasciare correre un agente a lungo. Tre non costano nulla.

1. Ogni requisito permanente va in un file che l'impalcatura ricarica dopo la compattazione, mai nella conversazione. Se la tua piattaforma non ha un file del genere, hai il primo requisito da girare al fornitore.
2. Ripeti l'insieme dei requisiti una volta dopo ogni compattazione, e una sola. Il guadagno misurato è 5,6 punti, il guadagno misurato ripetendolo è zero, e i token non sono gratis.
3. Riscrivi i divieti come controlli. Una regola richiamata dal traffico degli strumenti sopravvive fra l'89% e il 100%, la stessa regola detta una volta all'inizio fra il 22% e il 32%. Un linter, uno schema, un hook di pre-commit e un test costano tutti meno della speranza che un riassunto si ricordi.
4. Quella con un costo: registrala. Tieni traccia di ogni compattazione, con l'insieme dei vincoli prima e dopo, e considera una compattazione un evento di affidabilità nel registro dell'esecuzione. Non puoi verificare una riscrittura che non hai conservato.

Un livello di servizio sul completamento del compito è compatibile con tutto questo. L'agente finisce, la regola è sparita. Se un vincolo conta, va nei criteri di accettazione con una verifica propria.

### Su cosa mi aspetto di avere torto

La previsione, con una data perché si possa controllare. Entro dicembre 2027 almeno due delle principali piattaforme agentiche documenteranno un canale dichiarato per i requisiti permanenti, escluso dalla compattazione, più un registro di cosa ogni compattazione ha rimosso, e il primo quadro di audit aziendale chiederà quel registro. Se non succede, la lettura di questo articolo era sbagliata, e la spiegazione onesta sarà che perdere il 36,8% delle esclusioni di perimetro era un prezzo che tutti erano disposti a pagare.
