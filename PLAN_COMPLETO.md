# Crypto Trend Bot - Plan Completo de Implementación

## Objetivo
Bot que detecta trends de AI en redes sociales (Twitter/Reddit/Telegram), busca tokens asociados en blockchains (SOL/ETH/BASE), y los puntúa según hype + métricas on-chain para encontrar oportunidades de 10x-100x.

## Stack Tecnológico - 100% Gratis ($0-10/mes)

### Backend
- **Python 3.10+**: Principal lenguaje
- **SQLite**: Base de datos ligera (migrar a Postgres si escala)
- **asyncio**: Para procesamiento concurrente
- **Schedule**: Para tareas programadas

### Librerías Críticas (Todas Gratis)
- **PRAW**: Reddit API (completamente gratis)
- **Playwright**: Browser automation para Twitter/X, Nitter
- **Telethon**: Telegram client (gratis) - con cuentas propias del bot
- **requests**: HTTP clients para DexScreener
- **pandas**: Data analysis
- **numpy**: Cálculos numéricos
- **python-telegram-bot**: Para el bot de alertas (gratis)
- **Streamlit**: Para el dashboard web (gratis en hosting)
- **beautifulsoup4**: Web scraping complementario

### APIs Externas (100% Gratis)
- **Reddit API**: Gratis, sin rate limits estrictos
- **DexScreener API**: Completamente gratis, no requiere API key
- **Nitter instances**: Twitter frontend open-source (para scraping)
- **Telethon**: Telegram client library (gratis)

### Infraestructura (Free Tiers)
- **Render.com**: Hosting gratis para Streamlit dashboard
- **GitHub**: Código y backup
- **Telegram**: Para alertas (gratis)
- **Local/Railway free tier**: Para correr el bot 24/7

**Coste Total**: $0-10/mes

---

## Flujo Mejorado del Sistema

### Fase 1: Detección de Trends (Multi-Source con Agent-Browser)

**Entrada**: Navegación autónoma con cuentas propias del bot
**Proceso**:
1. **Twitter/X Agent** (Playwright):
   - Navegar a hashtags: #AI, #CryptoAI, #Solana, #Memecoin
   - Seguir cuentas clave: @OpenAI, @AnthropicAI, @solana, @base
   - Monitorizar timeline "For You"
   - Extraer tweets con engagement anómalo (>100 likes en <1 hora)

2. **Reddit Agent** (PRAW + cuenta propia):
   - Subreddits: r/CryptoCurrency, r/altcoin, r/CryptoMoonShots, r/solana, r/ethereum
   - Detectar posts con >50 upvotes en <30 minutos
   - Palabras clave: openai, gpt, claude, moltenbot, agent, llm

3. **Telegram Agent** (Telethon + cuenta propia):
   - Canales de signals: Solana alpha calls, ETH gem hunters, Base memecoins
   - Extraer tickers mencionados + contexto

4. **Trend Velocity Score**:
   - Calcular menciones por minuto/hora
   - Segunda derivada: aceleración de menciones
   - Score 0-100 basado en velocidad y aceleración

**Salida**: Lista de trends emergentes ordenados por velocity score

---

### Fase 2: Extracción Inteligente de Términos

**Entrada**: Trend detectado (ej: "Moltenbot lanza nuevo feature")
**Proceso**:
1. **Extracción directa**: Nombres, productos, empresas mencionadas
2. **NLP enriquecido**:
   - Lematización (molten → molt)
   - Sinónimos tech (bot → agent, assistant, ai)
   - Slang crypto (añadir $, -coin, -token, -ai, -bot)
3. **Variaciones fonéticas** (openai → open-ai, opun, opan)
4. **Historial de trends pasados**: Aprender qué variaciones funcionaron antes

**Salida**: 20-50 términos candidatos por trend

---

### Fase 3: Búsqueda y Verificación de Tokens (CRÍTICO)

**Entrada**: Términos candidatos
**Proceso**:
1. **Búsqueda en DexScreener API**:
   - Endpoint: `https://api.dexscreener.com/latest/dex/search/?q={term}`
   - Soportar chains: SOL, ETH, BASE
   - Extraer: contract address, symbol, liquidity, volume, market cap, holders

