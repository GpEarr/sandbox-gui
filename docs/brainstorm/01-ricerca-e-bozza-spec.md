# GUI per Docker Sandboxes (`sbx`): ricerca e bozza di spec

> Stato: brainstorming, 2026-12-07. Fonti: documentazione ufficiale Docker (link in fondo).
> Questo documento non è una consulenza legale.

## 1. Cosa stiamo wrappando

**Docker Sandboxes** è il prodotto Docker che fa girare agent di coding (Claude, Codex, Copilot, Cursor, Devin, docker-agent, Droid, Kiro, OpenCode, shell) in microVM isolate, con proxy di rete, iniezione dei segreti e policy.
Lo strumento è la **CLI standalone `sbx`**. Il vecchio `docker sandbox` di Docker Desktop è deprecato.

Fatti che condizionano il design:

- **`sbx` gira sull'host**, non dentro la sandbox, quindi la GUI è un'app desktop per l'host (macOS / Windows / Linux).
- **Esiste già `sbx tui`**, una dashboard interattiva da terminale. È il riferimento minimo da superare: la GUI deve valere più della TUI.
- **Non c'è un'API locale documentata.** La reference cita "direct Unix socket access", ma non dà né il path né gli endpoint. Il daemon (`sbx daemon …`) espone solo status, log e log-level via CLI. → **Per il locale l'unico contratto supportato è la CLI.**
- **C'è un'API REST + SDK TypeScript (`@docker/sandboxes`), ma solo per il cloud.** È marcata *"experimental. Features, interfaces, and behavior may change"*. Richiede un abbonamento Docker Agentic Platform e un'autenticazione OAuth o PAT.
- **Output machine-readable parziale.** `--json` / `--format json|yaml` esiste per i comandi di lettura (`ls`, `inspect`, `port ls`, `policy ls/log`, `secret ls`, `settings ls/get`, `template ls`, `daemon status`, `version`, `df`, `diagnose`, `policy approval ls`). Manca per le mutazioni (`run`, `create`, `exec`, `cp`, `secret set`, `policy allow/deny`, …): per quelle si usano exit code e stderr. **Gli schemi JSON non sono documentati.**
- Flag globali utili alla GUI: `--no-input` (mai prompt), `--cloud`, `-D`.

## 2. Licenza e ToS: cosa possiamo e non possiamo fare

### Sintesi

| Tema | Cosa dicono le fonti | Impatto sulla GUI |
|---|---|---|
| Licenza del binario `sbx` | **Proprietaria**: *"Copyright © 2026 Docker Inc. All rights reserved."* Nessun diritto di redistribuzione. | ❌ **Non includere `sbx` nell'installer.** L'utente lo installa dai canali ufficiali (brew `docker/tap/sbx`, winget `Docker.sbx`, apt `docker-sbx`). La GUI lo rileva e guida l'installazione. |
| Costo d'uso locale | FAQ: *"The sbx CLI and local sandbox compute are free to use, including for commercial and professional work."* | ✅ Nessun ostacolo per gli utenti della GUI. |
| Cloud | Pay-as-you-go ($0.07–1.12/h) + piano Agentic Platform. | Le funzioni cloud sono opzionali e vanno dietro un toggle. |
| Wrapping / automazione della CLI | **Nessuna clausola** lo vieta o lo permette esplicitamente. ToU: automazione ammessa *"through documented APIs and within published limits"*. | ✅ Rischio basso se usiamo **solo comandi e flag documentati**. |
| Reverse engineering / interfacce non documentate | SSA §5.1 vieta il reverse engineering. ToU vieta l'accesso ad *"administrative interfaces except through interfaces provided by Docker"*. | ❌ **Non usare il socket del daemon né endpoint non documentati.** Niente sniffing del protocollo interno. |
| Prodotti concorrenti | Vietato *"build … a product or service intended to compete with Docker's Services"*. | ⚠️ Posizionare la GUI come **client/companion** di `sbx`, mai come runtime alternativo o servizio hosted. |
| Marchi | "Docker" solo come aggettivo e in uso referenziale. **Non** nel nome del prodotto, nel dominio o nel logo. Niente balena. *"Apache 2.0 license does not provide any license or right to use any of the Docker Marks."* | ⚠️ **Il nome attuale `dockerr-sandbox-gui` è a rischio se il progetto viene pubblicato.** Serve un nome proprio, più una dicitura tipo "a desktop client for Docker Sandboxes", il disclaimer di non affiliazione e la legenda dei marchi. |
| Telemetria | `sbx` invia dati d'uso (comando, esito, OS, username). Si disattiva con `sbx settings set telemetry.disabled true`. | La GUI lo dichiara e offre il toggle nelle impostazioni. |
| Rate limit Hub | Account free: 100 pull/ora. | Evitare pull automatici o polling verso Hub; il polling locale di `sbx ls` è un'altra cosa. |

