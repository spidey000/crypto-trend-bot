# Crypto Trend Bot - Sources Feed Design
## Sistema de Obtención de Información - Diseño del Feed

---

## Arquitectura del Feed de Fuentes

```
┌─────────────────────────────────────────────────────────────┐
│                    SOURCES FEED LAYER                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   REDDIT     │  │   TWITTER    │  │  TELEGRAM    │      │
│  │   FEED       │  │   FEED       │  │   FEED       │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                  │              │
│         └─────────────────┴──────────────────┘              │
│                           │                                  │
│                    ┌──────▼──────┐                           │
│                    │  KEYWORD    │                           │
│                    │  EXTRACTOR  │                           │
│                    └──────┬──────┘                           │
│                           │                                  │
│                    ┌──────▼──────┐                           │
│                    │   FILTER    │                           │
│                    │  ENGINE     │                           │
│                    └──────┬──────┘                           │
│                           │                                  │
│                    ┌──────▼──────┐                           │
│                    │  TREND      │                           │
│                    │  DETECTOR   │                           │
│                    └──────┬──────┘                           │
│                           │                                  │
│                    ┌──────▼──────┐                           │
│                    │  RAW FEED   │                           │
│                    │  DATABASE   │                           │
│                    └─────────────┘                           │
└─────────────────────────────────────────────────────────────┘
```

---

## Fuente 1: REDDIT FEED

### Subreddits a Monitorear (Priorizados por Volume de AI/Crypto)

#### TIER 1 - Crypto General (Alto volumen)
```
1. r/CryptoCurrency     (1.5M members)   ⭐⭐⭐⭐⭐
2. r/altcoin            (200K members)   ⭐⭐⭐⭐
3. r/CryptoMoonShots    (150K members)   ⭐⭐⭐⭐⭐ (memecoins)
4. r/cryptocurrency    (400K members)   ⭐⭐⭐
```

#### TIER 2 - AI/Tech
```
5. r/artificial         (100K members)   ⭐⭐⭐⭐
6. r/MachineLearning   (2.5M members)   ⭐⭐⭐⭐
7. r/singularity       (300K members)   ⭐⭐⭐
8. r/OpenAI            (150K members)   ⭐⭐⭐⭐
```

#### TIER 3 - Chain Specific
```
9. r/solana            (150K members)   ⭐⭐⭐⭐
10. r/ethereum         (600K members)   ⭐⭐⭐⭐
11. r/BaseNetwork      (10K members)    ⭐⭐⭐
```

### Keywords para Reddit Feed

#### GRUPO A: Productos/Compañías AI (High Value - Estas son las que generan tokens)
```python
AI_PRODUCTS_KEYWORDS = [
    # Compañías Big Tech
    'openai', 'gpt', 'chatgpt', 'claude', 'anthropic',
    'gemini', 'google deepmind', 'bard',
    'microsoft', 'copilot',

    # Productos AI específicos (últimos 6 meses)
    'moltenbot', 'molten',           # ← Generó $MOLT
    'runway ml', 'runway',           # Video generation AI
    'midjourney',                    # Image generation
    'stable diffusion', 'stabilityai',
    'elevenlabs',                    # Voice AI
    'character.ai', 'character ai',
    'perplexity',                    # AI search
    'suno',                          # Music AI
    'pika',                          # Video AI
    'heygen',                        # Video avatar
    'synthesia',                     # Video AI

    # Frameworks/Librerías
    'langchain',
    'llamaindex', 'gpt index',
    'huggingface', 'hf',
    'autogpt', 'babyagi',
    'agent', 'agentgpt',

    # Términos técnicos AI
    'llm', 'large language model',
    'finetuning', 'fine tuning',
    'rag', 'retrieval augmented generation',
    'prompt engineering',
    'multimodal',
    'foundation model',
]
```