2. **Filtros de Seguridad CONFIGURABLES** (ver config.py):

   ```python
   # Todos estos valores son configurables en config.py
   FILTERS = {
       'liquidity_min': 5000,        # Liquidez mínima en USD
       'liquidity_max': 1000000,     # Liquidez máxima (evitar tokens too big)
       'volume_24h_min': 2000,       # Volumen mínimo 24h
       'holders_min': 50,            # Holders mínimos
       'holders_max': 10000,         # Holders máximos
       'contract_age_min_hours': 6,  # Edad mínima del contrato
       'contract_age_max_hours': 24, # Edad máxima (para evitar old rugs)
       'top10_holders_max_pct': 50,  # Top 10 holders max % de supply
       'market_cap_min': 10000,      # Market cap mínimo
       'market_cap_max': 5000000,    # Market cap máximo
   }
   ```

3. **Deduplicación**: Agrupar por contract address, NO por nombre
4. **Cross-chain**: Mismo token en múltiples chains/Dexs

**Salida**: Tokens verificados con métricas on-chain que pasan los filtros

---

### Fase 4: Scoring Compuesto (Hype + On-Chain + Risk)

**Entrada**: Tokens verificados
**Proceso**: Calcular **Composite Score** (0-100)

#### A. Social Score (40 puntos) - CONFIGURABLE
```python
SOCIAL_WEIGHTS = {
    'mentions_count': 0.3,      # 30% peso
    'mention_velocity': 0.4,     # 40% peso
    'engagement_score': 0.2,     # 20% peso
    'influencers': 0.1          # 10% peso
}
```
- Mentiones en última hora: 0-10 pts
- Velocidad de menciones (growth): 0-10 pts
- Sentimiento analysis: 0-10 pts
- Influencers mencionando (followers > 100k): 0-10 pts

#### B. On-Chain Score (40 puntos) - CONFIGURABLE
```python
ONCHAIN_WEIGHTS = {
    'liquidity_depth': 0.3,     # 30% peso
    'volume_mc_ratio': 0.3,     # 30% peso
    'holder_distribution': 0.2, # 20% peso
    'transaction_activity': 0.2  # 20% peso
}
```
- Liquidez depth: 0-10 pts
- Volume 24h vs Market Cap: 0-10 pts
- Holder distribution: 0-10 pts
- Transaction count: 0-10 pts

#### C. Risk Score (20 puntos) - CONFIGURABLE
```python
RISK_WEIGHTS = {
    'contract_age': 0.3,        # 30% peso
    'audit_status': 0.3,        # 30% peso
    'team_doxxed': 0.2,         # 20% peso
    'contract_renounced': 0.2   # 20% peso
}
```
- Contract age: 0-5 pts (más antiguo = más seguro)
- Audit status: 0-5 pts
- Team doxxed: 0-5 pts
- Contract renounced: 0-5 pts

**Fórmula Final CONFIGURABLE**:
```python
# config.py
SCORING = {
    'social_weight': 0.4,      # 40% peso social
    'onchain_weight': 0.4,     # 40% peso on-chain
    'risk_weight': 0.2,        # 20% peso risk (se resta)
}

# Formula en composite_scorer.py:
composite_score = (
    social_score * SCORING['social_weight'] +
    onchain_score * SCORING['onchain_weight'] -
    risk_score * SCORING['risk_weight']
)
```

**Salida**: Tokens ordenados por Composite Score (0-100)

---

### Fase 5: Gestión de Riesgo y Alertas - TODO CONFIGURABLE

**Entrada**: Top 5-10 tokens por score
**Proceso**:

1. **Clasificación de riesgo CONFIGURABLE**:
   ```python
   # config.py
   RISK_THRESHOLDS = {
       'high_score_min': 70,      # Score > 70 = high confidence
       'medium_score_min': 50,    # Score 50-70 = medium
       'low_score_max': 50,       # Score < 50 = low
   }
   ```

2. **Portfolio allocation CONFIGURABLE**:
   ```python
   # config.py
   POSITION_SIZING = {
       'high_risk_max_pct': 0.01,    # 1% por token (high risk)
       'high_risk_total_max': 0.10,  # 10% total portfolio
       'medium_risk_max_pct': 0.03,  # 3% por token
       'medium_risk_total_max': 0.30, # 30% total
       'low_risk_max_pct': 0.05,     # 5% por token
       'low_risk_total_max': 0.50,   # 50% total
   }
   ```

