# sandbox-gui — Specifica

Stato: bozza 1, 2026-12-08.

## In breve

sandbox-gui è un'app desktop per Linux, macOS e Windows che gestisce le sandbox **locali** di Docker Sandboxes create per l'agent **Claude**. È un client grafico della CLI ufficiale `sbx`. Permette di:

- vedere, creare, fermare e rimuovere le sandbox;
- rispondere alle richieste di approvazione di rete senza passare dal terminale, con notifiche desktop;
- gestire porte, regole di rete e la chiave Anthropic.

Non apre sessioni Claude: per quelle l'utente usa `sbx run` nel proprio terminale.

Ricerca e decisioni di partenza: [brainstorm/01-ricerca-e-bozza-spec.md](brainstorm/01-ricerca-e-bozza-spec.md), [brainstorm/02-opzioni-tecnologiche.md](brainstorm/02-opzioni-tecnologiche.md).

## Vincoli

- **Piattaforme:** Linux, macOS, Windows. **Stack:** Tauri v2, React + TypeScript, backend in Rust.
- **Unica interfaccia verso Docker Sandboxes:** comandi e flag **documentati** della CLI `sbx` installata dall'utente. Niente socket del daemon, niente endpoint non documentati, niente API o SDK cloud.
- **`sbx` non è incluso nell'app.** L'app non lo scarica e non lo installa; l'utente lo installa dai canali ufficiali.
- **Solo sandbox locali:** l'app non usa mai il flag `--cloud`.
- **Solo agent `claude`.**
- **Nessuna sessione interattiva:** l'app non esegue `sbx run`, `sbx exec` né `sbx attach`.
- **Dati:** l'app salva su disco solo le proprie preferenze (per ora il percorso di `sbx`). Non salva segreti e non li scrive nei log.
- **Rete:** l'app non fa chiamate di rete proprie e non ha telemetria propria. Gli URL si aprono nel browser di sistema.
- **Marchi:** nessun logo Docker nell'app; nome senza "Docker" (vedi R12).
- **Nome del sistema nei criteri:** "l'applicazione".

## Requisiti

## R1 — Esecuzione dei comandi sbx

**Stato:** da fare
**Ticket:** #1
**Priorità:** P0
**Obiettivo:** ogni funzione dell'app esegue `sbx` attraverso un unico punto. Così errori, timeout, annullamento e segreti sono gestiti sempre allo stesso modo, e l'utente può vedere quali comandi sono stati eseguiti.
**Fuori ambito:** le singole funzioni che usano i comandi (R2–R12); i comandi interattivi.

### Criteri di accettazione

- **R1.AC1** — L'applicazione **deve** eseguire `sbx` passando gli argomenti come lista separata, senza invocare una shell.
- **R1.AC2** — L'applicazione **deve** aggiungere il flag globale `--no-input` a ogni comando `sbx` che esegue.
- **R1.AC3** — L'applicazione **deve** passare i valori segreti a `sbx` solo tramite stdin, mai come argomento.
- **R1.AC4** — **Se** un comando termina con exit code diverso da 0, **allora** l'applicazione **deve** mostrare all'utente il testo di stderr del comando.
- **R1.AC5** — **Se** un comando non termina entro il suo timeout (30 secondi per i comandi di lettura, 120 secondi per stop e rimozione, 10 minuti per la creazione), **allora** l'applicazione **deve** terminare il processo.
- **R1.AC6** — **Quando** un comando viene terminato per timeout, l'applicazione **deve** mostrare "Il comando non ha risposto in tempo" con il nome del comando.
- **R1.AC7** — **Quando** l'utente annulla un comando in corso, l'applicazione **deve** terminare il processo entro 2 secondi.
- **R1.AC8** — **Se** l'output di un comando eseguito con `--json` non è JSON valido o non contiene un campo richiesto, **allora** l'applicazione **deve** mostrare "Output di sbx non riconosciuto" con la versione di `sbx` rilevata.
- **R1.AC9** — L'applicazione **deve** tenere in memoria un registro degli ultimi 200 comandi eseguiti, con argomenti, exit code e durata.
- **R1.AC10** — L'applicazione **deve** tenere il registro dei comandi solo in memoria, senza scriverlo su disco.
- **R1.AC11** — **Quando** l'utente apre una voce del registro, l'applicazione **deve** mostrare la riga di comando equivalente con un pulsante che la copia negli appunti.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["Una funzione chiede un comando sbx"]) --> B["Costruisce gli argomenti come lista e aggiunge --no-input"]
    B --> SEC{"Ci sono segreti?"}
    SEC -->|"sì: R1.AC3"| IN["Scrive il segreto su stdin"] --> RUN
    SEC -->|"no"| RUN["Avvia il processo senza shell"]
    RUN --> W{"Esito"}
    W -->|"annullato: R1.AC7"| K["Termina il processo"] --> LOG
    W -->|"timeout: R1.AC5"| T["Termina il processo e mostra il messaggio: R1.AC6"] --> LOG
    W -->|"exit code diverso da 0: R1.AC4"| ERR["Mostra stderr"] --> LOG
    W -->|"exit code 0"| J{"JSON atteso e valido?"}
    J -->|"no: R1.AC8"| JE["Mostra Output di sbx non riconosciuto"] --> LOG
    J -->|"sì o non richiesto"| OK["Restituisce il risultato"] --> LOG
    LOG["Aggiunge la voce al registro in memoria: R1.AC9"] --> F(["Fine"])