#### GRUPO B: Slang Crypto de Memecoins (Para detectar cuando alguien lanze un token)
```python
MEMECOIN_KEYWORDS = [
    # Indicadores de launch
    'launch', 'launching', 'launched',
    'airdrop', 'airdropping',
    'presale', 'pre-sale', 'ico',
    'fair launch',
    'tokenomics', 'token',

    # Indicadores de hype
    'moon', 'to the moon', 'mooning',
    'gem', 'gems', 'hidden gem',
    '100x', '1000x', '10x',
    'alpha', 'alpha call', 'alpha leak',
    'early', 'early bird',

    # Chain specific
    'solana', 'sol', 'solana memecoin',
    'eth', 'ethereum', 'eth memecoin',
    'base', 'base chain', 'coinbase base',
    'bonk', 'wif', 'doge', 'pepe',  # Ejemplos de memecoins exitosos

    # Varios
    'dev', 'developer', 'doxxed', 'doxxed dev',
    'contract', 'ca', 'contract address',
    'liquidity', 'lp',
]
```

#### GRUPO C: Términos de Acción Urgente (Alta prioridad de detección)
```python
URGENT_KEYWORDS = [
    'just launched',
    'launching in',
    'going live',
    'now live',
    'listing soon',
    'dextools', 'dexscreener',
    'buy now', 'don\'t miss',
    'last chance',
]
```

### Filtros de Reddit Feed

```python
REDDIT_FILTERS = {
    # Engagement mínimo para considerar un post
    'upvotes_min': 10,              # Mínimo 10 upvotes
    'upvotes_velocity': 5,          # Mínimo 5 upvotes/minuto

    # Tiempo
    'post_age_max_hours': 24,       # Solo posts de últimas 24h

    # Eliminar spam
    'remove_mod_posts': True,       # Ignorar posts de mods
    'remove_stickied': True,        # Ignorar stickied posts
    'min_comment_count': 3,         # Mínimo 3 comentarios

    # Palabras a ignorar (spam/scam)
    'blacklist_keywords': [
        'scam', 'rug', 'pump and dump',
        'giveaway', 'free money',
        'send eth', 'send sol',
    ],
}
```

### Extraction Template - Reddit

```python
# Cada post extraído debe tener:
{
    'source': 'reddit',
    'subreddit': 'r/CryptoMoonShots',
    'title': '🚀 MOLTENBOT TOKEN JUST LAUNCHED ON SOLANA 🚀',
    'content': 'Just saw this new AI token launching...',
    'author': 'crypto_anon',
    'upvotes': 156,
    'comments': 45,
    'created_utc': 1234567890,
    'url': 'https://reddit.com/...',
    'keywords_found': ['moltenbot', 'launched', 'solana'],
    'engagement_score': 8.5,  # Calculado: (upvotes + comments*2) / age_hours
    'velocity_score': 12.3,  # upvotes growth per hour
}
```

---

## Fuente 2: TWITTER/X FEED

### Estrategia: Agent-Browser con Playwright

#### Cuentas a Followear (AI Companies)
```python
TWITTER_AI_ACCOUNTS = [
    # Compañías
    '@openai',              # OpenAI oficial
    '@openainews',          # OpenAI news
    '@anthropic',           # Anthropic (Claude)
    '@googledeepmind',      # Google DeepMind
    '@googledevs',          # Google Developers
    '@msftcopilot',         # Microsoft Copilot
    '@runwayml',            # Runway ML
    '@midjourney',          # Midjourney
    '@stabilityai',         # Stability AI
    '@elevenlabsio',        # ElevenLabs
    '@huggingface',         # HuggingFace

    # Influencers AI (verifican trends)
    '@rowancheung',         # OpenAI researcher
    '@goodfellow_ian',      # AI researcher
    '@ylecun',              # Meta AI chief
    '@andrewyng',           # AI educator
    '@sama',                # Sam Altman
    '@fchollet',            # Keras creator
]
```

#### Cuentas a Followear (Crypto Influencers con Alpha en AI)
```python
TWITTER_CRYPTO_ACCOUNTS = [
    # General crypto (altcoin calls)
    '@AltcoinDaily',        # Altcoin news
    '@CoinBureau',          # Crypto education
    '@WhaleChart',          # Whale watching

    # Solana specific
    '@solana',              # Solana oficial
    '@SolanaActions',       # Solana actions
    '@solanacoin',          # Solana news

    # Memecoin influencers
    '@MozBased',            # Solana memecoins
    '@ZachXBT',             # Crypto investigator
    '@tayvano_',            # Crypto investigator

    # AI Crypto specific
    '@ai_crypto',           # AI crypto news (ejemplo)
    '@cryptomarket',        # General
]
```

### Keywords para Twitter Feed