3. **Alertas automáticas CONFIGURABLES**:
   ```python
   # config.py
   ALERTS = {
       'entry_threshold': 70,           # Enviar alerta entry si score > 70
       'take_profit_levels': [50, 100, 300, 500, 1000],  # % de ganancia
       'take_profit_sell_pct': [25, 25, 25, 15, 10],      # % a vender en cada nivel
       'stop_loss_pct': -50,            # Stop loss a -50%
       'liquidity_warning_pct': -30,    # Warning si liquidez cae 30% en 1h
       'holder_concentration_max': 70,  # Warning si top10 > 70%
   }
   ```

**Salida**: Alertas con action signals (BUY/HOLD/SELL)

---

## Estructura del Proyecto

```
crypto-trend-bot/
├── config.py                   # ⭐ CONFIGURACIÓN GLOBAL (todos los parámetros)
├── database.py                 # SQLite connection y tablas
├── main.py                     # Entry point del bot
├── collectors/
│   ├── reddit_collector.py     # Reddit monitoring (PRAW)
│   ├── twitter_agent.py        # Twitter browser automation (Playwright)
│   └── telegram_agent.py       # Telegram channels (Telethon)
├── processors/
│   ├── trend_detector.py       # Detecta spikes en menciones
│   ├── term_extractor.py       # NLP y variaciones de términos
│   ├── token_searcher.py       # DexScreener API integration
│   └── token_verifier.py       # Filtros de seguridad (usa config.py)
├── scorers/
│   ├── social_scorer.py        # Social metrics (usa config.py)
│   ├── onchain_scorer.py       # On-chain metrics (usa config.py)
│   ├── risk_scorer.py          # Risk assessment (usa config.py)
│   └── composite_scorer.py     # Combina todos (usa config.py)
├── alerts/
│   ├── telegram_bot.py         # Telegram bot para alertas
│   └── alert_manager.py        # Lógica de señales (usa config.py)
├── dashboard/
│   └── app.py                  # Streamlit dashboard
├── portfolio/
│   ├── tracker.py              # Tracking manual de posiciones
│   └── calculator.py           # P&L y position sizing (usa config.py)
├── utils/
│   ├── logger.py               # Logging con timestamps
│   └── helpers.py              # Helper functions
├── data/
│   └── crypto_trend_bot.db     # SQLite database
├── logs/
│   └── bot.log                 # Logs del bot
├── requirements.txt
├── .env.example
├── .env                        # API keys (NO commitear)
├── README.md
└── PLAN_COMPLETO.md            # Este archivo
```

---

## Archivo config.py - TODOS los Parámetros Configurables