```

### Domande aperte

- Timeout scelti come default: 30 s per la lettura, 120 s per stop e rimozione, 10 min per la creazione. Da rivedere dopo le prime prove reali.
- Gli schemi JSON di `sbx` non sono documentati: i campi "richiesti" di R1.AC8 vanno fissati sulle fixture reali della versione minima.

## R2 — Rilevamento di sbx

**Stato:** da fare
**Ticket:** #4
**Priorità:** P0
**Obiettivo:** l'utente sa subito se `sbx` è installato e in una versione supportata. Se manca, sa come installarlo dai canali ufficiali.
**Fuori ambito:** scaricare o installare `sbx`; aggiornarlo.

### Criteri di accettazione

- **R2.AC1** — **Quando** l'applicazione si avvia, l'applicazione **deve** cercare l'eseguibile `sbx` prima nel percorso configurato nelle preferenze e poi nel `PATH`.
- **R2.AC2** — **Se** `sbx` non viene trovato, **allora** l'applicazione **deve** mostrare la pagina "sbx non trovato", con il comando di installazione ufficiale per l'OS corrente e il link alla documentazione ufficiale. I comandi sono `brew install docker/tap/sbx` su macOS, `winget install Docker.sbx` su Windows e il pacchetto `docker-sbx` via apt su Linux.
- **R2.AC3** — **Quando** l'utente preme "Riprova" nella pagina "sbx non trovato", l'applicazione **deve** ripetere la ricerca di R2.AC1.
- **R2.AC4** — **Quando** `sbx` viene trovato, l'applicazione **deve** leggerne la versione con `sbx version --json`.
- **R2.AC5** — **Se** la versione di `sbx` è inferiore alla minima supportata, **allora** l'applicazione **deve** bloccare tutte le altre funzioni e mostrare la versione trovata e quella minima richiesta.
- **R2.AC6** — **Se** la versione di `sbx` è superiore alla massima verificata, **allora** l'applicazione **deve** mostrare l'avviso non bloccante "Versione di sbx non ancora verificata con questa app".
- **R2.AC7** — **Quando** l'utente sceglie un file come percorso di `sbx` nelle preferenze, l'applicazione **deve** salvarlo e usarlo agli avvii successivi.
- **R2.AC8** — **Se** il file scelto non risponde a `sbx version --json` con exit code 0, **allora** l'applicazione **deve** rifiutare il percorso e mostrare "Il file scelto non è sbx".

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["Avvio dell'app"]) --> P["Cerca sbx nel percorso configurato e poi nel PATH: R2.AC1"]
    P --> FOUND{"Trovato?"}
    FOUND -->|"no: R2.AC2"| NF["Pagina sbx non trovato con il comando per l'OS"]
    NF -->|"Riprova: R2.AC3"| P
    FOUND -->|"sì"| V["sbx version --json: R2.AC4"]
    V --> MIN{"Versione almeno la minima?"}
    MIN -->|"no: R2.AC5"| BLK["Blocca le funzioni e mostra le versioni"] --> F(["Fine"])
    MIN -->|"sì"| MAX{"Oltre la massima verificata?"}
    MAX -->|"sì: R2.AC6"| WARN["Avviso non bloccante"] --> APP
    MAX -->|"no"| APP["Schermata principale"] --> F
```

### Domande aperte

- Versione minima e massima verificata: da fissare quando avremo le fixture. La proposta è di partire dalla versione stabile corrente al momento dello sviluppo.
- Su Linux il comando esatto dipende dal repository apt di Docker. Per ora mostriamo il nome del pacchetto e il link alla guida ufficiale, non una riga completa.

## R3 — Stato del daemon e accesso

**Stato:** da fare
**Ticket:** #5
**Priorità:** P0
**Obiettivo:** l'utente vede se il daemon di `sbx` è attivo e se ha fatto l'accesso a Docker. Può avviare il daemon e sa come fare l'accesso.
**Fuori ambito:** eseguire `sbx login` dentro l'app; fermare o riavviare il daemon; i log del daemon.

### Criteri di accettazione

