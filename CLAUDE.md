# CLAUDE.md — Prediction Market Arbitrage Bot

This file provides context for AI assistants working in this codebase.

## Project Overview

A high-performance Rust arbitrage trading system for cross-platform prediction markets. It monitors price discrepancies between **Kalshi** and **Polymarket** in real-time and executes risk-free arbitrage opportunities.

**Core arbitrage principle:** In prediction markets, YES + NO = $1.00 (guaranteed). An arbitrage exists when:
```
Best YES ask (Platform A) + Best NO ask (Platform B) < $1.00
```

The bot exploits this by simultaneously buying YES on one platform and NO on the other, locking in a guaranteed profit.

## Repository Structure

```
.
├── Cargo.toml                  # Package manifest (name: prediction-market-arbitrage)
├── Cargo.lock                  # Locked dependency versions
├── README.md                   # Public-facing documentation
├── kalshi_team_cache.json      # Team code mappings (Kalshi <-> Polymarket)
├── src/
│   ├── main.rs                 # Entry point: startup, WebSocket loops, heartbeat
│   ├── lib.rs                  # Library root, re-exports all modules
│   ├── types.rs                # Core types: MarketPair, GlobalState, FastExecutionRequest, ArbType
│   ├── config.rs               # Constants, league configs, env var parsing
│   ├── cache.rs                # TeamCache: Kalshi<->Polymarket team code mappings
│   ├── discovery.rs            # Market discovery & matching (Kalshi + Gamma APIs)
│   ├── execution.rs            # ExecutionEngine: concurrent order placement
│   ├── circuit_breaker.rs      # Risk management, position limits, daily loss limits
│   ├── position_tracker.rs     # P&L tracking, fill recording, persistence (positions.json)
│   ├── kalshi.rs               # Kalshi WebSocket client + REST API client
│   ├── polymarket.rs           # Polymarket WebSocket client + Gamma REST client
│   └── polymarket_clob.rs      # Polymarket CLOB order execution (on-chain, EIP-712)
├── tests/
│   └── integration_tests.rs    # Integration tests (position tracker, circuit breaker, arb detection)
└── scripts/
    └── build_sports_cache.py   # Python script: pre-warm Polymarket neg_risk cache
```

## Key Modules

### `types.rs` — Core Data Structures
- **`MarketType`**: `Moneyline | Spread | Total | Btts`
- **`MarketPair`**: A matched Kalshi+Polymarket market (tickers, token IDs, line values)
- **`GlobalState`**: Lock-free shared state for all tracked market pairs; uses atomic operations for orderbook updates
- **`FastExecutionRequest`**: Channel message triggering an arbitrage execution
- **`ArbType`**: `PolyYesKalshiNo | KalshiYesPolyNo | PolyOnly | KalshiOnly`
- **`PriceCents`** (`u16`): All prices stored in cents (0–100) for SIMD-compatibility
- **`kalshi_fee_cents(price: u16) -> u16`**: Fee calculation function (Kalshi charges maker/taker fees)

### `config.rs` — Configuration
- `ARB_THRESHOLD: f64 = 0.995` — Execute when total cost < 99.5¢ (≥0.5% profit)
- `ENABLED_LEAGUES: &[&str] = &[]` — Empty = monitor all leagues
- `WS_RECONNECT_DELAY_SECS: u64 = 5` — WebSocket auto-reconnect delay
- `KALSHI_API_DELAY_MS: u64 = 60` — Rate limit (≤16 req/s)
- League configs map Kalshi series tickers (e.g., `KXEPLGAME`) to Polymarket slugs (e.g., `epl`)

### `discovery.rs` — Market Discovery
- Fetches Kalshi events via REST API, matches them to Polymarket markets via the Gamma API
- Caches results in `.discovery_cache.json` (TTL: 2 hours)
- Incremental updates: only fetches newly appeared markets when cache is stale
- Rate-limited: Kalshi 2 req/s global, Gamma 20 concurrent
- Ticker parsing handles two formats: `KXEPLGAME-25DEC27CFCAVL` and `KXNCAAFGAME-25DEC27M-OHFRES`

### `execution.rs` — ExecutionEngine
- Receives `FastExecutionRequest` via an mpsc channel (`create_execution_channel()`)
- Checks circuit breaker before every execution
- Submits simultaneous orders on both platforms (concurrent via `tokio::join!`)
- Tracks nanosecond-precision latency via `NanoClock`
- In `dry_run` mode: logs everything but places no real orders

