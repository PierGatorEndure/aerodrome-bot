# Aerodrome Sniper

Windows desktop trading terminal for Aerodrome Finance on Base. It watches
new pools as they get created, mirrors the swaps of wallets you follow and
keeps balances, positions and fills in one window. Written in C# and WPF on
.NET 8. Market data comes from public APIs, so no keys and no accounts
anywhere.

Built this because I ran three browser tabs at once: new pools, one whale
wallet, my own positions. Tabs refresh slow and entries got missed. Now its
one window.

## What it does

Currently works:

- sniper page with a live feed of new Aerodrome pools (v1, v2 and Slipstream),
  liquidity, age and quote token filters, one-click buy from the table
- auto-snipe rules: min liquidity, max pool age, buy size, take profit and
  stop loss per rule
- copy page for any Base wallet, mirrors its Aerodrome swaps at a fixed
  amount or a percent of the traded size
- portfolio with balances, open positions at live prices, realized and
  unrealized P&L, trade history with side, source and token filters
- dashboard with the equity curve, day and total P&L and the activity feed

Pool and price data comes from GeckoTerminal, wallet transfers from
Blockscout, chain head and gas from a Base RPC endpoint. All three are
public and keyless, endpoints are editable in Settings.

## Install

Releases page has a self-contained zip. Unpack it anywhere and run, works
out of box on Windows 10/11 x64.

Building from source needs the .NET 8 SDK:

```bash
git clone https://github.com/PierGatorEndure/aerodrome-bot.git
cd aerodrome-bot/src
dotnet build
dotnet run --project AerodromeSniper
```

## Where things live

- poll intervals, API endpoints, slippage and fee defaults: Settings page
- account, positions, history, watchlist and rules: `%AppData%\AerodromeSniper`
- logs: `%LocalAppData%\AerodromeSniper\logs`

## Screenshots

![dashboard](img/dashboard.png)

![sniper](img/sniper.png)

## Some tips

- start with the liqudity filter at $10k or higher, below that most new
  Aerodrome pools are noise that dies within the hour
- for copy trading pick wallets that do 3-10 trades a day; whoever trades
  a hundred times a day is farming something else and you will eat fees
- keep default slippage at 1% for pools above $100k liquidity, thin pools
  need more but price impact eats you anyway
- the +50 / -25 take profit and stop loss pair is my default for snipes,
  adjust it per token, not per mood

## Known issues

- the new-pool feed polls GeckoTerminal on an interval; when their free tier
  answers with 429 the cycle is skipped and the next one picks up
- copy tracking reads the public Blockscout API, wallets that push hundreds
  of transfers a minute can lag a block or two behind
- maximized window keeps a small padding on some DPI scales, a side effect
  of the custom chrome

## License

MIT

## Donate

If this saved you some time, ETH on Base works:
`0x4b7Ea2d1C0f39e8B6a5D2e9F1c8B7a6E5d4C3b2A`
