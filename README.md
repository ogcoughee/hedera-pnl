Hedera swap P&L

This tool never asks you to connect a wallet, sign anything, or enter a seed phrase or private key. It only needs a public account ID. The official page is https://ogcoughee.github.io/hedera-pnl — treat any copy that asks for more as a scam.

Enter one or more Hedera account IDs and get every swap priced in USD and HBAR, with realized and unrealized profit and loss per token (average cost).

Runs entirely in your browser. It only makes public data requests to the Hedera mirror node, CoinGecko, Coinbase, OKX and DexScreener.
Nothing is saved. The page doesn't remember the wallets you enter, and wallet IDs never appear in the page address, so you can share screenshots and links without exposing them.
Wallets listed together are treated as one portfolio, so transfers between them are not buys or sells.
Activity can be filtered by type and token, and exported as CSV for tax tools.
How swaps are priced
HBAR or USDC swaps are priced from the swap itself.
Token-for-token swaps (for example TRUST → PACK) are priced from the HBAR or USDC hop inside the swap route. If a route has no such hop, the most recent known price is used and the row is marked "est.".
HBAR/USD comes from CoinGecko (hourly for the last 90 days, daily for a year), Coinbase (daily, back to October 2022) and a built-in daily table from OKX (January 2020 to October 2022). Anything before 2020 is marked "approx".
Current prices come from the deepest DexScreener pool, otherwise from your last trade.
What it doesn't cover
Adding or removing liquidity and claiming farm rewards appear as Liquidity rows. Tokens leave at cost and come back like a transfer, with no profit or loss. LP positions themselves and NFTs are not valued.
Tokens that arrive from outside the listed wallets have no known cost. They're marked "unknown cost" and count at zero or at your running average, whichever you choose.
USD P&L includes changes in HBAR's own price. Switch to HBAR to see results in HBAR terms.

Not tax or financial advice.
