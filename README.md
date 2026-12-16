> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/qkt-venue-gateway-logo-dark.svg">
    <img alt="qkt-venue-gateway" src="docs/assets/qkt-venue-gateway-logo-light.svg" width="380">
  </picture>
</p>

<h3 align="center">A single gateway between qkt and a trading venue.<br/>Futures, perpetuals, and options over one compact protocol.</h3>

<p align="center">
  <a href="https://github.com/elitekaycy/qkt-venue-gateway/actions/workflows/check.yml"><img src="https://github.com/elitekaycy/qkt-venue-gateway/actions/workflows/check.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="Apache 2.0 license"></a>
  <a href="https://github.com/sponsors/elitekaycy"><img src="https://img.shields.io/badge/sponsor-%E2%9D%A4-ea4aaa?logo=github-sponsors&logoColor=white" alt="Sponsor"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/github/v/tag/elitekaycy/qkt-venue-gateway?label=version&sort=semver" alt="Version"></a>
</p>

<p align="center">
  <a href="docs/assets/qkt-venue-gateway-full-dark.mp4">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/assets/qkt-venue-gateway-loop-dark.webp">
      <img alt="Start the paper gateway, point qkt at it, send an order and read the fill" src="docs/assets/qkt-venue-gateway-loop-light.webp" width="840">
    </picture>
  </a>
</p>

<p align="center"><sub>Every command in this clip was actually run against the paper account.<br/><a href="docs/assets/qkt-venue-gateway-full-dark.mp4">Watch the full walkthrough</a></sub></p>

<br/>

## What it is

A single gateway process serves a single venue account. qkt places orders and reads market data through it, while a venue **adapter** handles the communication with the venue. Each order id is placed at most once, every order and fill is journaled before it is sent, and a kill switch outside qkt can halt new exposure.

```text
qkt ──VGP v1──▶ qkt-venue-gateway ──adapter──▶ venue (paper, Deribit, Bybit)
```

<br/>

## Quick start

You'll need Docker and [qkt](https://github.com/elitekaycy/qkt). The paper account trades against Deribit's live prices, so no venue account is required.

**1. Start the paper gateway**

```bash
git clone https://github.com/elitekaycy/qkt-venue-gateway
cd qkt-venue-gateway
cp .env.example .env
docker compose up -d
```

**2. Verify it's healthy**

Give it a few seconds: `docker compose ps` shows `(healthy)` once it's serving.

```bash
source .env
curl -H "Authorization: Bearer $PAPER_TRADER_TOKEN" \
  http://127.0.0.1:8443/v1/health
```

You'll see `"adapter":"paper"` and `"venue_connected":true`.

**3. Point qkt at it**

```bash
export PAPER_TRADER_TOKEN
cat > qkt.config.yaml <<'EOF'
brokers:
  paper:
    type: gateway
    gateway_url: http://127.0.0.1:8443
    api_key: env:PAPER_TRADER_TOKEN
    expected_adapter: paper
    expected_account_login: paper
    expected_trade_mode: demo
EOF
```

**4. Send an order**

```bash
cat > first.qkt <<'EOF'
STRATEGY first VERSION 1
SYMBOLS
    btc = PAPER:BTC_USDC_PERPETUAL EVERY 1s
RULES
    WHEN POSITION.btc = 0 AND TRADES.today = 0
    THEN BUY btc SIZING 0.001
EOF

qkt daemon --config qkt.config.yaml >qkt.log 2>&1 &
sleep 5
qkt deploy first.qkt --as first
sleep 5
curl -H "Authorization: Bearer $PAPER_TRADER_TOKEN" \
  http://127.0.0.1:8443/v1/positions
```

The order has filled once `positions` lists `BTC_USDC-PERPETUAL` with `"quantity":"0.001"`. The fill itself is at
`/v1/deals`. Stop with `qkt stop first --flatten`, then `qkt daemon stop`.

<br/>

## Adapters

<!-- adapters:start -->
| Adapter | Venue | Status |
| --- | --- | --- |
| `alpaca` | Alpaca paper and live: US shares (whole shares, regular, extended and overnight sessions) and USD coin pairs | New. [Setup](adapter-alpaca/README.md) |
| `bybit` | Bybit testnet and mainnet: USDT/USDC linear contracts, or spot | New. [Setup](adapter-bybit/README.md) |
| `deribit` | Deribit testnet and mainnet: USDC-linear perpetuals, futures and options | Stable. [Setup](adapter-deribit/README.md) |
| `kalshi` | Kalshi demo and production: binary event contracts of every category | New. [Setup](adapter-kalshi/README.md) |
| `paper` | Simulated account on Deribit's public prices; no account needed | Stable. [Setup](adapter-paper/README.md) |
<!-- adapters:end -->

Want another venue? See [writing an adapter](docs/writing-an-adapter.md).

<br/>

## Next

| I want to | Read |
| --- | --- |
| Change a setting, back up, upgrade | [Running the gateway](docs/running.md) |
| Trade a real account | [Deribit adapter](adapter-deribit/README.md) · [Bybit adapter](adapter-bybit/README.md) |
| Add a venue | [Writing an adapter](docs/writing-an-adapter.md) |
| Call the API | [Wire protocol](docs/vgp-v1-wire.md) |
| Understand the design | [Design](docs/design.md) |
| Read it online | [venuegw.tryqkt.com](https://venuegw.tryqkt.com) |
| Contribute | [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) |

<br/>

<sub>Apache 2.0 licensed. Part of [qkt](https://github.com/elitekaycy/qkt).</sub>


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