- **R3.AC1** — **Mentre** la finestra è aperta, l'applicazione **deve** aggiornare lo stato del daemon con `sbx daemon status --json` ogni 10 secondi.
- **R3.AC2** — **Se** il daemon non è in esecuzione, **allora** l'applicazione **deve** mostrare il banner "Daemon fermo" con il pulsante "Avvia".
- **R3.AC3** — **Quando** l'utente preme "Avvia" nel banner "Daemon fermo", l'applicazione **deve** eseguire `sbx daemon start -d`.
- **R3.AC4** — **Se** `sbx daemon start -d` fallisce, **allora** l'applicazione **deve** mantenere il banner "Daemon fermo" con il messaggio d'errore di `sbx`.
- **R3.AC5** — **Se** un comando `sbx` fallisce perché l'utente non ha fatto l'accesso, **allora** l'applicazione **deve** mostrare la pagina "Accesso richiesto", con il comando `sbx login` da copiare e l'istruzione di eseguirlo in un terminale.
- **R3.AC6** — **Quando** l'utente preme "Ho fatto l'accesso" nella pagina "Accesso richiesto", l'applicazione **deve** ripetere il comando che era fallito.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["Ogni 10 secondi con la finestra aperta: R3.AC1"]) --> D["sbx daemon status --json"]
    D --> RUN{"Daemon attivo?"}
    RUN -->|"sì"| F(["Fine"])
    RUN -->|"no: R3.AC2"| BAN["Banner Daemon fermo"]
    BAN -->|"Avvia: R3.AC3"| ST["sbx daemon start -d"]
    ST --> OK{"Avviato?"}
    OK -->|"sì"| F
    OK -->|"no: R3.AC4"| BAN
    C(["Un comando sbx qualsiasi fallisce"]) --> AUTH{"Errore di accesso?"}
    AUTH -->|"no"| F
    AUTH -->|"sì: R3.AC5"| LOGIN["Pagina Accesso richiesto con sbx login da copiare"]
    LOGIN -->|"Ho fatto l'accesso: R3.AC6"| RETRY["Ripete il comando fallito"] --> F
```

### Domande aperte

- Come si riconosce "accesso mancante": nessun comando documentato espone lo stato di login. Default: riconoscerlo dal testo di stderr o dall'exit code, verificati sulle fixture. Alternativa: un campo di `sbx diagnose --json`, se esiste.
- Login dentro l'app: rimandato. `sbx login` è interattivo per default; più avanti si può verificare se il device flow si può pilotare in modo documentato.

## R4 — Lista delle sandbox

**Stato:** da fare
**Ticket:** #6
**Priorità:** P0
**Obiettivo:** l'utente vede in una schermata tutte le sandbox locali e il loro stato, aggiornati senza dover ricaricare.
**Fuori ambito:** il dettaglio della singola sandbox (R5); le azioni sulle sandbox (R6, R7); le sandbox cloud.

### Criteri di accettazione

- **R4.AC1** — **Quando** l'utente apre la schermata principale, l'applicazione **deve** mostrare le sandbox restituite da `sbx ls --json`, con nome, stato e cartella del workspace.
- **R4.AC2** — **Mentre** la schermata principale è visibile e la finestra ha il focus, l'applicazione **deve** aggiornare la lista ogni 3 secondi.
- **R4.AC3** — **Mentre** la finestra non ha il focus, l'applicazione **deve** sospendere l'aggiornamento della lista.
- **R4.AC4** — **Quando** `sbx ls --json` non restituisce sandbox, l'applicazione **deve** mostrare "Nessuna sandbox" con il pulsante "Nuova sandbox".
- **R4.AC5** — **Se** una sandbox usa un agent diverso da `claude`, **allora** l'applicazione **deve** mostrarla con l'etichetta "Agent non gestito".
- **R4.AC6** — **Se** `sbx ls --json` fallisce, **allora** l'applicazione **deve** mantenere l'ultima lista ricevuta e mostrare l'errore insieme all'ora dell'ultimo aggiornamento riuscito.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["Schermata principale visibile"]) --> FOC{"Finestra con il focus?"}
    FOC -->|"no: R4.AC3"| PAUSE["Sospende l'aggiornamento"] --> FOC
    FOC -->|"sì: R4.AC2"| LS["sbx ls --json ogni 3 secondi"]
    LS --> OK{"Riuscito?"}
    OK -->|"no: R4.AC6"| KEEP["Mantiene l'ultima lista e mostra errore e ora"] --> FOC
    OK -->|"sì"| EMPTY{"Ci sono sandbox?"}
    EMPTY -->|"no: R4.AC4"| NONE["Nessuna sandbox e pulsante Nuova sandbox"] --> FOC
    EMPTY -->|"sì: R4.AC1"| LIST["Mostra nome, stato e workspace"]
    LIST --> AG{"Agent diverso da claude?"}
    AG -->|"sì: R4.AC5"| TAG["Etichetta Agent non gestito"] --> FOC
    AG -->|"no"| FOC
```

### Domande aperte

