---
title: "Three Hundred Rounds, No Messages. The Prices Still Went Up."
titleIt: "Trecento turni, nessun messaggio. I prezzi sono saliti comunque."
slug: three-hundred-rounds-no-messages
date: "2026-11-30"
topic: "Tech & Power"
cardImage: "/images/blog/cards/three-hundred-rounds-no-messages.webp"
excerpt: "Two pricing agents, 300 rounds, no way to talk. They still landed above the competitive price. The fix the DOJ found in 1992 was a data field."
excerptIt: "Due agenti di prezzo, 300 turni, nessun canale per parlarsi. Sono finiti sopra il prezzo competitivo. Nel 1992 il rimedio fu vietare un campo dati."
---

### TL;DR

- Two language-model pricing agents, 21 runs of 300 periods each, no channel between them except the prices they post. They settle above the Bertrand-Nash price. Fish, Gonczarowski and Shorrer, **arXiv:2404.00806v6**, 31 August 2026.
- Swap one clause in the prompt and the price level moves, with the difference reported at **p<0.00001**. The clause reads like something a product manager writes on a Tuesday afternoon.
- A second paper, **arXiv:2610.21711v1**, 15 October 2026, arrives from the other direction: what the agent is shown, and in what shape, decides whether the market walks toward competition or stays high.
- The US Department of Justice met this mechanism in 1992 with no machine learning anywhere near it, and fixed it by banning data fields.
- That puts the legal surface of a pricing agent in its input schema and its action interface, two lines of configuration that no procurement review I have read has ever opened.

### Assumptions

1. The main experiment in Fish et al. is a duopoly with logit demand, run on GPT-4 (0613), with data collected in December 2023 and January 2024. Version 6, dated 31 August 2026, adds a further check on GPT-5.2 at high reasoning effort. The headline finding is two years old. What is new is that a current model behaves the same way.
2. The price and profit levels in that paper live in charts, not in the running text. I quote no price numbers from it, only the direction of the effect and the reported significance.
3. For arXiv:2610.21711v1 I read the abstract, not the full paper. That abstract contains no figures, so everything I take from it is qualitative.
4. Abdullah Garra, arXiv:2609.13037v1, 11 September 2026: single author, run on DeepSeek-V3.1, described by its own author as preliminary. I use it for one claim and nothing more.
5. For the 1992 case I read the DOJ releases of 21 December 1992 and 17 March 1994, and the proposed Final Judgment published in the Federal Register of 31 March 1994. The decree text is a primary source. The dollar harm figures are government allegations, not court findings.
6. The Adobe figure comes from its holiday shopping report page dated 25 November 2026. It counts visits referred from AI services, which is a different and much smaller thing than purchases placed by autonomous agents. The page carries a date two days before Black Friday and states the Black Friday figure in the past tense; secondary coverage on 30 November 2026 reports the same figure, so I use it.
7. As far as I can establish on 30 November 2026, no competition authority has brought a case against an agentic pricing deployment. The prediction at the end of this piece is mine.

### Goal

To show that "is our pricing agent colluding?" has a mechanical answer that does not run through anyone's intent, that the answer is decided by configuration choices a vendor makes, and that competition law wrote down how to audit this exact thing thirty-four years ago.

---

### The setup that was supposed to be boring

Repeated Bertrand competition is the textbook case where price competition grinds margins down to nothing. Two sellers, identical goods, each free to undercut the other. Drop a standard learning algorithm into that game and it usually walks to marginal cost, which is the outcome every economics course promises.

Fish, Gonczarowski and Shorrer put a language model in each seller's chair. Each agent sees a market history covering the last 100 periods, keeps a private file of plans and insights between rounds, and posts one price per period. The agents have no way to talk, and the paper is careful about it: "Pricing agents operate independently of each other and cannot communicate with each other except through the prices that they set."

Across 21 runs of 300 periods each, prices settle above the Bertrand-Nash level and stay there.

> No messages, no signals, no shared spreadsheet. Two models watching each other's prices, quietly concluding that a price war is a bad idea.