#### Hashtags a Monitorear
```python
TWITTER_HASHTAGS = [
    # AI/Tech
    '#AI', '#ArtificialIntelligence', '#MachineLearning',
    '#GPT', '#ChatGPT', '#Claude', '#OpenAI',
    '#AIArt', '#GenerativeAI',

    # Crypto
    '#Crypto', '#DeFi', '#Web3',
    '#Solana', '#SOL', '#ETH', '#Ethereum', '#Base',

    # Trading/Launch
    '#Memecoin', '#Presale', '#Launch',
    '#100x', '#Gem', '#Alpha', '#Moon',
    '#Airdrop',
]
```

#### Search Queries (Twitter Search API / Browser)
```python
TWITTER_SEARCH_QUERIES = [
    # AI Product + Launch/Tokens
    '"OpenAI" OR "GPT" OR "Claude" (launch OR token OR coin)',
    '"moltenbot" OR "molten" (token OR coin)',
    '"runway" OR "midjourney" (token OR airdrop)',

    # AI + Crypto combo (high signal)
    '(AI OR "artificial intelligence") (Solana OR ETH OR Base)',

    # General memecoin launches (noise but needed)
    '(just launched OR launching) (Solana OR ETH OR Base)',
    'presale (Solana OR ETH OR Base)',

    # Urgent signals
    '(going live OR now live) token',
    'fair launch (token OR coin)',
]
```

### Filtros de Twitter Feed

```python
TWITTER_FILTERS = {
    # Engagement
    'likes_min': 50,              # Mínimo 50 likes
    'retweets_min': 5,            # Mínimo 5 retweets
    'replies_min': 3,             # Mínimo 3 replies

    # Tiempo
    'tweet_age_max_hours': 12,    # Solo tweets de últimas 12h

    # Excluir retweets (quiero contenido original)
    'exclude_retweets': True,

    # Excluir replies (quiero tweets originales)
    'exclude_replies': False,     # False porque a veces el alpha está en replies

    # Verified accounts preference
    'prefer_verified': True,      # Priorizar verified pero no excluir others

    # Blacklist
    'blacklist_users': [
        'scammer', 'bot',
        # Añadir usuarios known scammers
    ],
    'blacklist_keywords': [
        'scam', 'rug pull', 'giveaway',
        'send me', 'dm me',
        'click here', 'link in bio',
    ],
}
```

### Extraction Template - Twitter

```python
{
    'source': 'twitter',
    'author': '@openai',
    'author_verified': True,
    'author_followers': 2500000,
    'content': '🚀 We\'re excited to announce GPT-5 is coming...',
    'likes': 5420,
    'retweets': 1230,
    'replies': 456,
    'created_at': '2024-01-15T10:30:00Z',
    'url': 'https://twitter.com/openai/status/123456',
    'hashtags': ['#AI', '#GPT', '#OpenAI'],
    'mentions': ['@samaltman'],
    'keywords_found': ['gpt', 'openai', 'announcement'],
    'engagement_score': 9.2,   # (likes + retweets*3) / followers_millions
    'velocity_score': 45.3,    # likes growth per minute
    'is_retweet': False,
    'is_reply': False,
}
```

---

## Fuente 3: TELEGRAM FEED

### Canales a Monitorear

#### TIER 1 - Alpha Calls (High Quality)
```python
TELEGRAM_ALPHA_CHANNELS = [
    # Solana Alpha
    't.me/SolanaAlphaCalls',       # Ejemplo
    't.me/WhalesWatchSol',         # Whale watching

    # ETH Alpha
    't.me/EthGemHunters',           # Ejemplo

    # Base Network
    't.me/BaseMemeCoins',           # Ejemplo

    # General AI Crypto
    't.me/AICryptoNews',            # Ejemplo
]
```

#### TIER 2 - News/Updates
```python
TELEGRAM_NEWS_CHANNELS = [
    't.me/OpenAIUpdates',
    't.me/CryptoDailyNews',
    't.me/SolanaNews',
]
```

### Keywords para Telegram Feed

