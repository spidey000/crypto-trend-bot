# Crypto Trend Bot 🤖📈

Bot que detecta trends de AI en redes sociales (Twitter/Reddit/Telegram) y encuentra tokens asociados en blockchains (SOL/ETH/BASE) antes de que hagan 10x-100x.

## 🎯 Objetivo

Detectar trends de productos AI (ej: MoltenBot, Runway, Midjourney) **antes de que se lancen tokens**, identificar los tokens asociados, y scorearlos según hype + métricas on-chain para encontrar oportunidades tempranas.

## 🏗️ Arquitectura

```
Trend Detection (Reddit/Twitter/Telegram)
         ↓
Keyword Extraction (AI products + Crypto slang)
         ↓
Token Search (DexScreener API - SOL/ETH/BASE)
         ↓
Security Filters (Liquidity, Holders, Contract Age)
         ↓
Scoring System (Social 40% + On-Chain 40% - Risk 20%)
         ↓
Alerts (Telegram Bot: Entry, Take Profit, Stop Loss)
```

## 🚀 Características

- ✅ **Agent-Browser System**: Navegación autónoma con cuentas propias
- ✅ **Multi-Source**: Reddit + Twitter/X + Telegram
- ✅ **Multi-Chain**: Solana, Ethereum, Base
- ✅ **Filtros Configurables**: Todos los parámetros en `config.py`
- ✅ **Scoring Compuesto**: Social + On-Chain + Risk
- ✅ **Alertas Automáticas**: Entry signals, take profit progresivo, stop loss
- ✅ **Dashboard**: Streamlit para visualizar en tiempo real
- ✅ **100% Gratis**: $0-10/mes en infraestructura

## 📊 Fuentes de Información

### Reddit
- r/CryptoCurrency, r/altcoin, r/CryptoMoonShots
- r/solana, r/ethereum, r/artificial, r/OpenAI

### Twitter/X
- Cuentas oficiales: @OpenAI, @Anthropic, @GoogleDeepMind
- Influencers: Altcoin calls, Solana memecoins
- Hashtags: #AI, #Solana, #Memecoin, #Launch

### Telegram
- Canales de alpha: Solana calls, ETH gem hunters
- News channels: OpenAI updates, Crypto daily

## 🎲 Keywords Monitorizados

### AI Products (High Value)
```
moltenbot, runway, midjourney, stable diffusion
elevenlabs, character.ai, perplexity, suno, pika
openai, gpt, claude, anthropic, gemini
```

### Crypto Slang
```
launch, airdrop, presale, moon, gem, 100x
solana, eth, base, memecoin, liquidity
```

## 📁 Estructura del Proyecto

```
crypto-trend-bot/
├── config.py                   # ⭐ TODOS los parámetros configurables
├── feed/                       # Sistema de obtención de datos
│   ├── reddit_feed.py
│   ├── twitter_feed.py         # Playwright browser automation
│   ├── telegram_feed.py
│   ├── keyword_extractor.py
│   ├── filter_engine.py
│   └── trend_detector.py
├── processors/                 # Procesamiento de datos
│   ├── term_extractor.py
│   ├── token_searcher.py       # DexScreener API
│   └── token_verifier.py       # Filtros de seguridad
├── scorers/                    # Sistema de scoring
│   ├── social_scorer.py
│   ├── onchain_scorer.py
│   ├── risk_scorer.py
│   └── composite_scorer.py
├── alerts/                     # Sistema de alertas
│   ├── telegram_bot.py
│   └── alert_manager.py
├── dashboard/                  # Streamlit dashboard
│   └── app.py
└── portfolio/                  # Tracking de posiciones
    ├── tracker.py
    └── calculator.py
```

## ⚙️ Configuración

Todos los parámetros son configurables en `config.py`:

```python
# Filtros de tokens
TOKEN_FILTERS = {
    'liquidity_min': 5000,
    'contract_age_min_hours': 6,
    'holders_min': 50,
    'contract_age_max_hours': 24,  # Configurable: 1h-24h
}

# Scoring weights
SCORING_WEIGHTS = {
    'social': 0.4,
    'onchain': 0.4,
    'risk': 0.2,
}

# Alertas
ALERT_CONFIG = {
    'entry_threshold': 70,
    'take_profit_levels': [50, 100, 300, 500, 1000],
    'stop_loss_pct': -50,
}
```

## 🚀 Instalación

```bash
# Clonar repo
git clone https://github.com/tu-usuario/crypto-trend-bot.git
cd crypto-trend-bot

# Crear venv
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate  # Windows

# Instalar dependencias
pip install -r requirements.txt
playwright install

# Configurar API keys
cp .env.example .env
# Editar .env con tus API keys
```

## 🔑 API Keys Necesarias

- **Reddit**: Gratis - https://www.reddit.com/prefs/apps
- **Telegram**: Gratis - https://my.telegram.org
- **Twitter/X**: Cuenta gratuita (usa Playwright, no API)
- **DexScreener**: Gratis, no requiere API key

## 📊 Gestión de Riesgo

### Estrategia "Shotgun Approach"
- Capital: $100-500
- Max por token: $10-25 (2-5%)
- Diversificar en 5-10 tokens
- Si 1 hace 50x → +230% aunque los demás rug

### Position Sizing
```
Score > 70:  5% del capital
Score 50-70: 3% del capital
Score < 50:  1% del capital (o evitar)
```

## ⚠️ Disclaimer

**ESTE BOT ES UNA HERRAMIENTA DE INVESTIGACIÓN, NO CONSEJO FINANCIERO**

- 95-99% de memecoins son scams o rug pulls
- Es posible perder todo el capital invertido
- Nunca inviertas dinero que no puedes permitirte perder
- Empieza con cantidades pequeñas ($100-500)
- El bot puede fallar, dar falsos positivos

**Regla de oro**: Si no puedes permitirte perderlo, no lo inviertas.

## 📝 Documentación

- [PLAN_COMPLETO.md](PLAN_COMPLETO.md) - Plan de implementación completo (2 días)
- [SOURCES_FEED_DESIGN.md](SOURCES_FEED_DESIGN.md) - Diseño del sistema de fuentes/keywords

## 🛣️ Roadmap

- [x] Diseño del sistema de fuentes
- [ ] Implementar Keyword Extractor
- [ ] Implementar Reddit Feed
- [ ] Implementar Twitter Feed (Playwright)
- [ ] Implementar Telegram Feed
- [ ] Implementar Trend Detector
- [ ] Implementar Token Searcher (DexScreener)
- [ ] Implementar Scoring System
- [ ] Implementar Alert System
- [ ] Implementar Dashboard

## 🤝 Contribuciones

Este es un proyecto personal para trading de memecoins. No acepto PRs en este momento, pero siéntete libre de fork y mejorar.

## 📄 Licencia

MIT License - Úsalo bajo tu propia responsabilidad.

## 🙏 Agradecimientos

- DexScreener por la API gratuita
- Reddit, Telegram, Twitter/X por las plataformas
- Comunidad de crypto por el alpha

---

**Recuerda**: El edge en trading es temporal. Este bot te da 1-2 horas de ventaja, pero esa ventaja se reduce con el tiempo. Úsalo sabiamente.

**Discclaimer**: No soy responsable de pérdidas financieras. Tradea bajo tu propio riesgo.
