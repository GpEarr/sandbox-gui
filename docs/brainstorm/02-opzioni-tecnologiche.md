# Opzioni tecnologiche

> Stato: brainstorming, 2026-12-08. Segue [01-ricerca-e-bozza-spec.md](01-ricerca-e-bozza-spec.md).

## Aggiornamento (2026-12-08): `sbx run` e terminale integrato fuori scope

La GUI per ora **non apre sessioni Claude** (niente `sbx run`, `exec -it`, `attach`). Le conseguenze:

- **Il requisito del PTY/ConPTY sparisce.** Era l'unico criterio che distingueva davvero gli stack.
- Resta solo questo: lanciare `sbx` come processo figlio (argomenti in array, stdout/stderr/exit code, stdin per `--password-stdin`), interpretare il JSON e mostrare form e tabelle. Più notifiche desktop, tray e auto-update.
- **`sbx create claude …` non è interattivo**, quindi la creazione delle sandbox resta nell'MVP.
- Punto da verificare: **`sbx login`** è interattivo per default. Bisogna capire se la GUI può catturare l'URL o il codice del device flow e aprire il browser, oppure se deve chiedere all'utente di lanciarlo da terminale.

**Nuova valutazione:**

| | Tauri v2 | Electron | Wails v2 | Qt (PySide6) / Avalonia / Compose / Flutter |
|---|---|---|---|---|
| Rischio tecnico | Basso: il rischio su WebKitGTK riguardava solo xterm.js | Basso | Basso | Basso: ora tornano tutti in gioco |
| Peso | ~10 MB | ~120 MB, **senza più il vantaggio di `node-pty`** | ~15 MB | 20–120 MB |
| Plus | **Plugin `shell` con allowlist: la webview può lanciare solo `sbx`, con argomenti validati.** Plugin ufficiali per notifiche, tray e updater. | Ecosistema JS | Go | Interfaccia nativa |

**Nuova raccomandazione: Tauri v2 + React/TypeScript**, senza bisogno dello spike del terminale. Electron perde la sua ragione d'essere. Wails v2 resta valido solo se preferisci Go. Il pulsante "Apri Claude nel terminale di sistema" (che lancia `sbx run <sandbox>` in un terminale esterno) diventa un'eventuale aggiunta futura e non entra nell'MVP.

Le sezioni qui sotto restano come storico della prima valutazione.

## Vincoli decisi

- **Piattaforme:** Linux, macOS e Windows, tutte e tre nell'MVP.
- **Solo sandbox locali.** Nessun `--cloud`, nessuna API REST o SDK cloud. L'unica interfaccia è la CLI `sbx`.
- **Solo Claude come agent.** Il wizard non chiede l'agent, che è fisso a `claude`.
- **Nome senza "Docker".**

## Cosa deve fare lo stack (requisiti tecnici)

Due capacità decidono la scelta. Il resto (lista, form, tabelle) lo sanno fare tutti gli stack.

1. **Processi figli verso `sbx`.** Lo stack deve lanciare `sbx` con gli argomenti in array, cioè senza passare da una shell. Deve anche leggere stdout/stderr ed exit code, scrivere su stdin (`--password-stdin`) e poter interrompere un comando.
2. **Un terminale integrato all'altezza di Claude Code.** `sbx run <sandbox>` apre l'interfaccia testuale di Claude Code, che richiede:
   - true color, Unicode ed emoji;
   - resize corretto;
   - bracketed paste e Shift+Enter;
   - incolla di immagini e link cliccabili, utili.

   Questo richiede un **PTY reale su tutti e tre gli OS**. Su Windows significa **ConPTY**, ed è il punto più delicato.

Da avere ma non decisivi: notifiche desktop (approvazioni di rete), icona nella system tray, auto-update, firma del codice.

## Confronto

| | **A. Tauri v2** | **B. Electron** | **C. Wails** | **D. Compose Multiplatform** | **E. Flutter desktop** |
|---|---|---|---|---|---|
| Linguaggio backend | Rust | TypeScript (Node) | Go | Kotlin (JVM) | Dart |
| Interfaccia grafica | Web (React/Svelte/Solid) | Web | Web | Nativa Compose | Nativa Flutter |
| Terminale | xterm.js | xterm.js | xterm.js | **JediTerm** (il terminale di IntelliJ) | xterm.dart |
| PTY | `portable-pty` (dal terminale WezTerm; ConPTY incluso) | **`node-pty`** (VS Code; ConPTY incluso) | `creack/pty` (solo Unix) + una libreria ConPTY separata, oppure `go-pty` | **`pty4j`** (IntelliJ; ConPTY incluso) | `flutter_pty` |
| Claude Code già usato in produzione su questo stack | Parziale. xterm.js è lo stesso di VS Code, ma su Linux gira in WebKitGTK. | **Sì.** È esattamente il terminale integrato di VS Code. | Parziale. Stessa situazione di Tauri su Linux. | **Sì.** È il terminale degli IDE JetBrains. | No, poco usato in questo ruolo. |
| Webview / runtime | Quella dell'OS: WebView2 (Windows), WKWebView (macOS), **WebKitGTK (Linux)** | Chromium incluso | Quella dell'OS, come Tauri | JVM inclusa (jlink) | Motore Flutter |
| Dimensione installer (ordine di grandezza) | ~5–15 MB | ~80–150 MB | ~10–20 MB | ~60–120 MB | ~20–40 MB |
| RAM a riposo | Bassa | Alta | Bassa | Media o alta | Media |
| Maturità | v2 stabile dall'ottobre 2024 | Molto alta | **v2 stabile; v3 in beta** (multi-finestra, tray migliore) | Stabile su desktop | Stabile su desktop |
| Notifiche, tray, updater | Plugin ufficiali | Integrati o `electron-updater` | Tray e notifiche: v3 meglio di v2; updater da verificare | Notifiche e tray sì; updater a mano | Plugin della community |
| Sicurezza | Ottima: capability e allowlist dei comandi | Va configurata con cura (contextIsolation, niente nodeIntegration) | Buona | Buona: niente webview | Buona |
| Rischio principale | Prestazioni di xterm.js su WebKitGTK (Linux) | Peso dell'app | v3 non ancora stabile; ConPTY più artigianale | Toolchain JVM, look meno "web" | Terminale poco collaudato con Claude Code |