### Zone grigie da chiarire (se il progetto va pubblico)

1. Non è chiaro quale accordo (SSA o ToU) governi il binario gratuito di `sbx`.
2. Le frasi "for Docker Sandboxes" e "compatible with" non sono citate esplicitamente nelle linee guida sui marchi.
3. L'uso commerciale locale è confermato solo dalla FAQ e da post di terzi sul forum, non da un testo contrattuale.

→ Se la GUI va distribuita pubblicamente: email a **trademark@docker.com** per il nome e, facoltativamente, a Legal per un ok scritto sul wrapping. Per uso personale o interno il rischio è trascurabile.

## 3. Mappa comandi → funzioni GUI

Legenda: **J** = output JSON documentato · **TTY** = interattivo · **Exp** = sperimentale · **☁** = supporta `--cloud`

### 3.1 Sandbox (core)

| Area GUI | Comandi | Note di implementazione |
|---|---|---|
| Lista sandbox (home) | `sbx ls --json` J ☁ | Polling ogni ~2–3 s (non c'è uno stream di eventi documentato). |
| Dettaglio sandbox | `sbx inspect <s> --json` J ☁ | |
| Nuova sandbox (wizard) | `sbx create AGENT [PATH…]` ☁, `sbx run …` TTY | Campi: agent, workspace (+ mount extra `PATH[:TARGET][:ro]`), modalità **direct/clone** (fissata alla creazione), template `-t`, env `-e/--env-file`, kit (Exp). Senza JSON: rileggere con `ls`. |
| Apri agent / terminale | `sbx run <s>` TTY, `sbx exec -it <s> sh` TTY, `sbx attach` (solo ☁) | **Serve un terminale integrato** (PTY + xterm.js). È il valore principale rispetto alla TUI. |
| Stop / Rimuovi / Prune | `sbx stop` J, `sbx rm [-f]` J, `sbx prune --dry-run` J | Conferma nella GUI, poi `-f` / `--no-input`. Il dry-run fa da anteprima. |
| File | `sbx cp SRC DST` ☁ | Drag & drop da e verso la sandbox. |
| Porte | `sbx port ls/publish/unpublish --json` J ☁ | Tabella, "apri nel browser", spec `[[IP:]HOST:]SANDBOX[/proto]`. |
| Sposta locale↔cloud | `sbx move --to local\|cloud [--ttl]` | Solo se il cloud è attivo. |
| TTL cloud | `sbx ttl [+DUR] <s> --json` J (solo ☁) | Countdown nella card della sandbox. |
| Spazio disco | `sbx df -v --json` J | |

### 3.2 Sicurezza di rete (punto di forza per una GUI)

| Area GUI | Comandi | Note |
|---|---|---|
| **Inbox approvazioni** | `sbx policy approval ls --json` J, `inspect`, `respond <id> --option <opt>` | **Funzione killer**: notifica desktop quando un agent è bloccato in attesa di un'approvazione, con risposta in un clic. Oggi richiede tre comandi. |
| Regole | `sbx policy ls [--wide] --json` J, `allow/deny network` (+ `--method/--path/--query/--protocol/--sandbox`), `rm network`, `init allow-all\|balanced\|deny-all`, `reset`, `refresh` | Editor visuale; distingue `--source local\|org\|kit` (le regole org sono in sola lettura). |
| Log connessioni | `sbx policy log [s] --json` J | Tabella filtrabile e "crea regola da questa riga". |
| Simulatore | `sbx policy check network\|http … --json` J | "Questa URL passerebbe?" |

### 3.3 Segreti, template, impostazioni, sistema

| Area GUI | Comandi | Note |
|---|---|---|
| Segreti | `sbx secret ls --json` J, `set` (`--password-stdin`, `-t`, `--oauth`, `--ref op://…`, `--command`), `rm`, `import`, `set-custom` (Exp) | **Mai passare il token in argv** (finisce nella process list): usare `--password-stdin`. La GUI non conserva i segreti. |
| Template | `sbx template ls/inspect/rm/prune --json` J, `save`, `load` | Avviso: un template cattura anche i segreti scritti su disco. |
| Impostazioni | `sbx settings ls/get --json` J, `set`, `unset` | Form generato da `settings ls --json`, che include tipo, default e descrizione: **si autogenera**. |
| Account | `sbx login` (browser/TTY), `sbx logout -y` | |
| Daemon / diagnostica | `sbx daemon status --json` J, `start/stop/restart`, `logs --follow -n`, `log-level set`, `sbx diagnose --json`, `sbx version --json`, `sbx reset` | Pagina "Salute": stato del daemon, versione, diagnose, log in streaming. |

### 3.4 Fuori dal primo giro (pagine non ancora lette in dettaglio)

`sbx mcp …`, `sbx kit …` (Exp), `sbx skills …` (Exp), `sbx env …` (Exp, `sbxenv.yaml`), `sbx schedule …` (☁), `sbx volume …` (☁), `sbx setup ssh` (Exp).

## 4. Architettura: opzioni

**Principio:** la GUI è un *client della CLI*. Esegue `sbx` come processo figlio con argomenti in array (mai via shell), usa `--json` e `--no-input` ovunque possibile, e apre un PTY per i comandi TTY.

| Opzione | Pro | Contro |
|---|---|---|
| **A. Tauri v2** (Rust + webview, UI React/Svelte + xterm.js, PTY via `portable-pty`) | Binari piccoli (~10 MB), buona sicurezza (capability allowlist), multipiattaforma. | Rust nel backend; WebKitGTK su Linux a volte capriccioso. |
| **B. Electron** (+ `node-pty`, xterm.js) | Stack JS unico; `node-pty` è molto maturo (usato da VS Code); può usare direttamente l'SDK `@docker/sandboxes` per il cloud. | Pesante (~150 MB); più superficie di attacco. |
| **C. Wails** (Go + webview) | Go è lo stesso linguaggio dell'ecosistema Docker; binari piccoli. | Ecosistema PTY e terminale meno battuto. |
| D. Web app locale (server + browser) | Zero packaging. | Peggiore integrazione con l'OS (notifiche, tray); serve un server locale da proteggere. |

**Proposta iniziale:** **Tauri v2 + React/TS + xterm.js**. Le funzioni cloud passano dalla CLI con `--cloud` (che è documentata e stabile quanto il resto), non dall'API REST sperimentale.

Moduli principali:

- **`SbxRunner`**: spawn, timeout, cancellazione, `--no-input`, cattura di exit code e stderr, log dei comandi eseguiti ("mostra comando equivalente" nella UI, utile anche per imparare la CLI).
- **`SbxAdapter`**: parsing JSON tollerante (campi sconosciuti ignorati), test di contratto su fixture per versione, controllo di versione minima via `sbx version --json`.
- **`Poller`**: aggiornamento di `ls`, `approval ls` e `daemon status` con backoff; polling sospeso quando la finestra non è in primo piano.
- **`TerminalHost`**: PTY più xterm.js, tab per sandbox.
- **Notifiche e tray**: approvazioni in attesa, sandbox ferma o in errore, TTL cloud in scadenza.

## 5. Rischi tecnici

1. **Schemi JSON non documentati**: possono cambiare tra versioni. → Fixture per versione, parsing difensivo, banner "versione di sbx non testata".
2. **Niente stream di eventi**: polling obbligatorio. Va contenuto per CPU e batteria.
3. **CLI giovane e in rapida evoluzione** (feature introdotte in v0.39, v0.42, v0.48, molte sperimentali). → Feature flag legati alla versione rilevata.
4. **Windows**: named pipe, PTY via ConPTY, percorsi. Va testato presto.
5. **Sicurezza della GUI stessa**: è un pannello di controllo per policy e segreti. Niente segreti in argv o nei log, niente shell injection, webview senza accesso remoto.

## 6. Bozza di scope

**MVP (v0.1): "meglio della TUI per l'uso quotidiano"**

- Rilevamento e installazione guidata di `sbx`, stato del login e del daemon
- Lista sandbox + dettaglio + stop/rm/prune
- Wizard di creazione (agent, workspace, direct/clone, template, env)
- Terminale integrato (`run` / `exec -it`)
- **Inbox approvazioni di rete con notifiche desktop**
- Porte (ls/publish/unpublish + "apri")
- Vista "comando equivalente"

**v0.2:** editor delle policy più log connessioni e check; segreti; template; impostazioni autogenerate; pagina Salute (diagnose, log del daemon).

**v0.3+:** cloud (`--cloud`, move, TTL), MCP, kit, env, skills.

## 7. Decisioni prese (2026-12-08)

- **Nome:** progetto rinominato, senza "Docker" nel nome.
- **Piattaforme:** Linux, macOS e Windows, tutte nell'MVP.
- **Solo sandbox locali:** niente `--cloud`, `move`, `ttl`, `schedule`, `volume` né API/SDK cloud. La sezione 3.4 e le parti ☁ escono dallo scope.
- **Solo Claude:** agent fisso a `claude`; il wizard non chiede l'agent.
- **Niente `sbx run` / terminale integrato per ora:** l'MVP è un pannello di gestione e non apre sessioni Claude. Il terminale integrato esce dall'MVP della sezione 6.
- **Nome del repository:** `sandbox-gui`.
- **Stack: Tauri v2 + React/TypeScript** (frontend con pnpm e Vitest, backend in Rust). Le alternative sono in [02-opzioni-tecnologiche.md](02-opzioni-tecnologiche.md).
- **Processo di sviluppo:** spec-driven. I requisiti EARS stanno in `docs/spec.md`; la configurazione è in `CLAUDE.md`.

## 8. Domande aperte (storico del primo giro)

1. **Pubblico e distribuzione**: tool personale o interno, oppure progetto open source pubblico? Da questo dipendono nome, marchi e contatto con Docker.
2. **Piattaforme prioritarie**: quale OS usi tu? Solo uno per l'MVP o tutti e tre da subito?
3. **Stack**: va bene Tauri + React, o preferisci uno stack che conosci già (Electron, Go/Wails, …)?
4. **Cloud**: ti serve nel MVP o si rimanda?
5. **Agent principale**: usi soprattutto Claude? Integrazioni specifiche (sessioni multiple, pannelli dedicati)?
6. **Nome del progetto**: rinominiamo il repo togliendo "docker" (es. *Sandbox Deck*, *Burrow*, *Hatchery*)?

## Fonti

- CLI reference: https://docs.docker.com/reference/cli/sbx/
- Panoramica e uso: https://docs.docker.com/ai/sandboxes/ · https://docs.docker.com/ai/sandboxes/usage/ · https://docs.docker.com/ai/sandboxes/cloud/usage/
- FAQ (prezzi, telemetria): https://docs.docker.com/ai/sandboxes/faq/
- Sandboxes API/SDK (cloud, sperimentale): https://docs.docker.com/ai/sandboxes-api/ · https://docs.docker.com/reference/api/sandboxes/latest/
- Licenza del binario: https://github.com/docker/sbx-releases
- Subscription Service Agreement: https://www.docker.com/legal/docker-subscription-service-agreement
- Terms of Use: https://docker.com/legal/docker-terms-use
- Linee guida sui marchi: https://www.docker.com/legal/trademark-guidelines/
- Prezzi: https://www.docker.com/pricing
- Thread forum sull'uso commerciale: https://forums.docker.com/t/docker-sandbox-pricing-unclear/151790