```python
# config.py - TODOS los parámetros configurables del bot

import os
from dotenv import load_dotenv

load_dotenv()

# =============================================================================
# API KEYS Y CREDENCIALES
# =============================================================================

# Reddit API (obtener en: https://www.reddit.com/prefs/apps)
REDDIT_CLIENT_ID = os.getenv('REDDIT_CLIENT_ID')
REDDIT_CLIENT_SECRET = os.getenv('REDDIT_CLIENT_SECRET')
REDDIT_USER_AGENT = 'crypto-trend-bot/1.0'

# Telegram API (obtener en: https://my.telegram.org)
TELEGRAM_API_ID = os.getenv('TELEGRAM_API_ID')
TELEGRAM_API_HASH = os.getenv('TELEGRAM_API_HASH')
TELEGRAM_PHONE = os.getenv('TELEGRAM_PHONE')
TELEGRAM_BOT_TOKEN = os.getenv('TELEGRAM_BOT_TOKEN')  # Para alertas

# Twitter/X (Playwright usa username/password, no API key)
TWITTER_USERNAME = os.getenv('TWITTER_USERNAME')
TWITTER_PASSWORD = os.getenv('TWITTER_PASSWORD')

# =============================================================================
# FILTROS DE SEGURIDAD DE TOKENS
# =============================================================================

TOKEN_FILTERS = {
    # Liquidez en USD
    'liquidity_min': 5000,          # Liquidez mínima
    'liquidity_max': 1000000,       # Liquidez máxima (None = sin límite)

    # Volumen 24h
    'volume_24h_min': 2000,         # Volumen mínimo 24h
    'volume_24h_max': None,         # Volumen máximo (None = sin límite)

    # Holders
    'holders_min': 50,              # Holders mínimos
    'holders_max': 10000,           # Holders máximos (None = sin límite)

    # Edad del contrato (HORAS)
    'contract_age_min_hours': 6,    # Edad mínima (ej: 1 hora, 6 horas, 24 horas)
    'contract_age_max_hours': 24,   # Edad máxima (None = sin límite)

    # Concentración de holders
    'top10_holders_max_pct': 50,    # Top 10 holders max % de supply (0-100)

    # Market Cap
    'market_cap_min': 10000,        # Market cap mínimo
    'market_cap_max': 5000000,      # Market cap máximo (None = sin límite)

    # Transacciones
    'tx_count_min': 100,            # Transacciones mínimas en 24h
    'tx_count_max': None,           # Transacciones máximas (None = sin límite)
}

# =============================================================================
# CHAINS Y DEXS A MONITORIZAR
# =============================================================================

CHAINS_TO_MONITOR = ['sol', 'eth', 'base']  # Solana, Ethereum, Base

# =============================================================================
# SCORING - PESOS Y UMBRALES
# =============================================================================

# Pesos del scoring compuesto (debe sumar 1.0)
SCORING_WEIGHTS = {
    'social': 0.4,       # 40% peso social
    'onchain': 0.4,      # 40% peso on-chain
    'risk': 0.2,         # 20% peso risk (se resta)
}

# Umbrales de score
SCORE_THRESHOLDS = {
    'high_confidence': 70,    # Score > 70 = high confidence (comprar)
    'medium_confidence': 50,  # Score 50-70 = medium (considerar)
    'low_confidence': 50,     # Score < 50 = low (evitar)
}

# Pesos del Social Score (debe sumar 1.0)
SOCIAL_WEIGHTS = {
    'mentions_count': 0.3,      # Número de menciones
    'mention_velocity': 0.4,    # Velocidad de menciones (aceleración)
    'engagement': 0.2,          # Engagement (likes, upvotes, etc)
    'influencers': 0.1,         # Influencers mencionando
}

# Pesos del On-Chain Score (debe sumar 1.0)
ONCHAIN_WEIGHTS = {
    'liquidity_depth': 0.3,     # Profundidad de liquidez
    'volume_mc_ratio': 0.3,     # Ratio volumen/market cap
    'holder_distribution': 0.2, # Distribución de holders
    'transaction_activity': 0.2, # Actividad de transacciones
}

# Pesos del Risk Score (debe sumar 1.0)
RISK_WEIGHTS = {
    'contract_age': 0.3,        # Edad del contrato
    'audit_status': 0.3,        # Estado de auditoría
    'team_doxxed': 0.2,         # Team doxxed o anon
    'contract_renounced': 0.2,  # Contract renounced
}

# =============================================================================
# DETECCIÓN DE TRENDS
# =============================================================================

# Keywords de AI a monitorizar
AI_KEYWORDS = [
    'openai', 'gpt', 'chatgpt', 'claude', 'anthropic',
    'gemini', 'google', 'deepmind',
    'moltenbot', 'molten', 'runway', 'midjourney', 'stable diffusion',
    'agent', 'llm', 'rag', 'finetuning', 'prompt engineering',
    'ai', 'artificial intelligence', 'machine learning', 'ml'
]

# Keywords de Crypto a monitorizar
CRYPTO_KEYWORDS = [
    'solana', 'sol', 'eth', 'ethereum', 'base',
    'memecoin', 'token', 'coin', 'airdrop', 'launch',
    '100x', 'gem', 'moon', 'alpha', 'beta',
    'presale', 'ido', 'ico'
]

# Subreddits a monitorizar
SUBREDDITS_TO_MONITOR = [
    'CryptoCurrency',
    'altcoin',
    'CryptoMoonShots',
    'solana',
    'ethereum',
    'artificial',
    'MachineLearning'
]

# Cuentas de Twitter a seguir
TWITTER_ACCOUNTS_TO_FOLLOW = [
    'openai',
    'anthropic',
    'googledm',
    'solana',
    'base',
    'VitalikButerin'
]

# Hashtags a monitorizar
HASHTAGS_TO_MONITOR = [
    '#AI', '#CryptoAI', '#Solana', '#Memecoin',
    '#Crypto', '#DeFi', '#Web3'
]

# Umbral de detección de trend (menciones por hora)
TREND_DETECTION_THRESHOLDS = {
    'mentions_per_hour_min': 10,    # Mínimo menciones/hora para considerar trend
    'velocity_min': 2.0,            # Mínimo velocidad (2x menciones vs hora anterior)
    'acceleration_min': 1.5,        # Mínimo aceleración (1.5x velocidad vs antes)
}

# =============================================================================
# POSITION SIZING (GESTIÓN DE PORTAFOLIO)
# =============================================================================

# Capital total a invertir
TOTAL_CAPITAL = 500  # USD

# Position sizing por nivel de riesgo
POSITION_SIZING = {
    'high_confidence': {
        'max_position_pct': 0.05,    # 5% del capital por token
        'max_total_pct': 0.50,       # 50% total en high confidence
    },
    'medium_confidence': {
        'max_position_pct': 0.03,    # 3% del capital por token
        'max_total_pct': 0.30,       # 30% total en medium confidence
    },
    'low_confidence': {
        'max_position_pct': 0.01,    # 1% del capital por token
        'max_total_pct': 0.10,       # 10% total en low confidence
    },
}

# =============================================================================
# ALERTAS Y SEÑALES
# =============================================================================

ALERT_CONFIG = {
    # Entry signals
    'entry_threshold': 70,           # Enviar alerta entry si score > 70

    # Take profit levels (porcentajes de ganancia)
    'take_profit_levels': [50, 100, 300, 500, 1000],  # % ganancia
    'take_profit_sell_pct': [25, 25, 25, 15, 10],      # % a vender

    # Stop loss
    'stop_loss_pct': -50,            # Stop loss a -50%

    # Warning alerts
    'liquidity_drop_pct': -30,       # Warning si liquidez cae 30% en 1h
    'holder_concentration_max': 70,  # Warning si top10 > 70%
    'volume_drop_pct': -50,          # Warning si volumen cae 50% en 1h
}

# =============================================================================
# FRECUENCIA DE MONITOREO
# =============================================================================

MONITORING_INTERVALS = {
    'trend_detection_seconds': 300,    # Detectar trends cada 5 minutos
    'token_search_seconds': 60,        # Buscar tokens cada 1 minuto
    'scoring_seconds': 120,            # Scorear tokens cada 2 minutos
    'alert_check_seconds': 30,         # Check alertas cada 30 segundos
    'portfolio_update_seconds': 60,    # Actualizar portfolio cada 1 minuto
}

# =============================================================================
# DATABASE
# =============================================================================

DB_PATH = 'data/crypto_trend_bot.db'

# =============================================================================
# LOGGING
# =============================================================================

LOG_LEVEL = 'INFO'  # DEBUG, INFO, WARNING, ERROR, CRITICAL
LOG_FILE = 'logs/bot.log'
LOG_FORMAT = '%(asctime)s - %(name)s - %(levelname)s - %(message)s'

# =============================================================================
# DASHBOARD
# =============================================================================

DASHBOARD_PORT = 8501
DASHBOARD_HOST = 'localhost'

# =============================================================================
# CONFIGURACIÓN AVANZADA
# =============================================================================

# Delays para evitar bans (segundos)
DELAYS = {
    'twitter_min': 2,     # Mínimo 2 segundos entre acciones
    'twitter_max': 10,    # Máximo 10 segundos entre acciones
    'reddit_min': 1,
    'reddit_max': 5,
    'telegram_min': 1,
    'telegram_max': 3,
}

# Número máximo de tokens a trackear simultáneamente
MAX_TOKENS_TRACKING = 50

# Número máximo de trends a procesar simultáneamente
MAX_TRENDS_PROCESSING = 20

# Habilitar/deshabilitar features
FEATURES = {
    'twitter_collector': True,
    'reddit_collector': True,
    'telegram_collector': True,
    'token_searcher': True,
    'scoring': True,
    'alerts': True,
    'dashboard': True,
    'portfolio_tracking': True,
}
```