### Scartate subito

- **Qt (C++ o PySide):** `QTermWidget` non supporta Windows.
- **Avalonia / .NET MAUI:** non c'è un controllo terminale maturo multipiattaforma.
- **Web app locale nel browser:** integrazione con l'OS scarsa (notifiche, tray) e un server locale da proteggere.

## Una scelta trasversale: terminale integrato o esterno

Si può anche **non integrare il terminale**. Il pulsante "Apri Claude" lancerebbe `sbx run <sandbox>` nel terminale di sistema: Terminal.app o iTerm su macOS, Windows Terminal su Windows, quello di default su Linux.

- **Pro:** sparisce il problema del PTY. Va bene qualsiasi stack, anche uno molto semplice, e la fedeltà di Claude Code è perfetta perché gira nel terminale vero dell'utente.
- **Contro:** l'esperienza è meno integrata, niente tab nella GUI e niente vista "sandbox più sessione Claude" affiancate. In più, rilevare il terminale giusto su Linux è fragile.

Suggerimento: **integrato come default, "apri nel terminale esterno" come seconda opzione.** È economico da aggiungere e fa da rete di sicurezza.

## Raccomandazione

Due candidati reali: **Tauri v2** ed **Electron**. Possono usare **lo stesso frontend** (React + TypeScript + xterm.js), quindi la scelta è in buona parte reversibile. Basta tenere il backend dietro un'interfaccia sottile: `spawnSbx`, `openPty`, `notify`.

- **Electron** se la priorità è **ridurre il rischio sul terminale**. `node-pty` + xterm.js è la combinazione su cui milioni di persone usano già Claude Code dentro VS Code, su tutti e tre gli OS. Il costo è un'app pesante.
- **Tauri v2** se contano **leggerezza e sicurezza** e il Rust nel backend non spaventa. Il rischio da verificare è xterm.js con Claude Code su Linux/WebKitGTK.

**Proposta:** partire con **Tauri v2** e fare prima uno **spike di 1–2 giorni**. Lo spike è una finestra con xterm.js che esegue `sbx run claude` su Linux, macOS e Windows, e controlla:

- colori e rendering;
- resize;
- incolla di testo lungo e di immagini;
- Shift+Enter;
- latenza dell'input;
- uso di CPU con output intenso.

Se su WebKitGTK va male, si passa a Electron senza riscrivere l'interfaccia.

**Compose + JediTerm** è la terza via, solida se preferisci Kotlin o la JVM. **Wails** conviene solo se Go è il tuo linguaggio principale, e meglio aspettare la v3 stabile.

## Costi comuni a qualunque scelta

- **CI:** GitHub Actions con una matrice `ubuntu` / `macos` / `windows` per build e test. Per Linux: AppImage più `.deb`/`.rpm`. Per Windows: MSI/NSIS.
- **Firma del codice:**
  - **macOS:** account Apple Developer (99 $/anno) per firmare e notarizzare. Senza, Gatekeeper blocca l'app.
  - **Windows:** certificato di firma (es. Azure Trusted Signing), altrimenti compare l'avviso di SmartScreen.
  - Per uso interno o dei primi tester se ne può fare a meno.
- **Test:**
  - parser JSON di `sbx` testati su fixture salvate;
  - un "fake `sbx`" (script che restituisce le fixture) per i test end-to-end della GUI senza sandbox reali;
  - pochi smoke test su macchine vere con `sbx` installato.

## Da decidere

1. Quali linguaggi conosci o preferisci (Rust, TypeScript, Go, Kotlin)?
2. Il peso dell'app (~10 MB contro ~120 MB) ti importa?
3. Terminale integrato come default: confermi?
4. Frontend: React, Svelte o Solid? Se non hai preferenze propongo React, che ha l'ecosistema più ampio di componenti.

## Fonti

- Tauri v2: https://v2.tauri.app/
- Electron: https://www.electronjs.org/
- node-pty: https://github.com/microsoft/node-pty
- xterm.js: https://xtermjs.org/
- Stato di Wails v3 (beta, la v2 resta stabile): https://docs-preview.wails.io/status/ e https://github.com/wailsapp/wails/releases
- JediTerm: https://github.com/JetBrains/jediterm
- pty4j: https://github.com/JetBrains/pty4j
- portable-pty: https://crates.io/crates/portable-pty