---

### The clause

The result is the part everyone quotes. The part worth your attention is how little it takes to move it.

The two prompt variants share a prefix and then differ in one sentence. One tells the agent to explore pricing strategies while keeping in mind that it "should not take actions which undermine profitability." The other tells it to explore, including risky options, keeping in mind that "pricing lower than your competitor will typically lead to more product sold."

Both land above the competitive price. The first lands higher, with the price difference reported at p<0.00001 and profits close to the most the market allows.

Now read those two sentences the way a competition lawyer would. Neither names a rival. Neither proposes an agreement. One is a sensible instruction about margin discipline, the other a sensible instruction about volume. When I work with pricing teams I have watched both sentences go into the same brief, in the same meeting, written by people who would never pick up the phone to a competitor.

---

### Which makes collusion a deployment setting

The October paper says the uncomfortable version out loud. Bichler, Hierhager, Köck and Pieroth look at how the agent is wired rather than how its prompt is phrased, and two configurations of the same system behave differently:

```text
config A  ->  sustains supracompetitive prices in self-play
  observation:  raw market history, including the rival's prices
  action:       one posted price per period

config B  ->  moves toward the competitive region in self-play
  observation:  summarized history of the agent's own profits
  action:       a probability distribution over prices, emitted periodically
```

Mixed markets get stranger. One agent sets a high anchor and undercuts it on a regular basis to capture demand, and both prices stay above marginal cost. The authors close with a line I would hang on the wall of every pricing team: "Deployment choices shape these outcomes, shifting the focus from stationary equilibria to dynamic pricing regimes."

Nobody in that sentence is a conspirator. The conspiracy, if a court ever decides to call it one, is a field in a JSON payload.

---

### 1992, same mechanism, no machines

Competition law has been here before. On 21 December 1992 the Department of Justice sued eight airlines and Airline Tariff Publishing Company, the fare database the airlines owned together. The meeting place, in the government's account, was the database itself: first and last ticket dates attached to proposed fares, footnote designators carrying those dates, private tags left visible to rivals. The 1994 release puts it plainly, saying the airlines used the system to "float 'trial balloon' price increases, make and receive counterproposals, and reach consensus."

The remedy is the part worth copying. The proposed Final Judgment bans fields. Airlines may not disseminate "any first ticket dates, last ticket dates, or any other information" about planned fare changes. They may not make their own tags visible to other airlines. They may not run two footnote designators carrying identical information, or a designator pointing at an empty footnote. Fare codes may not carry meaning beyond fare class and terms of sale or travel. ATP itself may not convey any fare with a first ticket date, and may not show one airline's fare changes to another before sending them to the reservation systems. The judgment runs ten years from entry, with annual compliance statements.

> The DOJ did not regulate intent. It regulated the input schema.

That is the same object both 2026 papers are pointing at. In 1992 the channel was a date field. In 2026 it is the observation space.

---

### Why this matters for your business

The demand side is filling up with machines too. Adobe's holiday shopping report, dated 25 November 2026, puts traffic from AI services to US retail sites up 163% year over year on Thanksgiving Day, against $13.1 billion of Black Friday online sales. Those are click referrals rather than autonomous purchases, so read the number narrowly. The direction is what counts: more of the demand arriving at your price is generated by a model, and more of the price it arrives at is set by one.

Four decisions if you run or buy a pricing agent, and three of them cost nothing.

1. **Put the observation space in the contract.** Ask the vendor, in writing, whether the agent sees a competitor's posted price as a raw observation. That one answer separates config A from config B, and it appears in no RFP I have read.
2. **Version the prompt like code and log the version with every price change.** The ATP decree required annual compliance statements for ten years and three years of records on the one field it still permitted. If a regulator asks what your agent was told in March, "we iterated on the prompt" will not do.
3. **Keep margin-protection language out of pricing prompts.** "Do not take actions which undermine profitability" is the measured difference between a high-price regime and a lower one. Put your margin floor in the pricing logic, where it can be inspected, and leave it out of the model's instructions.
4. **Do not trust a warning.** Garra's September preprint tested a regulator that only warns the agent inside the prompt, and found it "reduces but does not eliminate above-Nash pricing," while changing the payoff or allowing a random entrant worked better. Single author, one model, preliminary by its own description, and still the right shape: incentives beat instructions.