### `circuit_breaker.rs` — Risk Management
- Trips on: per-market position limit, total position limit, daily loss limit, consecutive errors
- Default limits: 50,000 contracts/market, 100,000 total, $500/day loss, 5 consecutive errors
- 5-minute cooldown after trip; auto-reset after cooldown
- All configurable via env vars (see environment variables section)

### `position_tracker.rs` — P&L & Positions
- Records every fill as a `FillRecord` (platform, side, contracts, price, fees)
- Maintains `ArbPosition` per market with cost basis and realized P&L
- Persists to `positions.json` asynchronously via a background writer loop
- `PositionChannel` (mpsc) decouples hot execution path from slower I/O

### `cache.rs` — Team Code Cache
- Bidirectional mapping: `"league:poly_code" <-> "kalshi_code"`
- Loaded from `kalshi_team_cache.json` on startup
- Used during discovery to translate team abbreviations between platforms

### `kalshi.rs`
- REST: `KalshiApiClient` — events, markets, order placement (RSA-signed requests)
- WebSocket: `run_ws()` — subscribes to orderbook channels, updates `GlobalState` atomically, triggers `FastExecutionRequest` when threshold breached
- Auth: RSA private key + HMAC-SHA256 message signing

### `polymarket.rs`
- REST: `GammaClient` — market lookup by slug, token ID resolution
- WebSocket: `run_ws()` — subscribes to Polymarket CLOB price feed, updates `GlobalState`, triggers execution

### `polymarket_clob.rs`
- `PolymarketAsyncClient`: derives API credentials from an Ethereum private key via EIP-712
- `SharedAsyncClient`: thread-safe wrapper used from execution engine
- Handles neg_risk markets (loaded from `.clob_market_cache.json`)
- Order types: FAK (Fill-And-Kill) / IOC (Immediate-Or-Cancel)

## Environment Variables

### Required
```env
POLY_PRIVATE_KEY=0x...       # Ethereum private key for Polymarket wallet
POLY_FUNDER=0x...            # Wallet address (funder account)
KALSHI_API_KEY=...           # Kalshi API key ID
KALSHI_PRIVATE_KEY=...       # Kalshi RSA private key (PEM format)
```

### Optional — Behavior
```env
DRY_RUN=1                   # 1=dry run (default), 0=live execution
TEST_ARB=0                  # 1=inject synthetic arb after 10s for testing
TEST_ARB_TYPE=poly_yes_kalshi_no  # poly_yes_kalshi_no|kalshi_yes_poly_no|poly_only|kalshi_only
FORCE_DISCOVERY=0           # 1=ignore cache and re-discover all markets
PRICE_LOGGING=0             # 1=verbose per-price-update logs
```

### Optional — Circuit Breaker
```env
CB_ENABLED=true                  # true=on (default)
CB_MAX_POSITION_PER_MARKET=50000 # Max contracts per market
CB_MAX_TOTAL_POSITION=100000     # Max contracts across all markets
CB_MAX_DAILY_LOSS=500.0          # Max daily loss in USD before halt
CB_MAX_CONSECUTIVE_ERRORS=5      # Error count before halt
CB_COOLDOWN_SECS=300             # Seconds to wait before auto-reset (default: 5 min)
```

### Logging
```env
RUST_LOG=arb_bot=info            # Standard tracing filter
RUST_LOG=arb_bot=debug           # Verbose debug output
```

## Build & Run Commands

```bash
# Build (debug)
cargo build

# Build (release — required for production, enables LTO + SIMD)
cargo build --release

# Run in dry-run mode (safe default)
cargo run --release

# Run in live mode
DRY_RUN=0 cargo run --release

# Run with forced market re-discovery
FORCE_DISCOVERY=1 cargo run --release

# Run with synthetic arb injection (for testing execution flow)
TEST_ARB=1 TEST_ARB_TYPE=poly_yes_kalshi_no cargo run --release

# Run tests
cargo test

# Run specific test module
cargo test position_tracker_tests
cargo test circuit_breaker

# Run with verbose logging
RUST_LOG=arb_bot=debug cargo run --release
```

## Pre-run Cache Warm-up

Before first run (or when Polymarket neg_risk data is stale), run the Python cache script:

```bash
# Requires: pip install aiohttp
python3 scripts/build_sports_cache.py
# Output: .clob_market_cache.json
```

## Data Flow