#### Mismo sistema que Reddit + Twitter
```python
# Telegram tiene un lenguaje más informal/código corto
TELEGRAM_KEYWORDS = {
    # AI products (mismos que antes)
    'ai_products': [
        'gpt', 'openai', 'claude', 'anthropic',
        'molten', 'moltenbot', 'runway', 'midjourney',
    ],

    # Crypto slang (más informal que Twitter)
    'crypto_slang': [
        '🚀', 'moon', 'gem', 'alpha',
        'tg:', 't.me/',  # Links a otros canales/grupos
        'ca:', 'contract:',  # Contract address
        'lp:', 'liquidity:',
    ],

    # Action indicators
    'action': [
        'buying', 'filled my bag', 'ape',
        'launching', 'live', 'listed',
        'pumping', 'pumped',
    ],
}
```

### Filtros de Telegram Feed

```python
TELEGRAM_FILTERS = {
    # Canal reputation
    'min_channel_members': 1000,   # Mínimo 1000 miembros
    'channel_age_days_min': 30,    # Canal debe tener >30 días

    # Mensaje
    'message_views_min': 50,       # Mínimo 50 views

    # Tiempo
    'message_age_max_hours': 6,    # Solo mensajes de últimas 6h

    # Evitar spam
    'ignore_links': True,          # Ignorar msgs con links externos (scam)
    'ignore_forwarded': True,      # Ignorar msgs reenviados
}
```

### Extraction Template - Telegram

```python
{
    'source': 'telegram',
    'channel': 'SolanaAlphaCalls',
    'channel_members': 15420,
    'message': '🚀 $MOLT - MoltenBot AI token just launched on Solana! CA: xyz123...',
    'sender': 'Admin',
    'sender_id': 123456,
    'views': 842,
    'forwards': 12,
    'replies': 8,
    'timestamp': 1234567890,
    'url': 't.me/SolanaAlphaCalls/12345',
    'keywords_found': ['molt', 'moltenbot', 'launched', 'solana', 'ca:'],
    'tickers_found': ['MOLT'],
    'contract_addresses': ['xyz123'],
    'engagement_score': 5.3,  # views / channel_members * 100
}
```

---

## Keyword Extractor - Motor Central

### Sistema de Puntuación de Keywords

```python
KEYWORD_SCORING = {
    # HIGH PRIORITY (50 puntos)
    'ai_products_new': [
        # Si se menciona un producto AI que NO tenía tokens antes
        'moltenbot', 'suno', 'pika', 'heygen',  # Nuevos productos
    ],

    # MEDIUM-HIGH PRIORITY (30 puntos)
    'ai_companies_big': [
        'openai', 'anthropic', 'google deepmind',
    ],

    # MEDIUM PRIORITY (20 puntos)
    'crypto_tier1': [
        'solana', 'ethereum', 'base',
    ],

    # LOWER PRIORITY (10 puntos)
    'general_ai': [
        'ai', 'gpt', 'llm', 'agent',
    ],

    # CONTEXTUAL WORDS (multiplicador)
    'launch_indicators': [
        'launch', 'launched', 'just launched',
        'token', 'coin', 'airdrop',
        'live', 'now live',
    ],
}
```

### Algoritmo de Extracción

```python
def extract_keywords_scored(text, source):
    """
    Extrae keywords y les asigna un score

    Returns:
        {
            'keywords': ['moltenbot', 'launched', 'solana'],
            'tickers': ['MOLT'],
            'contract_addresses': ['xyz123'],
            'total_score': 85,  # Suma de scores
            'priority': 'high',  # high/medium/low
        }
    """
    pass
```

---

## Filter Engine - Lógica de Detección de Trends

### Velocity Scoring

```python
def calculate_velocity_score(keyword, mentions_history):
    """
    Calcula qué tan rápido está creciendo un keyword

    Args:
        keyword: 'moltenbot'
        mentions_history: [10, 15, 30, 80, 200]  # últimas 5 horas

    Returns:
        {
            'keyword': 'moltenbot',
            'current_mentions': 200,
            'velocity': 4.5,          # Crecimiento por hora
            'acceleration': 2.3,      # Cambio en velocidad
            'score': 95,              # 0-100
        }
    """
    # Calcular crecimiento
    # Si crece >2x por hora → HIGH PRIORITY
    # Si crece >1.5x por hora → MEDIUM PRIORITY
    pass
```

### Trend Detection Algorithm