---

## Plan de Implementación - 2 Días

### Día 1: Core Engine + Data Collection (8-10 horas)

#### Mañana (4-5h): Setup & Data Sources
1. ✅ Setup del proyecto:
   - Crear estructura de carpetas
   - Crear `config.py` con todos los parámetros configurables
   - Crear `requirements.txt`
   - Setup SQLite database (`database.py`)

2. ✅ Implementar **Reddit Collector** (`collectors/reddit_collector.py`):
   - Usar PRAW con cuenta propia
   - Monitorizar subreddits configurados en `config.py`
   - Extraer posts con upvotes anómalos
   - Guardar en DB

3. ✅ Implementar **Twitter Agent** (`collectors/twitter_agent.py`):
   - Usar Playwright para browser automation
   - Login con cuenta propia (guardar sesión)
   - Navegar a hashtags y cuentas de `config.py`
   - Extraer tweets con engagement anómalo
   - Guardar en DB

4. ✅ Implementar **Telegram Agent** (`collectors/telegram_agent.py`):
   - Usar Telethon con cuenta propia
   - Unirse a canales de `config.py`
   - Leer mensajes y extraer tickers
   - Guardar en DB

#### Tarde (4-5h): Trend Detection & Token Search
5. ✅ Implementar **Trend Detector** (`processors/trend_detector.py`):
   - Leer menciones de DB
   - Calcular velocity score (menciones/hora, aceleración)
   - Detectar spikes usando umbrales de `config.py`
   - Guardar trends detectados

