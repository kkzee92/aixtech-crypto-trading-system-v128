# AIxTech Crypto Trading System v128

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class (RSI, MACD, Bollinger %B, Donchian, Supertrend proxy, enhanced Keltner channel, CCI, Stochastic, Williams %R, Momentum, ADX proxy, Parabolic SAR, OBV proxy, multi-horizon EMA 9/21/50/200 with volume-weighted confirmation, adaptive volatility and regime thresholds). Advanced anomaly detection and strengthened zero-trust cyber and data security architecture including expanded redaction, improved differential privacy stubs, enhanced rate limiting, and circuit-breaker refinements. Research and educational purposes only.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Builds on previous versions (v11–v127) and AI coding-agent harness patterns from zeekiankok92. v128 enhancements include:

- Refined asset-class strategies with Supertrend proxy, enhanced Keltner channels, OBV volume confirmation, stronger multi-horizon + volume-weighted regime detection, adaptive thresholds with liquidity filters
- Advanced risk gates with multi-stat, residual, correlation, autocorrelation, entropy, spectral, and channel-normalized anomaly vetoes + improved circuit-breaker
- Strengthened zero-trust security: further expanded secret redaction (additional wallet formats, more exchange/API patterns, base58 variants), HMAC-signed Merkle audit logs with explicit key rotation guidance, adaptive token-bucket rate limiting with per-class and burst controls, improved differential privacy noise stubs, input validation, and circuit-breaker patterns
- Synthetic data mode by default for CI and safe agent development
- CI gates (tests, basic security checks)

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class mid_alt
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