- Le sandbox con agent diverso da `claude`, create da terminale, vengono mostrate con un'etichetta e permettono solo stop e rimozione. L'alternativa è nasconderle.
- I nomi esatti dei campi di `sbx ls --json` (nome, stato, agent, workspace) vanno verificati sulle fixture.

## R5 — Dettaglio di una sandbox

**Stato:** da fare
**Ticket:** #7
**Priorità:** P1
**Obiettivo:** l'utente vede tutte le informazioni di una sandbox e può copiare il comando per aprire Claude nel proprio terminale.
**Fuori ambito:** aprire Claude dentro l'app; le porte (R9).

### Criteri di accettazione

- **R5.AC1** — **Quando** l'utente seleziona una sandbox nella lista, l'applicazione **deve** mostrare i dati restituiti da `sbx inspect <nome> --json`.
- **R5.AC2** — **Quando** l'utente preme "Copia comando per aprire Claude", l'applicazione **deve** copiare negli appunti `sbx run <nome>`.
- **R5.AC3** — **Se** `sbx inspect` fallisce perché la sandbox non esiste più, **allora** l'applicazione **deve** tornare alla lista e mostrare "La sandbox <nome> non esiste più".

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["L'utente seleziona una sandbox"]) --> I["sbx inspect NOME --json"]
    I --> EX{"Esiste ancora?"}
    EX -->|"no: R5.AC3"| BACK["Torna alla lista e mostra il messaggio"] --> F(["Fine"])
    EX -->|"sì: R5.AC1"| SHOW["Mostra il dettaglio"]
    SHOW -->|"Copia comando: R5.AC2"| COPY["Copia sbx run NOME negli appunti"] --> F
```

### Domande aperte

- nessuna

## R6 — Creazione di una sandbox Claude

**Stato:** da fare
**Ticket:** #8
**Priorità:** P0
**Obiettivo:** l'utente crea una sandbox per Claude da un modulo. Sceglie cartella di lavoro, modalità direct o clone, template, variabili d'ambiente e cartelle aggiuntive, senza conoscere la sintassi di `sbx create`.
**Fuori ambito:** altri agent; kit; sandbox senza cartella; avviare Claude dopo la creazione.

### Criteri di accettazione

- **R6.AC1** — **Quando** l'utente conferma il modulo "Nuova sandbox", l'applicazione **deve** eseguire `sbx create claude <cartella>` con le opzioni scelte.
- **R6.AC2** — **Dove** l'utente sceglie la modalità clone, l'applicazione **deve** aggiungere `--clone` al comando di creazione.
- **R6.AC3** — **Quando** l'utente apre l'elenco dei template nel modulo, l'applicazione **deve** mostrare i template restituiti da `sbx template ls --json`.
- **R6.AC4** — **Dove** l'utente sceglie un template, l'applicazione **deve** aggiungere `-t <template>` al comando di creazione.
- **R6.AC5** — **Dove** l'utente aggiunge variabili d'ambiente, l'applicazione **deve** passarle come `-e NOME=valore`, una per variabile.
- **R6.AC6** — L'applicazione **deve** mostrare accanto alle variabili d'ambiente l'avviso "Non inserire chiavi o password: usa i Segreti".
- **R6.AC7** — **Dove** l'utente aggiunge una cartella extra, l'applicazione **deve** passarla come argomento aggiuntivo nella forma `PATH[:TARGET][:ro]`, con `:ro` se l'utente la segna "sola lettura".
- **R6.AC8** — **Se** la cartella di lavoro o una cartella extra non esiste, **allora** l'applicazione **deve** disabilitare "Crea" e mostrare "La cartella non esiste" sul campo.
- **R6.AC9** — **Se** il nome di una variabile d'ambiente non rispetta `[A-Za-z_][A-Za-z0-9_]*`, **allora** l'applicazione **deve** disabilitare "Crea" e mostrare l'errore sul campo.
- **R6.AC10** — **Mentre** la creazione è in corso, l'applicazione **deve** mostrare un indicatore di avanzamento con il pulsante "Annulla".
- **R6.AC11** — **Quando** la creazione termina con successo, l'applicazione **deve** mostrare la nuova sandbox selezionata nella lista.
- **R6.AC12** — **Se** la creazione fallisce o viene annullata, **allora** l'applicazione **deve** mantenere i valori del modulo.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["L'utente apre Nuova sandbox"]) --> FORM["Modulo: cartella, modalità, template da sbx template ls: R6.AC3, variabili, cartelle extra"]
    FORM --> VAL{"Cartelle esistono e nomi variabili validi?"}
    VAL -->|"cartella mancante: R6.AC8"| E1["Errore sul campo, Crea disabilitato"] --> FORM
    VAL -->|"nome variabile non valido: R6.AC9"| E2["Errore sul campo, Crea disabilitato"] --> FORM
    VAL -->|"sì"| BUILD["sbx create claude CARTELLA con --clone, -t, -e, cartelle extra: R6.AC1-AC7"]
    BUILD --> PROG["Avanzamento con Annulla: R6.AC10"]
    PROG --> RES{"Esito"}
    RES -->|"fallita o annullata: R6.AC12"| KEEP["Mantiene il modulo e mostra l'errore"] --> FORM
    RES -->|"riuscita: R6.AC11"| SEL["Lista aggiornata con la nuova sandbox selezionata"] --> F(["Fine"])
```

