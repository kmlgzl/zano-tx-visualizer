# Zano TX Visualizer

An interactive, client-side educational visualizer for **Zano's Zarcanum Proof-of-Stake (PoS)** block flow, **Hidden-Amount** transactions, and **Confidential Assets (CA)**.

## Features
- **Live Pipeline Canvas:** Visualizes transaction propagation from wallet/mempool through Zarcanum consensus into finalized blocks.
- **Transaction Simulator:** Inject custom *Hidden-Amount ZANO*, *Confidential Asset*, or *Zarcanum PoS* transactions with optional `@alias` labels.
- **Privacy & Metadata Inspector:** Click any packet on the canvas or item in the feed to inspect how privacy properties are modeled.
- **Zano Companion Probe:** Optional local reachability check (`127.0.0.1:11211`) without requiring private keys or funds.

## Running Locally or via GitHub Pages
No build step or external dependencies are required. Open `index.html` directly in any modern browser or enable **GitHub Pages** on the `main` branch.

## Disclaimer
This project is an educational simulation built for the Zano community and does not handle real wallets, secret keys, or live mainnet funds.

## License
MIT