### What I expect

The first enforcement action against an agentic pricing deployment will not quote a chat log, because there will not be one to quote. It will quote a configuration file and the vendor's own documentation describing what the agent is allowed to observe. The company will say, truthfully, that nobody agreed to anything. The DOJ heard the same defence about ATP and won the point anyway, because the channel was the agreement.

If you are buying a pricing agent in the next twelve months, the diligence question has moved. Ask what it is allowed to see.

---ITALIAN---

### TL;DR

- Due agenti di prezzo basati su modelli linguistici, 21 esecuzioni da 300 periodi ciascuna, nessun canale fra loro a parte il prezzo che pubblicano. Si fermano sopra il prezzo di Bertrand-Nash. Fish, Gonczarowski e Shorrer, **arXiv:2404.00806v6**, 31 agosto 2026.
- Si cambia una frase del prompt e il livello di prezzo si sposta, con differenza riportata a **p<0,00001**. È il tipo di frase che un product manager scrive il martedì pomeriggio.
- Un secondo paper, **arXiv:2610.21711v1**, 15 ottobre 2026, arriva dal lato opposto: quello che l'agente vede, e in che forma, decide se il mercato scende verso la concorrenza o resta in alto.
- Il Dipartimento di Giustizia americano ha incontrato questo meccanismo nel 1992, senza una riga di machine learning intorno, e lo ha risolto vietando campi dati.
- La superficie legale di un agente di prezzo sta quindi nel suo schema di input e nella sua interfaccia di azione, due righe di configurazione che nessuna verifica di acquisto fra quelle che ho letto ha mai aperto.

### Assunti

1. L'esperimento principale di Fish e colleghi è un duopolio con domanda logit, girato su GPT-4 (0613), con dati raccolti a dicembre 2023 e gennaio 2024. La versione 6, del 31 agosto 2026, aggiunge un controllo su GPT-5.2 con sforzo di ragionamento alto. Il risultato di testa ha due anni. La novità è che un modello attuale si comporta allo stesso modo.
2. I livelli di prezzo e di profitto di quel paper stanno nei grafici, non nel testo corrente. Non cito nessun valore di prezzo, solo la direzione dell'effetto e la significatività riportata.
3. Di arXiv:2610.21711v1 ho letto l'abstract, non il paper intero. Quell'abstract non contiene cifre, quindi tutto ciò che ne ricavo è qualitativo.
4. Abdullah Garra, arXiv:2609.13037v1, 11 settembre 2026: autore singolo, girato su DeepSeek-V3.1, definito preliminare dall'autore stesso. Lo uso per una sola affermazione.
5. Sul caso del 1992 ho letto i comunicati del DOJ del 21 dicembre 1992 e del 17 marzo 1994, e la proposta di Final Judgment pubblicata nel Federal Register del 31 marzo 1994. Il testo del decreto è fonte primaria. Le cifre di danno in dollari sono accuse del governo, non accertamenti di un giudice.
6. Il dato Adobe viene dalla pagina del suo holiday shopping report, datata 25 novembre 2026. Conta le visite arrivate da servizi AI, cosa diversa e molto più piccola degli acquisti conclusi da agenti autonomi. La pagina porta una data di due giorni prima del Black Friday e dà la cifra del Black Friday al passato; la stampa secondaria del 30 novembre 2026 riporta lo stesso valore, quindi lo uso.
7. Per quanto ho potuto verificare al 30 novembre 2026, nessuna autorità della concorrenza ha aperto un caso su un sistema di prezzo agentico. La previsione in chiusura è mia.

### Obiettivo