### Domande aperte

- `sbx create` non ha output JSON. Per trovare la nuova sandbox, default: confrontare `sbx ls --json` prima e dopo. Alternativa: leggere il nome da stdout, se è stabile.
- Nome della sandbox: per ora lo sceglie `sbx`. Da verificare se `sbx create` ha un flag documentato per indicarlo.
- Le variabili `-e` finiscono negli argomenti del processo. Per questo c'è l'avviso di R6.AC6; l'alternativa è `--env-file` con un file temporaneo, ma scrive su disco.

## R7 — Stop e rimozione delle sandbox

**Stato:** da fare
**Ticket:** #11
**Priorità:** P0
**Obiettivo:** l'utente ferma o rimuove una sandbox con un clic. La rimozione chiede conferma, perché è irreversibile.
**Fuori ambito:** `sbx prune`; selezione multipla; rimozione di tutte le sandbox.

### Criteri di accettazione

- **R7.AC1** — **Quando** l'utente preme "Ferma" su una sandbox in esecuzione, l'applicazione **deve** eseguire `sbx stop <nome>`.
- **R7.AC2** — **Quando** l'utente preme "Rimuovi" su una sandbox, l'applicazione **deve** chiedere conferma mostrando il nome e la cartella del workspace della sandbox.
- **R7.AC3** — **Dove** la sandbox usa la modalità clone, la richiesta di conferma della rimozione **deve** avvisare che i commit non recuperati con `git fetch sandbox-<nome>` andranno persi.
- **R7.AC4** — **Quando** l'utente conferma la rimozione, l'applicazione **deve** eseguire `sbx rm -f <nome>`.
- **R7.AC5** — **Mentre** un'operazione su una sandbox è in corso, l'applicazione **deve** disabilitare i pulsanti di quella sandbox.
- **R7.AC6** — **Se** `sbx stop` o `sbx rm` falliscono, **allora** l'applicazione **deve** mostrare l'errore e la sandbox con lo stato restituito dal successivo `sbx ls --json`.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["L'utente sceglie un'azione"]) --> A{"Quale?"}
    A -->|"Ferma: R7.AC1"| STOP["sbx stop NOME"]
    A -->|"Rimuovi: R7.AC2"| CONF["Conferma con nome e workspace"]
    CONF --> CL{"Modalità clone?"}
    CL -->|"sì: R7.AC3"| WARN["Aggiunge l'avviso sui commit"] --> ASK
    CL -->|"no"| ASK{"Confermato?"}
    ASK -->|"no"| F(["Fine"])
    ASK -->|"sì: R7.AC4"| RM["sbx rm -f NOME"]
    STOP --> BUSY["Pulsanti della sandbox disabilitati: R7.AC5"]
    RM --> BUSY
    BUSY --> OK{"Riuscito?"}
    OK -->|"no: R7.AC6"| ERR["Mostra l'errore e lo stato da sbx ls"] --> F
    OK -->|"sì"| REF["Aggiorna la lista"] --> F