6. ✅ Implementar **Term Extractor** (`processors/term_extractor.py`):
   - Extraer keywords de trends
   - Generar variaciones (suffixes, phonetics)
   - Usar keywords de `config.py`
   - Guardar términos candidatos

7. ✅ Implementar **Token Searcher** (`processors/token_searcher.py`):
   - Consultar DexScreener API para cada término
   - Extraer métricas on-chain
   - Soportar chains de `config.py`

8. ✅ Implementar **Token Verifier** (`processors/token_verifier.py`):
   - Aplicar filtros de `config.py` TOKEN_FILTERS
   - Verificar liquidez, holders, contract age, etc
   - Rechazar tokens que no pasan filtros
   - Guardar tokens verificados

**Deliverable Día 1**: Bot que detecta trends y busca tokens con filtros configurables

---

### Día 2: Scoring System + Alertas (8-10 horas)

#### Mañana (4-5h): Scoring & Risk Management
9. ✅ Implementar **Social Scorer** (`scorers/social_scorer.py`):
   - Calcular mentions count
   - Calcular mention velocity
   - Calcular engagement score
   - Contar influencers mencionando
   - Usar pesos de `config.py` SOCIAL_WEIGHTS
   - Retornar score 0-40

10. ✅ Implementar **On-Chain Scorer** (`scorers/onchain_scorer.py`):
    - Calcular liquidity depth score
    - Calcular volume/mc ratio
    - Calcular holder distribution
    - Calcular transaction activity
    - Usar pesos de `config.py` ONCHAIN_WEIGHTS
    - Retornar score 0-40

11. ✅ Implementar **Risk Scorer** (`scorers/risk_scorer.py`):
    - Evaluar contract age
    - Verificar audit status
    - Verificar si team es doxxed
    - Verificar si contract es renounced
    - Usar pesos de `config.py` RISK_WEIGHTS
    - Retornar score 0-20

12. ✅ Implementar **Composite Scorer** (`scorers/composite_scorer.py`):
    - Combinar social + onchain - risk
    - Usar pesos de `config.py` SCORING_WEIGHTS
    - Normalizar a 0-100
    - Guardar score histórico en DB
    - Retornar ranking de tokens

#### Tarde (4-5h): Alertas + Dashboard
13. ✅ Implementar **Telegram Bot** (`alerts/telegram_bot.py`):
    - Crear bot con python-telegram-bot
    - Enviar alertas a usuario
    - Formatear mensajes con métricas

14. ✅ Implementar **Alert Manager** (`alerts/alert_manager.py`):
    - Monitorear scores de tokens
    - Enviar entry signals cuando score > threshold de `config.py`
    - Enviar take profit signals según niveles de `config.py`
    - Enviar stop loss signals
    - Enviar warnings (liquidity drop, holder concentration)
    - Usar ALERT_CONFIG de `config.py`

15. ✅ Implementar **Streamlit Dashboard** (`dashboard/app.py`):
    - Mostrar trends detectados
    - Top 10 tokens por score
    - Métricas en tiempo real
    - Histórico de alertas
    - Filtros interactivos

16. ✅ Implementar **Portfolio Tracker** (`portfolio/tracker.py`):
    - Tracking manual de posiciones
    - Calcular P&L
    - Position sizing usando `config.py`

17. ✅ Implementar **Main Bot Loop** (`main.py`):
    - Orquestar todos los componentes
    - Usar intervals de `config.py`
    - Error handling y retry logic
    - Logging

18. ✅ Testing y debugging (2h):
    - Probar cada componente
    - Ajustar parámetros de `config.py`
    - Correr 24h stress test