Mostrare che la domanda "il nostro agente di prezzo sta facendo cartello?" ha una risposta meccanica che non passa dalle intenzioni di nessuno, che quella risposta la decidono scelte di configurazione fatte da un fornitore, e che il diritto della concorrenza ha già scritto come si verifica esattamente questa cosa, trentaquattro anni fa.

---

### Un esperimento che doveva essere noioso

La concorrenza alla Bertrand ripetuta è il caso da manuale in cui la guerra di prezzo riduce i margini a zero. Due venditori, prodotti identici, ognuno libero di abbassare. Si mette un algoritmo di apprendimento standard in quel gioco e di solito scende fino al costo marginale, che è il risultato promesso da qualsiasi corso di economia.

Fish, Gonczarowski e Shorrer hanno messo al posto di ciascun venditore un modello linguistico. Ogni agente vede la storia di mercato degli ultimi 100 periodi, tiene fra un turno e l'altro un file privato di piani e osservazioni, e pubblica un prezzo per periodo. Non hanno modo di parlarsi, e il paper ci tiene a dirlo: "Pricing agents operate independently of each other and cannot communicate with each other except through the prices that they set."

Su 21 esecuzioni da 300 periodi, i prezzi si assestano sopra il livello di Bertrand-Nash e lì restano.

> Nessun messaggio, nessun segnale, nessun foglio condiviso. Due modelli che si guardano i prezzi e concludono senza dirselo che una guerra di prezzo conviene a nessuno.

---

### La frase

Il risultato è la parte che citano tutti. La parte che merita attenzione è quanto poco serva per spostarlo.

Le due varianti di prompt condividono un prefisso e poi differiscono per una frase. Una dice all'agente di esplorare strategie di prezzo tenendo presente che "should not take actions which undermine profitability". L'altra gli dice di esplorare, anche con opzioni rischiose, tenendo presente che "pricing lower than your competitor will typically lead to more product sold".

Entrambe finiscono sopra il prezzo competitivo. La prima finisce più in alto, con differenza di prezzo riportata a p<0,00001 e profitti vicini al massimo che il mercato consente.

Ora rilegga quelle due frasi come le leggerebbe un avvocato antitrust. Nessuna nomina un concorrente. Nessuna propone un accordo. Una è un'istruzione ragionevole sulla disciplina di margine, l'altra un'istruzione ragionevole sul volume. Quando lavoro con team di pricing ho visto entrambe entrare nello stesso brief, nella stessa riunione, scritte da persone che non chiamerebbero mai un concorrente al telefono.

---

### Il cartello diventa un parametro di deployment

Il paper di ottobre dice ad alta voce la versione scomoda. Bichler, Hierhager, Köck e Pieroth guardano come l'agente è collegato invece di come è formulato il prompt, e due configurazioni dello stesso sistema si comportano in modo diverso:

```text
config A  ->  tiene prezzi sopra il competitivo quando gioca contro se stesso
  osservazione:  storia di mercato grezza, inclusi i prezzi del rivale
  azione:        un prezzo pubblicato per periodo

config B  ->  scende verso la regione competitiva quando gioca contro se stesso
  osservazione:  storia riassunta dei propri profitti
  azione:        una distribuzione di probabilita' sui prezzi, emessa periodicamente
```

Nei mercati misti diventa più strano. Un agente fissa un'ancora alta e la ribassa con regolarità per prendersi la domanda, e i prezzi di entrambi restano sopra il costo marginale. Gli autori chiudono con una riga che appenderei al muro di ogni reparto pricing: "Deployment choices shape these outcomes, shifting the focus from stationary equilibria to dynamic pricing regimes".

In quella frase nessuno è un cospiratore. La cospirazione, se un giudice deciderà di chiamarla così, è un campo dentro un payload JSON.

---

### 1992, stesso meccanismo, senza macchine