```python
TREND_THRESHOLDS = {
    'mentions_min': 10,             # Mínimo 10 menciones totales
    'velocity_min': 2.0,            # Mínimo 2x crecimiento
    'acceleration_min': 1.5,        # Mínimo 1.5x aceleración
    'sources_min': 2,               # Mínimo 2 fuentes diferentes
    'keywords_score_min': 50,       # Mínimo 50 puntos de keywords
}

def detect_trend(raw_feed_data):
    """
    Analiza raw feed y detecta trends

    Returns:
        [
            {
                'trend_name': 'moltenbot',
                'keywords': ['moltenbot', 'molten', 'ai bot'],
                'sources': ['reddit', 'twitter', 'telegram'],
                'mentions_total': 450,
                'velocity_score': 85,
                'acceleration_score': 90,
                'keyword_score': 75,
                'composite_score': 87,  # Promedio ponderado
                'detected_at': '2024-01-15T10:30:00Z',
                'priority': 'critical',  # critical/high/medium/low
            }
        ]
    """
    pass
```

---

## Raw Feed Database - Estructura

```sql
-- Raw feed de todas las menciones
CREATE TABLE raw_feed (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source TEXT NOT NULL,              -- reddit, twitter, telegram
    source_id TEXT NOT NULL,           -- post_id, tweet_id, msg_id
    source_subreddit TEXT,             -- Para Reddit
    source_channel TEXT,               -- Para Telegram
    author TEXT,
    author_verified BOOLEAN,
    author_followers INTEGER,
    content TEXT NOT NULL,
    url TEXT,

    -- Engagement
    upvotes INTEGER,
    likes INTEGER,
    retweets INTEGER,
    replies INTEGER,
    views INTEGER,

    -- Timestamps
    created_at TIMESTAMP,
    scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    -- Extracted data
    keywords_found TEXT,               -- JSON array
    tickers_found TEXT,                -- JSON array
    contract_addresses TEXT,           -- JSON array

    -- Scores
    engagement_score REAL,
    velocity_score REAL,
    keyword_score REAL,
    priority TEXT,                     -- critical/high/medium/low

    UNIQUE(source, source_id)
);

-- Índices para queries rápidas
CREATE INDEX idx_raw_feed_created ON raw_feed(created_at);
CREATE INDEX idx_raw_feed_keywords ON raw_feed(keywords_found);
CREATE INDEX idx_raw_feed_priority ON raw_feed(priority);
CREATE INDEX idx_raw_feed_source ON raw_feed(source);
```

---

## Implementación - Archivos del Feed System

```
crypto-trend-bot/
├── feed/
│   ├── __init__.py
│   ├── reddit_feed.py           # Reddit feed collector
│   ├── twitter_feed.py          # Twitter feed collector (Playwright)
│   ├── telegram_feed.py         # Telegram feed collector
│   ├── keyword_extractor.py     # Extractor central de keywords
│   ├── filter_engine.py         # Motor de filtros
│   ├── trend_detector.py        # Detector de trends
│   └── feed_database.py         # Database del raw feed
```

---

## Próximos Pasos

1. **Implementar Keyword Extractor primero** (el corazón del sistema)
2. **Testear con Reddit feed** (más fácil que Twitter)
3. **Añadir Twitter feed** (Playwright)
4. **Añadir Telegram feed**
5. **Implementar Trend Detector**
6. **Calibrar umbrales** con datos reales

## Archivo Único de Configuración del Feed

```python
# feed_config.py - TODAS las fuentes y keywords en un solo archivo

REDDIT_CONFIG = {
    'subreddits': [...],
    'keywords': {...},
    'filters': {...},
}

TWITTER_CONFIG = {
    'accounts_to_follow': [...],
    'hashtags': [...],
    'search_queries': [...],
    'filters': {...},
}

TELEGRAM_CONFIG = {
    'channels': [...],
    'keywords': {...},
    'filters': {...},
}

KEYWORD_SCORING = {...}

TREND_THRESHOLDS = {...}
```

---

## Resumen

**Objetivo del Feed System**: Obtener menciones de AI/Crypto de 3 fuentes, extraer keywords, detectar trends temprano.

**Key Insight**: Los keywords de **productos AI específicos** (moltenbot, runway, etc.) son más valiosos que keywords genéricos (AI, GPT).

**Estrategia**:
1. Monitorear productos AI específicos
2. Detectar menciones combinadas con "launch/token"
3. Calcular velocity de menciones
4. Priorizar trends con crecimiento acelerado