**Deliverable Día 2**: Sistema completo funcionando 24/7 con alertas automáticas

---

## requirements.txt

```
# Data Collection
praw>=7.7.1
playwright>=1.40.0
telethon>=1.34.0

# APIs
requests>=2.31.0

# Data Processing
pandas>=2.1.0
numpy>=1.24.0

# Database
sqlite3  # Built-in

# Alerts
python-telegram-bot>=20.7

# Dashboard
streamlit>=1.29.0

# Environment
python-dotenv>=1.0.0

# Logging
colorlog>=6.8.0

# Scheduling
schedule>=1.2.0

# Web Scraping
beautifulsoup4>=4.12.0
```

---

## .env.example

```bash
# Reddit API (obtener en: https://www.reddit.com/prefs/apps)
REDDIT_CLIENT_ID=your_reddit_client_id
REDDIT_CLIENT_SECRET=your_reddit_client_secret

# Telegram API (obtener en: https://my.telegram.org)
TELEGRAM_API_ID=your_telegram_api_id
TELEGRAM_API_HASH=your_telegram_api_hash
TELEGRAM_PHONE=+1234567890
TELEGRAM_BOT_TOKEN=your_telegram_bot_token

# Twitter/X
TWITTER_USERNAME=your_twitter_username
TWITTER_PASSWORD=your_twitter_password

# Database
DB_PATH=data/crypto_trend_bot.db

# Logging
LOG_LEVEL=INFO
```

---

## Schema de Base de Datos (SQLite)

```sql
-- Trends detectados
CREATE TABLE trends (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    source TEXT NOT NULL,  -- twitter, reddit, telegram
    detected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    velocity_score INTEGER,
    mentions_count INTEGER,
    is_active BOOLEAN DEFAULT 1,
    UNIQUE(name, source, detected_at)
);

-- Términos extraídos de trends
CREATE TABLE terms (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    trend_id INTEGER REFERENCES trends(id),
    term TEXT NOT NULL,
    term_type TEXT,  -- direct, variation, slang
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tokens encontrados
CREATE TABLE tokens (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    contract_address TEXT UNIQUE NOT NULL,
    symbol TEXT NOT NULL,
    name TEXT,
    chain TEXT,  -- eth, sol, base
    dex TEXT,
    liquidity_usd REAL,
    volume_24h_usd REAL,
    market_cap REAL,
    holders_count INTEGER,
    contract_age_hours INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_verified BOOLEAN DEFAULT 0
);

-- Scores históricos
CREATE TABLE token_scores (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    token_id INTEGER REFERENCES tokens(id),
    composite_score INTEGER,
    social_score INTEGER,
    onchain_score INTEGER,
    risk_score INTEGER,
    scored_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Alertas enviadas
CREATE TABLE alerts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    token_id INTEGER REFERENCES tokens(id),
    alert_type TEXT,  -- entry, take_profit, stop_loss
    message TEXT,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Métricas sociales time-series
CREATE TABLE social_metrics (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    token_id INTEGER REFERENCES tokens(id),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    mentions_count INTEGER,
    velocity INTEGER,
    sentiment REAL,
    influencers_count INTEGER
);

-- Portfolio tracking (manual input)
CREATE TABLE portfolio (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    token_id INTEGER REFERENCES tokens(id),
    entry_price REAL,
    amount_usd REAL,
    quantity REAL,
    bought_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status TEXT DEFAULT 'open'  -- open, closed
);

-- Índices
CREATE INDEX idx_tokens_contract ON tokens(contract_address);
CREATE INDEX idx_tokens_symbol ON tokens(symbol);
CREATE INDEX idx_token_scores_token ON token_scores(token_id);
CREATE INDEX idx_portfolio_status ON portfolio(status);
```

---

## Testing End-to-End

### Test Plan

#### 1. Test de Data Collection
- ✅ Reddit collector: Extraer 10 posts de r/CryptoCurrency
- ✅ Twitter agent: Navegar a #AI y extraer 5 tweets
- ✅ Telegram agent: Leer últimos mensajes de 1 canal

#### 2. Test de Trend Detection
- ✅ Simular trend artificial (mencionar "TESTTOKEN" en Reddit)
- ✅ Verificar que trend_detector lo detecta en <10 min

#### 3. Test de Token Search
- ✅ Buscar tokens conocidos (ej: BONK en SOL, PEPE en ETH)
- ✅ Verificar que DexScreener API devuelve datos correctos

