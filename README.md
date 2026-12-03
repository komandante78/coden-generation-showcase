<div align="center">
<img src="assets/logo.png" alt="Logo CodeN Generation" width="210">

# CodeN Generation

### Dalla richiesta al risultato verificato.

Un progetto AI in sviluppo per cercare informazioni, creare soluzioni, verificarle e conservare esperienze.

**Prototipo proprietario · Sviluppo privato · Vetrina pubblica**

[Documento giusto](#novita--3-dicembre-2026-trovare-il-documento-giusto) · [Modello che impara](#novita--29-novembre-2026-un-modello-che-impara-i-documenti-del-cliente) · [Capacita e stato](docs/STATO.md) · [Tecnologie](docs/TECNOLOGIE.md) · [Risultati e metodo](docs/METODOLOGIA.md) · [Roadmap](docs/ROADMAP.md)
</div>

## Cosa vuole diventare

Un ambiente di lavoro per PC e server che comprende un obiettivo, organizza il lavoro, cerca informazioni, crea, verifica e corregge entro i limiti scelti dall'utente. Modelli e risorse devono essere sostituibili in base al dispositivo e alle esigenze. L'obiettivo comprende memoria di progetto e riuso delle esperienze, oltre la cronologia di una chat.

## Novita — 3 dicembre 2026: trovare il documento giusto

**Obiettivo.** Quando il cliente fa una domanda, il modello deve capire di chi si parla e scegliere, fra tutti i documenti che ha imparato, quello che contiene la risposta.

**Come funziona, in breve.**

1. Il modello legge i documenti una volta. La nostra tecnologia scrive una memoria dei nomi, calcolata direttamente, senza un addestramento lungo.
2. Alla domanda, un primo passo veloce riconosce di chi si parla e restringe i candidati.
3. Un secondo passo rilegge con attenzione la domanda insieme ai pochi documenti rimasti e sceglie il migliore.

L'idea di "cercare veloce, poi rileggere con attenzione" e pubblica; qui e rifatta con la nostra tecnologia. I pesi originali del modello di base non cambiano. Dettagli di metodo e codice restano privati.

**Risultati misurati** (esame nuovo mai visto, usato una sola volta: 6 nomi inventati, 24 documenti nuovi mescolati ad altri 71, 348 domande in italiano, inglese e tedesco; criterio fissato prima dei numeri):

![Trovare il documento giusto](assets/fonte-giusta.svg)

| Metodo, stesso esame | Documento giusto al primo colpo | Stato |
|---|---:|---|
| Nostra tecnologia | 327/348 (94%) | VERIFICATO, criterio passato |
| Metodo semplice di riferimento | 153/348 (44%) | riferimento |
| Solo le parole del nome | 63/348 (18%) | riferimento |

Per lingua: italiano 113/116, inglese 114/116, tedesco 100/116 (il punto piu debole). Due tentativi precedenti, con un altro modo di riconoscere i nomi, sono FALLITI al criterio e restano conservati.

**Limiti:** il nome di chi si parla nella domanda era indicato al sistema; trovarlo da solo e la prova in corso. Nomi e documenti inventati; documenti reali di un cliente NON MISURATI. Gli argomenti chiesti erano gia presenti negli esempi di studio. Esame piccolo, nessun confronto diretto con altri modelli su questa prova. [Dati selezionati](results/fonte-giusta-2026-12-03.json).

**Aggiornamento, stesso giorno: il nome lo trova da solo.** Nella prova sopra il nome di chi si parla era indicato al sistema. Ora il sistema lo riconosce da solo nella domanda. Secondo esame nuovo, mai visto, usato una sola volta (6 nomi nuovi, 95 documenti, 348 domande in tre lingue):

| Metodo, stesso esame | Documento giusto al primo colpo | Stato |
|---|---:|---|
| Nostra tecnologia, nome trovato da solo | 335/348 | VERIFICATO, criterio passato |
| Nostra tecnologia, nome indicato | 334/348 | riferimento |
| Metodo semplice di riferimento | 165/348 | riferimento |

Di chi si parla: riconosciuto giusto in 504 casi su 504, senza nomi in piu. Per lingua: italiano 112/116, inglese 114/116, tedesco 109/116. Un controllo automatico interno dei tempi aveva un errore di nomi: e stato verificato a parte con le stesse regole, nei limiti. Limite: il nome di cui parla ogni documento e dichiarato quando il documento entra in memoria. I numeri dei due esami non si confrontano fra loro. [Dati selezionati](results/fonte-giusta-nome-2026-12-03.json).

## Novita — 29 novembre 2026: un modello che impara i documenti del cliente

**Obiettivo.** Il cliente inserisce i suoi documenti e il modello li impara: li ricorda, li collega, dice quando una risposta non c'e, e migliora man mano che riceve documenti nuovi. Prima dai documenti, poi dalla ricerca web, fino a evolversi da solo.

**Come funziona, in breve.**

1. Si parte da un modello piccolo gia addestrato e pubblico: **Qwen3.5-4B** (4 miliardi di parametri, licenza Apache 2.0), compresso a 4 bit per girare su una sola GPU da 12 GB.
2. Il modello legge i documenti una volta. La nostra tecnologia scrive dentro la rete una **memoria nuova** con quei fatti, in pochi minuti, senza un addestramento lungo e senza toccare i pesi originali.
3. Quando arriva una domanda, un **router** dentro il modello decide se la risposta sta nei documenti studiati. Se c'e, la memoria la fornisce. Se servono due fatti, li prende entrambi e li unisce. Se non c'e, il modello dice **"non lo so"** invece di inventare.
4. Il resto delle capacita del modello resta com'era: sul test generale interno il punteggio resta 44/50 prima e dopo.

Le tappe sono fisse: memoria dei documenti, router con "non lo so", esperti che nascono per argomento, assimilazione, motivazione ed evoluzione, cervello completo. Ogni tappa cambia il modello ed e misurata prima di passare alla successiva. Dettagli di metodo, formule e codice restano privati.

**Risultati misurati** (documenti con nomi e fatti inventati mai visti, 50 domande, una corsa per esame, ogni esame usato una sola volta):

![Imparare documenti nuovi](assets/modello-memoria.svg)

| Esame | Modello | Risposte giuste | Stato |
|---|---|---:|---|
| A | Qwen3.5-4B da solo | 2/50 | riferimento |
| A | + memoria dei documenti | 26/50 | VERIFICATO, criterio passato |
| B | + memoria | 23/50 | riferimento dello stesso esame |
| B | + memoria + router | 34/50 | composizione 5/10 passata; "non lo so" 6/10 FALLITO (richiesto 8/10) |

![Cosa aggiunge il router](assets/modello-tipi.svg)

Il router non ha tolto nessuna risposta giusta e non ha mai detto "non lo so" su una domanda che aveva risposta. La soglia di "non lo so" era troppo prudente: e stata corretta usando solo i dati di studio, e un nuovo esame mai visto e in corso. Fino al suo esito il router resta **non promosso**.

**Aggiornamento 1 dicembre 2026: router promosso.** Sull'esame D, nuovo e mai visto, il router passa il criterio: 38/50 contro 23/50 della sola memoria, "non lo so" giusto 9/10 e mai detto a torto, due fatti uniti 6/10, test generale interno 44/50 senza cali. Per unire due fatti servono ancora passi guidati esterni alla rete: e uno strumento, non ancora una capacita del modello. L'esame C non e stato completato (NON MISURATO).

![Router su esame nuovo](assets/router-esame-d.svg)

[Dati selezionati](results/router-esame-d-2026-12-01.json).

**Confronto con altri modelli.** Il nostro modello parte dalla base piu forte nella sua dimensione. I numeri sotto sono pubblicati da terzi per la base: il nostro modello non e misurato su questi test pubblici.

![La base contro modelli piu grandi](assets/modello-confronto.svg)

**Limiti:** documenti di prova inventati, 10 casi per tipo di domanda; documenti reali di un cliente NON MISURATI. Nessun confronto diretto con altri modelli sulla stessa prova di memoria. [Dati selezionati](results/modello-2026-11-29.json).

## Cosa funziona oggi

- **Creazione e riparazione:** programmi creati da zero e bug corretti su missioni controllate.
- **Ricerca documentale e semantica:** fonti pubbliche autorizzate, con embedding locali reali e provenienza registrata.
- **Verifica isolata:** candidati eseguiti in container separati senza rete, con test protetti.
- **Ripresa del lavoro:** una missione ripresa in un nuovo processo conservando candidato, contatori e budget.
- **Memoria persistente:** esiti salvati in uno store autenticato e riaperto fra processi.
- **Riuso condizionato di un metodo:** nuovo metodo acquisito e riapplicato su un altro progetto nella prova reale descritta sotto.

Sono capacita osservate nel perimetro delle prove, non una garanzia per qualsiasi richiesta.

![Ciclo operativo](assets/ciclo.svg)

## Scelta e adattamento dei metodi — 18 novembre 2026

Su Unraid, con un modello locale, 5/5 candidati hanno superato i test finali. Metodi acquisiti 2/2, trasferimenti qualificati 2/2. Criterio della prova completa FALLITO.

Il motore propone una ricetta memorizzata quando riconosce le condizioni nel codice attuale. Il modello sceglie il metodo e il motore costruisce un candidato con una modifica localizzata. I test del progetto corrente verificano l'esito. Nel caso incompatibile il metodo è stato escluso per la diversa provenienza delle fonti prima del controllo strutturale. Il candidato ha comunque preservato il comportamento richiesto. La prova copre opzioni Python in lettura della configurazione e serializzazione di parametri URL. I casi non sono coppie identiche. Il risparmio di tempo e token resta NON MISURATO.

[Dati della prova](results/riuso-contestuale-2026-11-18.json).

## Nuova prova non JSON: XML e copia di directory — 18 novembre 2026

**Candidati: 6/6 passano i test finali separati (48 test). Nuovi metodi qualificati: 2/2. Riuso completo: 1/2. Efficienza: INCONCLUSIVO.**

Quattro piccoli progetti di cinque file: esportazione XML e copia di directory con link simbolici, entrambi con interfaccia a riga di comando e componenti protetti. Due acquisizioni, poi due confronti sullo stesso compito con e senza i metodi appena appresi. Ricerca, semantica, modello reale, memoria e verifica isolata restano attivi in entrambi i casi. Un tentativo per missione.

| Compito | Token controllo | Token con metodi | Variazione token | Tempo controllo | Tempo con metodi | Variazione tempo |
|---|---:|---:|---:|---:|---:|---:|
| Directory | 36,742 | 41,627 | +13.3% | 349.6 s | 371.4 s | +6.2% |
| XML | 34,495 | 44,126 | +27.9% | 296.6 s | 425.5 s | +43.5% |

Valori negativi indicano minor costo con memoria. Tempo: avvio del worker fino alla chiusura, inclusi ricerca, modello, verifica e memoria; avvio comune dei modelli, warmup e copia dello store esclusi. I token comprendono prompt, risposte e ragionamento.

**Il riuso e FALLITO; il confronto di efficienza e INCONCLUSIVO.** La soglia richiedeva almeno il 10% in meno su tempo e token, correttezza e riqualificazione del metodo in entrambe le coppie. Patch corrette o una ricetta nel prompt non bastano. I costi osservati non vengono presentati come prova di accelerazione se manca il riuso qualificato.

![Costi osservati delle due coppie](assets/confronto-metodi.svg)

Costo delle due acquisizioni: 71,914 token e 558.4 s worker, separato dai confronti. Totale delle sei missioni e di tutti i preflight, inclusi due preflight infrastrutturali inconclusivi: **229,273 token/40 chiamate**. I due preflight precedenti non avevano eseguito missioni; errori del controllore conservati e revisionati prima della campagna valida.

Prove pesanti solo su Unraid. Nei campioni: almeno 21.27 GiB RAM host disponibili, 2.08 GiB VRAM libera, massimo 66.28 C GPU. Risorse temporanee della prova archiviate e rimosse. Windows: sola orchestrazione leggera.

**Limiti:** integrazione piu ampia, ma il metodo supportato resta una trasformazione parametrica circoscritta. Due coppie descrittive non dimostrano un vantaggio generale. Nessun addestramento dei pesi o AGI. Prove precedenti e risultati negativi restano conservati. [Dati selezionati e tutti i costi](results/confronto-metodi-2026-11-18.json).

## Prova precedente: un metodo JSON imparato e riusato — 18 novembre 2026

**VERIFICATO in una prova controllata: 2 progetti su 2, 14 test finali passati.**

| Passaggio | Risultato osservato |
|---|---|
| Primo progetto | Il modello corregge una routine JSON; MIRA ricava e qualifica un nuovo metodo |
| Memoria | Il metodo viene cifrato e conservato; un nuovo processo riapre lo store |
| Secondo progetto | Il modello riceve il metodo prima della prima scrittura e corregge una routine diversa |
| Nuova verifica | Test separati e controprove passano; il metodo conserva la prima esperienza e aggiunge la seconda, come versione 2 |

![Metodo acquisito e riusato](assets/metodo-riusato.svg)

Modello locale reale, ricerca su documentazione ufficiale, embedding reali e verifica isolata erano attivi. La memoria di prova era inizialmente vuota. Input e criteri erano congelati prima della generazione; un tentativo per missione. Il valutatore con i test nascosti e rimasto separato fino alla chiusura della generazione.

**Limite:** una ricetta parametrica nel linguaggio supportato, su due piccole routine JSON. Non dimostra apprendimento generale, addestramento dei pesi o un vantaggio causale della memoria. Il secondo compito ha usato piu tempo e token: questi compiti diversi non sono un confronto controllato di efficienza.

71.940 token e 10 chiamate per le missioni; 105 token e 1 chiamata per il controllo iniziale di decodifica. Totale: **72.045 token, 11 chiamate generative**, piu 18 richieste HTTP di embedding. Tempo sommato delle missioni: **11 min 50 s**, esclusi preparazione e valutazione. Token del backend locale, non una spesa API in euro.

Prova su Unraid: almeno 18,57 GiB di RAM host disponibili, 2,08 GiB di VRAM libera, temperatura GPU massima 66,56 C nei campioni delle missioni. Valori dell'host, non consumo esclusivo del prodotto. Windows usato per orchestrazione leggera; nessuna inferenza o suite completa Windows. [Dati selezionati](results/metodi-2026-11-18.json).

## Campagna precedente di creazione, riparazione e ripresa — 18 novembre 2026

**4 missioni su 4 hanno raggiunto i criteri congelati.** Il valutatore separato ha eseguito 17 test di accettazione, tutti passati.

| Missione | Risultato osservato |
|---|---|
| Creazione | Programma per sommare importi CSV e relativa documentazione |
| Riparazione | Gestione corretta dei fusi orari ISO8601 nei casi verificati |
| Riparazione | Parametri URL ripetuti e codifica nei casi verificati |
| Creazione e ripresa | Report dei file, con prosecuzione in un nuovo processo |

Ricerca su documentazione autorizzata, embedding reali e verifica isolata erano attivi. Generazione e valutazione sono rimaste separate. Nessuna ripetizione selettiva delle missioni.

![Esiti delle missioni](assets/missioni.svg)

**4/4 non significa affidabilita generale del 100%.** Le missioni sono piccole e controllate. La precedente campagna 3/4 resta registrata come FALLITA; i casi sono diversi e non consentono un confronto diretto di miglioramento.

## Tempi, token e risorse

![Tempi e token](assets/tempo-token.svg)

I token indicano consumo del backend locale, non spesa API in euro. Le durate comprendono ricerca, elaborazione e verifiche della missione; non l'intera preparazione della campagna.

![Risorse host](assets/risorse.svg)

Prova su Unraid/Linux con GPU NVIDIA RTX 3060, modello generativo locale ed embedding locale. Windows usato per orchestrazione leggera; nessuna inferenza o suite completa su Windows. Le misure dell'host comprendono anche altri processi e non rappresentano il consumo esclusivo di CodeN.

## Memoria: cosa e dimostrato

![Stato della memoria](assets/memoria.svg)

Questa campagna ha conservato **4 osservazioni di esito verificato e 1 ipotesi esplicitamente non verificata**. Lo store e stato riaperto e autenticato. **Nessun nuovo metodo qualificato** e stato prodotto da queste famiglie di compiti.

Il riuso di un metodo era stato osservato in una prova precedente nella sola famiglia dei default mutabili. La prova JSON documenta un metodo acquisito e riusato. La successiva prova non JSON, riportata sopra, separa correttezza, riqualificazione ed efficienza. Generalizzazione e beneficio di popolazione restano NON MISURATI. Salvare un'esperienza non equivale ad addestrare i pesi di un modello.

## Metodi nuovi: verifica successiva offline

Dopo quella campagna, il prototipo ha acquisito e riapplicato ricette parametriche in due nuove famiglie di casi controllati. La memoria cifrata e stata chiusa e riaperta; i metodi recuperati hanno prodotto correzioni su codice diverso, nuovamente verificate. Non sono soltanto osservazioni archiviate.

**VERIFICATO offline con attori controllati:** 13 nuovi controlli; suite finale 665 test, 664 passati, 0 fallimenti, 0 errori, 1 skip motivato. Revisione separata di Code e correzione dei rilievi. Al momento di questa prova offline il trasferimento con modello reale non era ancora misurato; la prova successiva sopra lo ha osservato in un caso circoscritto. Apprendimento generale e beneficio causale restano NON MISURATI. La campagna reale 4/4 e i suoi grafici restano invariati.

## Cosa resta da costruire e misurare

- Apprendimento e trasferimento di metodi su famiglie generali di problemi.
- Affidabilita su missioni complesse e su ricerca web aperta.
- Autonomia prolungata, pianificazione continua e orchestrazione distribuita.
- Interfaccia grafica completa e distribuzione finale su PC e server.
- Componenti proprietari appresi e vantaggi misurabili su prove indipendenti.

Brain, MIRA, JEC e Agenti Evolutivi hanno ruoli e livelli di maturita diversi: [stato delle tecnologie](docs/TECNOLOGIE.md). Non presentiamo il progetto come AGI.

## Trasparenza e disponibilita

Questa e una vetrina documentale: **non contiene il codice del prodotto, modelli, eseguibili o pacchetti di installazione**. Il software e sviluppato privatamente e non e distribuito qui. Le immagini e i grafici sono materiali di presentazione.

Le evidenze originali sono conservate privatamente. Pubblichiamo [riepiloghi e dati selezionati](results/campagna-2026-11-18.json), [dati delle missioni](results/missioni-2026-11-18.csv) e [serie delle risorse](results/risorse-2026-11-18.csv). I risultati pubblici non costituiscono una riproduzione indipendente del software privato. Dopo la campagna sono stati corretti altri rilievi del circuito di recupero e della ripresa: 652 test offline passati (uno skip) e rilettura Code senza nuovi blocchi individuati nel delta. Gli stessi sorgenti Python del blocco offline a 665 test sono stati poi usati nella nuova prova reale di acquisizione e riuso. Nessuna release finale e dichiarata.

Aggiornamento: 29 novembre 2026.
