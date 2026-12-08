# sandbox-gui

App desktop (Linux, macOS, Windows) per gestire le sandbox **locali** di Docker Sandboxes create per l'agent Claude.
È un client grafico della CLI ufficiale `sbx`: le operazioni passano tutte da comandi `sbx` documentati.

- Specifica: [docs/spec.md](docs/spec.md)
- Ricerca e decisioni: [docs/brainstorm/](docs/brainstorm/)
- Board: https://github.com/orgs/GpEarr/projects/4

## Requisiti

- La CLI `sbx`, installata dai canali ufficiali Docker. L'app non la include.
- Node.js 24 e pnpm 10
- Rust stable
- Su Linux, le librerie di sistema di Tauri: https://v2.tauri.app/start/prerequisites/#linux

## Comandi

```bash
pnpm install
pnpm tauri dev      # avvia l'app in sviluppo
pnpm tauri build    # crea gli installer
```

Controlli, nello stesso ordine della CI:

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
cargo fmt --manifest-path src-tauri/Cargo.toml --all --check
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path src-tauri/Cargo.toml
```

## Avvertenze

sandbox-gui non è affiliato, approvato né sponsorizzato da Docker, Inc.
Docker and the Docker logo are trademarks or registered trademarks of Docker, Inc. in the United States and/or other countries.

Licenza del codice di questo repository: Apache-2.0. La CLI `sbx` è software proprietario di Docker, Inc. ed è soggetta ai suoi termini.