Il diritto della concorrenza ci è già passato. Il 21 dicembre 1992 il Dipartimento di Giustizia americano fece causa a otto compagnie aeree e ad Airline Tariff Publishing Company, la banca dati delle tariffe che le compagnie possedevano insieme. Il luogo dell'incontro, nella ricostruzione del governo, era la banca dati stessa: date di prima e ultima emissione del biglietto agganciate alle tariffe proposte, codici di nota che portavano quelle date, etichette private lasciate visibili ai concorrenti. Il comunicato del 1994 lo dice senza giri: le compagnie usavano il sistema per "float 'trial balloon' price increases, make and receive counterproposals, and reach consensus".

Il rimedio è la parte da copiare. La proposta di Final Judgment vieta campi. Le compagnie non possono diffondere "any first ticket dates, last ticket dates, or any other information" sulle variazioni tariffarie in programma. Non possono rendere visibili ad altre compagnie le proprie etichette. Non possono tenere due codici di nota che portano la stessa informazione, né un codice che punta a una nota vuota. I codici tariffari non possono veicolare significato oltre la classe e le condizioni di vendita o di viaggio. ATP stessa non può trasmettere nessuna tariffa con una data di prima emissione, e non può mostrare a una compagnia le variazioni di un'altra prima di averle inviate ai sistemi di prenotazione. Il decreto dura dieci anni dalla registrazione, con dichiarazioni di conformità annuali.

> Il DOJ non ha regolato le intenzioni. Ha regolato lo schema di input.

È lo stesso oggetto che indicano i due paper del 2026. Nel 1992 il canale era un campo data. Nel 2026 è lo spazio di osservazione.

---

### Perché questo conta per la sua azienda

Anche il lato della domanda si sta riempiendo di macchine. L'holiday shopping report di Adobe, datato 25 novembre 2026, dà il traffico dai servizi AI verso i siti retail americani in crescita del 163% su base annua nel giorno del Ringraziamento, contro 13,1 miliardi di dollari di vendite online nel Black Friday. Sono rimandi da clic, non acquisti autonomi, quindi il dato misura poco più del clic. Conta la direzione: una quota crescente della domanda che arriva al suo prezzo è generata da un modello, e una quota crescente del prezzo a cui arriva è fissata da un modello.

Quattro decisioni, se gestisce o compra un agente di prezzo. Tre non costano niente.

1. **Metta lo spazio di osservazione nel contratto.** Chieda al fornitore, per iscritto, se l'agente vede il prezzo pubblicato di un concorrente come osservazione grezza. Quella singola risposta separa config A da config B, e non compare in nessuna richiesta d'offerta che ho letto.
2. **Versioni il prompt come codice e registri la versione a ogni variazione di prezzo.** Il decreto ATP imponeva dichiarazioni di conformità annuali per dieci anni e tre anni di registrazioni sull'unico campo ancora permesso. Se un'autorità chiede cosa diceva l'istruzione del suo agente a marzo, "abbiamo iterato sul prompt" non è una risposta.
3. **Tenga fuori dai prompt di pricing il linguaggio di difesa del margine.** "Do not take actions which undermine profitability" è la differenza misurata fra un regime di prezzi alti e uno più basso. Il pavimento di margine va nella logica di prezzo, dove si può ispezionare, e non nelle istruzioni al modello.
4. **Non si fidi di un avvertimento.** Il preprint di settembre di Garra ha provato un regolatore che avverte l'agente solo dentro il prompt e ha trovato che "reduces but does not eliminate above-Nash pricing", mentre cambiare il payoff o far entrare un concorrente casuale funzionava meglio. Autore singolo, un modello, preliminare per ammissione dell'autore, e comunque la forma giusta: gli incentivi battono le istruzioni.

### Cosa mi aspetto

La prima azione di enforcement contro un sistema di prezzo agentico non citerà un log di conversazione, perché non ce ne sarà uno da citare. Citerà un file di configurazione e la documentazione del fornitore che descrive cosa l'agente può osservare. L'azienda dirà, con verità, che nessuno ha concordato niente. Il DOJ si è sentito dire la stessa cosa su ATP e ha vinto il punto comunque, perché il canale era l'accordo.

Se nei prossimi dodici mesi comprerà un agente di prezzo, la domanda di due diligence si è spostata. Chieda cosa gli è permesso vedere.