```
Kalshi WS ──────────┐
                     ├──► GlobalState (atomic) ──► FastExecutionRequest ──► ExecutionEngine
Polymarket WS ───────┘                                                        │
                                                                               ├──► KalshiApiClient (place order)
                                                                               ├──► PolymarketAsyncClient (place order)
                                                                               ├──► CircuitBreaker (risk check)
                                                                               └──► PositionChannel ──► PositionTracker ──► positions.json
```

**Startup sequence:**
1. Load `.env`, validate credentials
2. `PolymarketAsyncClient::derive_api_key()` (async, on-chain key derivation)
3. Load `kalshi_team_cache.json` (team code mappings)
4. `DiscoveryClient::discover_all()` (cached or fresh market pair discovery)
5. Build `GlobalState` from discovered `MarketPair`s
6. Spawn: Kalshi WS loop, Polymarket WS loop, heartbeat loop, execution loop
7. Optionally inject synthetic arb (if `TEST_ARB=1`)

## Testing

Tests live in `tests/integration_tests.rs` and inline `#[cfg(test)]` blocks.

- **`position_tracker_tests`**: Fill recording, P&L calculation, cost basis math
- **`circuit_breaker` (inline)**: Position limit enforcement, consecutive error tripping
- **`discovery` (inline)**: Kalshi ticker parsing, date format conversion

No mocking of external APIs — integration tests use real structs with injected test data. Tests that require live API credentials are guarded and not run in CI by default.

```bash
cargo test                  # Run all tests
cargo test -- --nocapture   # Show println! output
```

## Code Conventions

### Rust Style
- `async/await` throughout; runtime is `tokio` with `#[tokio::main]`
- Prefer `Arc<T>` for shared state, `Arc<RwLock<T>>` for mutable shared state
- Atomic operations (`AtomicU64`, `AtomicBool`) for hot-path orderbook data
- Prices always in **cents** (`u16`, 0–100) in hot paths; convert to `f64` only at boundaries
- Error handling: `anyhow::Result` + `.context("message")?` for propagation
- Logging: `tracing` macros (`info!`, `warn!`, `error!`) — never `println!` in production code
- Module-level doc comments (`//!`) on every source file

### Naming
- Market identifiers: Kalshi uses tickers (`KXEPLGAME-25DEC27CFCAVL-CFC`), Polymarket uses slugs (`epl-chelsea-aston-villa-2025-12-27-chelsea`)
- `*_cents` suffix: values in cents (integers)
- `*_price` suffix: values as fractional dollars (0.0–1.0 f64)

### Adding a New League
1. Add a `LeagueConfig` entry to `get_league_configs()` in `src/config.rs`
2. Add team code mappings to `kalshi_team_cache.json` (format: `"league:KALSHI_CODE": "poly_code"`)
3. Optionally add the league to `ENABLED_LEAGUES` to restrict monitoring

### Adding a New Market Type
1. Add variant to `MarketType` enum in `src/types.rs`
2. Add series field to `LeagueConfig` in `src/config.rs`
3. Handle new variant in `discovery.rs` `get_series_for_type()` and `build_poly_slug()`

## Runtime Artifacts (Generated Files)

| File | Description |
|------|-------------|
| `.discovery_cache.json` | Discovered market pairs (2hr TTL, auto-regenerated) |
| `.clob_market_cache.json` | Polymarket neg_risk mapping (manual, via Python script) |
| `positions.json` | Live position and P&L state (persisted by position tracker) |

These files are not committed to git. Delete `.discovery_cache.json` or set `FORCE_DISCOVERY=1` to trigger a fresh market discovery.

## Dependencies (Key Crates)

| Crate | Purpose |
|-------|---------|
| `tokio` | Async runtime (full features) |
| `tokio-tungstenite` | WebSocket client |
| `reqwest` | HTTP REST client |
| `ethers` | Ethereum wallet, EIP-712 signing (Polymarket auth) |
| `rsa` + `hmac` | Kalshi RSA/HMAC request signing |
| `serde` + `serde_json` | Serialization |
| `tracing` | Structured logging |
| `governor` | Token-bucket rate limiter (Kalshi API) |
| `wide` | SIMD operations for price scanning |
| `arrayvec` | Stack-allocated vecs for hot paths |
| `rustc-hash` | Fast FxHashMap for market lookups |
| `anyhow` | Error handling |
| `dotenvy` | `.env` file loading |

## Release Profile

```toml
[profile.release]
opt-level = 3
lto = true          # Link-time optimization (whole-program)
codegen-units = 1   # Single codegen unit for maximum optimization
```

Always use `--release` for production runs. Debug builds will be significantly slower and may miss timing windows.
