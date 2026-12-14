# Hedera swap P&L

**This tool never asks you to connect a wallet, sign anything, or enter a seed phrase or private key. It only needs a public account ID.** The official page is https://ogcoughee.github.io/hedera-pnl — treat any copy that asks for more as a scam.

Enter one or more Hedera account IDs and get every swap priced in USD and HBAR, with realized and unrealized profit and loss per token (average cost).

- Runs entirely in your browser; it only makes public data requests to the Hedera mirror node, CoinGecko (HBAR/USD history) and DexScreener (current prices).
- Wallets listed together are treated as one portfolio, so transfers between them are not buys or sells.
- CSV export for tax tools.

Open a wallet directly with a link like `https://ogcoughee.github.io/hedera-pnl/#0_0_12345` (dots become underscores, several wallets joined with `-`).

Limits: HBAR price history covers the last 365 days; older swaps are approximate. LP positions and NFTs are not included. Not tax or financial advice.