#### 4. Test de Filtros Configurables
- ✅ Cambiar `contract_age_min_hours` a 1 en config.py
- ✅ Verificar que solo pasan tokens >1 hora de edad
- ✅ Cambiar a 24 horas y verificar que ahora solo pasan tokens >24h

#### 5. Test de Scoring
- ✅ Cambiar pesos en `SCORING_WEIGHTS` de config.py
- ✅ Verificar que el scoring cambia según los nuevos pesos
- ✅ Scorear token de alta calidad (ej: BONK)
- ✅ Scorear token obvio de scam

#### 6. Test de Alertas
- ✅ Cambiar `entry_threshold` a 60 en config.py
- ✅ Verificar que ahora se envían más alertas
- ✅ Cambiar take profit levels
- ✅ Verificar que las alertas de take profit usan nuevos niveles

#### 7. Test de Dashboard
- ✅ Abrir Streamlit dashboard
- ✅ Verificar que muestra trends, tokens, scores
- ✅ Verificar que los filtros funcionan

#### 8. 24h Stress Test
- ✅ Dejar bot corriendo 24 horas
- ✅ Monitorear logs
- ✅ Verificar uptime >95%

---

## Gestión de Riesgo (Capital $100-500)

### Estrategia: "Shotgun Approach"

```
Capital Total: $500
Max por token: $25 (5%)
Número de posiciones: 5-10 simultáneas

Ejemplo de portfolio:
- Token A (score 85): $25  → 50x = $1,250
- Token B (score 82): $25  → Rug = $0
- Token C (score 78): $25  → Rug = $0
- Token D (score 75): $25  → 10x = $250
- Token E (score 72): $25  → Rug = $0

Resultado: +1 token 50x, +1 token 10x, -3 tokens rugs
Ganancia: ($1,250 + $250) - $100 = $1,400 (+280%)
```

### Position Sizing Calculator

```python
def calculate_position_size(capital, risk_score):
    """
    Usa POSITION_SIZING de config.py
    """
    if risk_score >= 70:
        return capital * config.POSITION_SIZING['high_confidence']['max_position_pct']
    elif risk_score >= 50:
        return capital * config.POSITION_SIZING['medium_confidence']['max_position_pct']
    else:
        return capital * config.POSITION_SIZING['low_confidence']['max_position_pct']
```

---

## Riesgos y Mitigación

### Riesgo 1: Scams y Rug Pulls 🚨
- **Realidad**: 95-99% de memecoins son scams
- **Con $100-500**: No puedes permitirte perder mucho

**Mitigación** (todo configurable en config.py):
- ✅ Max position sizing: 1-5% del capital (configurable)
- ✅ Diversificación: 5-10 tokens simultáneos
- ✅ Filtros estrictos:
  - Liquidez > $5,000 (configurable)
  - Holders > 50 (configurable)
  - Contract age > 6h (configurable: 1h-24h)
  - Top 10 holders < 50% (configurable)
- ✅ Stop loss: -50% (configurable)
- ✅ Take profit progresivo (configurable)

### Riesgo 2: Ban de Cuentas
**Mitigación**:
- ✅ Delays aleatorios (configurable en DELAYS)
- ✅ No dar like/retweet automáticamente
- ✅ Crear cuentas dedicadas

### Riesgo 3: Emotional Trading
**Mitigación**:
- ✅ Seguir señales del bot ciegamente
- ✅ No chasing
- ✅ Journaling

---

## Disclaimer ⚠️

**ESTE BOT ES UNA HERRAMIENTA DE INVESTIGACIÓN, NO CONSEJO FINANCIERO**

- Los memecoins son extremadamente arriesgados
- Es posible perder todo el capital invertido
- Nunca inviertas dinero que no puedes permitirte perder
- Empieza con cantidades pequeñas ($100-500)
- El bot puede fallar, dar falsos positivos
- Tú eres responsable de tus decisiones de trading

---

## Summary

**Objetivo**: Bot para detectar trends de AI y encontrar tokens temprano (10x-100x)

**Stack**: Python + Playwright + PRAW + Telethon + DexScreener + SQLite (100% gratis)

**Timeline**: 2 días de implementación

**Capital**: $100-500 con diversificación

**Key Feature**: **TODOS los filtros y parámetros son configurables en `config.py`**

**Expected Outcome**: Edge de 1-2 horas, permitiendo entrar temprano en tokens prometedores