```

### Domande aperte

- Va verificato che `sbx inspect --json` esponga la modalità clone, necessaria per R7.AC3.

## R8 — Approvazioni di rete in attesa

**Stato:** da fare
**Ticket:** #12
**Priorità:** P0
**Obiettivo:** quando Claude in una sandbox è bloccato in attesa di un'approvazione di rete, l'utente riceve subito una notifica e risponde con un clic, anche se la finestra dell'app è chiusa.
**Fuori ambito:** modificare le regole di rete (R11); il log delle connessioni.

### Criteri di accettazione

- **R8.AC1** — **Quando** l'utente chiude la finestra, l'applicazione **deve** restare attiva con un'icona nella barra di sistema.
- **R8.AC2** — **Quando** l'utente sceglie "Esci" dal menu dell'icona nella barra di sistema, l'applicazione **deve** terminare.
- **R8.AC3** — **Mentre** l'applicazione è attiva, con o senza finestra aperta, l'applicazione **deve** leggere le approvazioni in attesa con `sbx policy approval ls --json` ogni 5 secondi.
- **R8.AC4** — **Quando** compare un'approvazione con un id non visto prima, l'applicazione **deve** mostrare una notifica di sistema con il nome della sandbox e l'host richiesto.
- **R8.AC5** — L'applicazione **deve** mostrare sull'icona nella barra di sistema il numero di approvazioni in attesa.
- **R8.AC6** — **Quando** l'utente fa clic sulla notifica, l'applicazione **deve** aprire la finestra sull'approvazione corrispondente.
- **R8.AC7** — **Quando** l'utente apre un'approvazione, l'applicazione **deve** mostrare come pulsanti le opzioni restituite da `sbx policy approval inspect <id> --json`.
- **R8.AC8** — **Quando** l'utente sceglie un'opzione, l'applicazione **deve** eseguire `sbx policy approval respond <id> --option <opzione>`.
- **R8.AC9** — **Se** la risposta fallisce, **allora** l'applicazione **deve** lasciare l'approvazione nella lista e mostrare l'errore.
- **R8.AC10** — **Se** l'approvazione non è più in attesa quando l'utente risponde, **allora** l'applicazione **deve** toglierla dalla lista e mostrare "Approvazione non più in attesa".
- **R8.AC11** — **Se** il sistema operativo nega il permesso per le notifiche, **allora** l'applicazione **deve** mostrare nella finestra l'avviso "Notifiche disattivate" con le istruzioni per riattivarle sull'OS corrente.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["App attiva, anche solo nella barra di sistema: R8.AC1"]) --> P["sbx policy approval ls --json ogni 5 secondi: R8.AC3"]
    P --> BADGE["Aggiorna il numero sull'icona: R8.AC5"]
    BADGE --> NEW{"Id mai visto?"}
    NEW -->|"no"| P
    NEW -->|"sì"| PERM{"Notifiche permesse?"}
    PERM -->|"no: R8.AC11"| NOPERM["Avviso Notifiche disattivate nella finestra"] --> P
    PERM -->|"sì: R8.AC4"| N["Notifica con sandbox e host"]
    N -->|"clic: R8.AC6"| OPEN["Apre l'approvazione"]
    OPEN --> INS["sbx policy approval inspect ID --json: opzioni come pulsanti, R8.AC7"]
    INS -->|"scelta: R8.AC8"| R["sbx policy approval respond ID --option OPZ"]
    R --> RES{"Esito"}
    RES -->|"non più in attesa: R8.AC10"| GONE["Toglie dalla lista e mostra il messaggio"] --> P
    RES -->|"altro errore: R8.AC9"| ERR["Lascia l'approvazione e mostra l'errore"] --> P
    RES -->|"riuscita"| P
```

### Domande aperte

- Intervallo di 5 secondi: è un compromesso tra reattività e consumo. Un'alternativa è 2 secondi con la finestra in primo piano e 5 senza.
- Avvio automatico al login dell'OS: non incluso per ora; potrebbe servire perché le notifiche arrivino sempre.
- Come si riconosce "non più in attesa" (R8.AC10): dal testo d'errore di `respond`, oppure ricontrollando `approval ls`. Da verificare sulle fixture.

## R9 — Porte pubblicate

**Stato:** da fare
**Ticket:** #16
**Priorità:** P1
**Obiettivo:** l'utente pubblica sull'host una porta di un servizio che gira nella sandbox, la apre nel browser e la rimuove, senza ricordare la sintassi `[[IP:]HOST:]SANDBOX[/PROTO]`.
**Fuori ambito:** l'indirizzo IP dell'host (si usa il default di `sbx`).

### Criteri di accettazione

- **R9.AC1** — **Quando** l'utente apre il dettaglio di una sandbox, l'applicazione **deve** mostrare le porte restituite da `sbx port ls <nome> --json`.
- **R9.AC2** — **Quando** l'utente conferma "Pubblica porta", l'applicazione **deve** eseguire `sbx port publish <nome> <spec>`. La spec è composta dalla porta della sandbox, dalla porta dell'host se indicata e dal protocollo scelto tra `tcp4` (default), `tcp`, `tcp6`, `udp`, `udp4`, `udp6`.
- **R9.AC3** — **Se** una porta non è un intero tra 1 e 65535, **allora** l'applicazione **deve** disabilitare "Pubblica" e mostrare l'errore sul campo.
- **R9.AC4** — **Se** `sbx port publish` fallisce, **allora** l'applicazione **deve** mantenere i valori del modulo e mostrare l'errore di `sbx`.
- **R9.AC5** — **Quando** l'utente preme "Apri nel browser" su una porta TCP, l'applicazione **deve** aprire `http://localhost:<porta host>` nel browser di sistema.
- **R9.AC6** — **Quando** l'utente preme "Rimuovi" su una porta, l'applicazione **deve** eseguire `sbx port unpublish <nome> <spec>`.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["Dettaglio sandbox"]) --> L["sbx port ls NOME --json: R9.AC1"]
    L --> A{"Azione"}
    A -->|"Pubblica"| V{"Porte tra 1 e 65535?"}
    V -->|"no: R9.AC3"| E1["Errore sul campo, Pubblica disabilitato"] --> A
    V -->|"sì: R9.AC2"| PUB["sbx port publish NOME SPEC"]
    PUB --> OK{"Riuscito?"}
    OK -->|"no: R9.AC4"| E2["Mantiene il modulo e mostra l'errore"] --> A
    OK -->|"sì"| L
    A -->|"Apri nel browser: R9.AC5"| BR["Apre http://localhost:PORTA"] --> F(["Fine"])
    A -->|"Rimuovi: R9.AC6"| UN["sbx port unpublish NOME SPEC"] --> L
```

### Domande aperte

- "Apri nel browser" è offerto solo per le porte TCP e usa sempre `http`. L'alternativa è chiedere http o https.

## R10 — Chiave Anthropic e segreti

**Stato:** da fare
**Ticket:** #17
**Priorità:** P1
**Obiettivo:** l'utente configura la chiave con cui Claude accede ai modelli. La chiave viene iniettata dal proxy di `sbx` e non viene mai mostrata né salvata dall'app.
**Fuori ambito:** segreti dinamici (`--ref`, `--command`); segreti custom (`set-custom`); segreti di registry; `sbx secret import`.

### Criteri di accettazione

- **R10.AC1** — **Quando** l'utente apre "Segreti", l'applicazione **deve** mostrare i segreti restituiti da `sbx secret ls --json` con servizio e ambito (globale o sandbox), senza valori.
- **R10.AC2** — **Quando** l'utente salva la chiave Anthropic, l'applicazione **deve** eseguire `sbx secret set <servizio Anthropic> --password-stdin` e scrivere la chiave solo su stdin.
- **R10.AC3** — **Dove** l'utente sceglie come ambito una sandbox, l'applicazione **deve** aggiungere `--sandbox <nome>` ai comandi `sbx secret set` e `sbx secret rm`.
- **R10.AC4** — **Se** il campo della chiave è vuoto, **allora** l'applicazione **deve** disabilitare "Salva".
- **R10.AC5** — **Se** `sbx secret set` fallisce, **allora** l'applicazione **deve** mostrare l'errore di `sbx` senza mostrare la chiave.
- **R10.AC6** — **Quando** il salvataggio della chiave termina, con o senza errore, l'applicazione **deve** svuotare il campo della chiave.
- **R10.AC7** — **Quando** l'utente conferma la rimozione di un segreto, l'applicazione **deve** eseguire `sbx secret rm <servizio> -f`.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["L'utente apre Segreti"]) --> L["sbx secret ls --json, senza valori: R10.AC1"]
    L --> A{"Azione"}
    A -->|"Salva chiave"| EMPTY{"Campo vuoto?"}
    EMPTY -->|"sì: R10.AC4"| DIS["Salva disabilitato"] --> A
    EMPTY -->|"no: R10.AC2, R10.AC3"| SET["sbx secret set SERVIZIO --password-stdin, chiave su stdin"]
    SET --> OK{"Riuscito?"}
    OK -->|"no: R10.AC5"| ERR["Mostra l'errore senza la chiave"] --> CLR
    OK -->|"sì"| CLR["Svuota il campo: R10.AC6"] --> L
    A -->|"Rimuovi: R10.AC7"| RM["sbx secret rm SERVIZIO -f"] --> L
```

### Domande aperte

- Nome esatto del servizio Anthropic in `sbx secret set` e conferma che `--password-stdin` vale per i token di servizio e non solo per i registry: da verificare sulla CLI reale.
- Abbonamento Claude (Pro/Max) invece della chiave API: da capire se `sbx secret set --oauth` lo copre e se serve nell'MVP.

## R11 — Regole di rete

**Stato:** da fare
**Ticket:** #18
**Priorità:** P1
**Obiettivo:** l'utente vede quali host le sandbox possono raggiungere e aggiunge o rimuove regole di permesso e di blocco, globali o per una sandbox, senza scrivere comandi.
**Fuori ambito:** regole HTTP con metodo, percorso o query; `sbx policy init` e `reset`; log delle connessioni; simulatore `policy check`.

### Criteri di accettazione

- **R11.AC1** — **Quando** l'utente apre "Regole di rete", l'applicazione **deve** mostrare le regole restituite da `sbx policy ls --json`, con decisione, risorsa, ambito e origine.
- **R11.AC2** — **Quando** l'utente aggiunge una regola, l'applicazione **deve** eseguire `sbx policy allow network <host>` o `sbx policy deny network <host>` secondo la decisione scelta.
- **R11.AC3** — **Dove** l'utente sceglie come ambito una sandbox, l'applicazione **deve** aggiungere `--sandbox <nome>` ai comandi di aggiunta e di rimozione della regola.
- **R11.AC4** — **Se** l'host è vuoto o contiene spazi, **allora** l'applicazione **deve** disabilitare "Aggiungi" e mostrare l'errore sul campo.
- **R11.AC5** — **Quando** l'utente conferma la rimozione di una regola, l'applicazione **deve** eseguire `sbx policy rm network --resource <host> -f`.
- **R11.AC6** — **Se** una regola ha origine `org` o `kit`, **allora** l'applicazione **deve** mostrarla senza il pulsante di rimozione.
- **R11.AC7** — L'applicazione **deve** mostrare accanto al modulo di aggiunta la nota "Le regole di blocco hanno sempre precedenza su quelle di permesso".
- **R11.AC8** — **Se** l'aggiunta o la rimozione falliscono, **allora** l'applicazione **deve** mostrare l'errore di `sbx` e la lista restituita dal successivo `sbx policy ls --json`.

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["L'utente apre Regole di rete"]) --> L["sbx policy ls --json: R11.AC1"]
    L --> RO{"Origine org o kit?"}
    RO -->|"sì: R11.AC6"| NORM["Riga senza Rimuovi"] --> A
    RO -->|"no"| A{"Azione"}
    A -->|"Aggiungi"| V{"Host valido?"}
    V -->|"no: R11.AC4"| E1["Errore sul campo, Aggiungi disabilitato"] --> A
    V -->|"sì: R11.AC2, R11.AC3"| ADD["sbx policy allow o deny network HOST, con --sandbox se serve"]
    A -->|"Rimuovi: R11.AC5"| RM["sbx policy rm network --resource HOST -f"]
    ADD --> OK{"Riuscito?"}
    RM --> OK
    OK -->|"no: R11.AC8"| ERR["Mostra l'errore e ricarica la lista"] --> L
    OK -->|"sì"| L
```

### Domande aperte

- Rimozione per `--resource` oppure per `--id`: `--id` è più preciso se `policy ls --json` restituisce l'id. Da decidere sulle fixture.
- Protocollo: per ora il default di `sbx` (tcp per allow, tcp+udp per deny). Scegliere il protocollo va fuori dall'MVP.

## R12 — Informazioni, marchi e telemetria di sbx

**Stato:** da fare
**Ticket:** #19
**Priorità:** P1
**Obiettivo:** l'app dichiara di non essere affiliata a Docker e rispetta le linee guida sui marchi. L'utente sa che `sbx` invia telemetria e può disattivarla.
**Fuori ambito:** le altre impostazioni di `sbx`; la telemetria dell'app, che non esiste.

### Criteri di accettazione

- **R12.AC1** — L'applicazione **deve** mostrare nella schermata "Informazioni" il testo "sandbox-gui non è affiliato, approvato né sponsorizzato da Docker, Inc." e la legenda "Docker and the Docker logo are trademarks or registered trademarks of Docker, Inc. in the United States and/or other countries."
- **R12.AC2** — L'applicazione **deve** mostrare nella schermata "Informazioni" la versione di sandbox-gui e quella di `sbx` rilevata.
- **R12.AC3** — **Quando** l'utente apre le preferenze, l'applicazione **deve** mostrare se la telemetria di `sbx` è attiva, letta con `sbx settings get telemetry.disabled --json`.
- **R12.AC4** — **Quando** l'utente cambia l'interruttore della telemetria, l'applicazione **deve** eseguire `sbx settings set telemetry.disabled true` oppure `false`, secondo la scelta.
- **R12.AC5** — **Se** la lettura dello stato della telemetria fallisce, **allora** l'applicazione **deve** disabilitare l'interruttore e mostrare "Stato della telemetria non disponibile".

### Flusso (approssimato)

```mermaid
flowchart TD
    S(["L'utente apre le preferenze"]) --> G["sbx settings get telemetry.disabled --json: R12.AC3"]
    G --> OK{"Lettura riuscita?"}
    OK -->|"no: R12.AC5"| DIS["Interruttore disabilitato e messaggio"] --> F(["Fine"])
    OK -->|"sì"| SW["Mostra l'interruttore"]
    SW -->|"cambio: R12.AC4"| SET["sbx settings set telemetry.disabled true o false"] --> G
    I(["L'utente apre Informazioni"]) --> INFO["Dichiarazione di non affiliazione e legenda: R12.AC1, versioni: R12.AC2"] --> F
```

### Domande aperte

- Il testo di non affiliazione è un default. Se il progetto viene pubblicato, conviene verificarlo con trademark@docker.com insieme al nome.

## Fuori dall'MVP (da specificare più avanti)

- Pulsante "Apri Claude nel terminale di sistema" (`sbx run` in un terminale esterno).
- Terminale integrato.
- Log delle connessioni (`sbx policy log`), simulatore (`sbx policy check`), regole HTTP, `sbx policy init` e `reset`.
- Template: salvataggio, caricamento, rimozione, prune.
- Impostazioni generiche di `sbx` generate da `sbx settings ls --json`.
- Pagina Salute: `sbx diagnose`, log del daemon, `sbx df`, `sbx reset`.
- `sbx prune`, selezione multipla.
- MCP, kit, skills, env (`sbx mcp`, `kit`, `skills`, `env`).
- Login dentro l'app.
- Avvio automatico al login dell'OS.
