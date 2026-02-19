# AGENTS.md - RAG System Backend (Monolito Modular)

## 📋 Información del Proyecto

**Nombre:** RAG System Backend  
**Tipo:** Monolito Modular con FastAPI  
**Versión:** 1.0.0  
**Python:** 3.11+  
**LLM:** Google Gemini (Gratuito)

## 🎯 Objetivo del Proyecto

Sistema backend **monolítico modular** que integra TODAS las funcionalidades:

1. **Ingesta de Documentos** - Desde Google Sheets
2. **Procesamiento RAG** - Chunking + Embeddings con Gemini
3. **Vector Store** - Azure AI Search o alternativa gratuita
4. **API REST + WebSocket** - Para frontend
5. **Generación de Respuestas** - Con Gemini Chat
6. **Gestión de Conversaciones** - CRUD completo
7. **CLI** - Comandos administrativos

### ¿Por qué Monolito Modular?

```
MONOLITO MODULAR vs MICROSERVICIOS

✅ Monolito Modular:
- Un solo despliegue
- Transacciones simples
- Debugging fácil
- Menor complejidad operacional
- Módulos independientes dentro
- Puede evolucionar a microservicios

❌ Microservicios (para este caso):
- Complejidad de red
- Transacciones distribuidas complejas
- Debugging difícil
- Mayor overhead operacional
- Innecesario para escala inicial
```

### ¿Por qué Gemini?

```
GEMINI vs OpenAI

✅ Gemini:
- GRATIS (con límites generosos)
- API Key sin tarjeta de crédito
- Embeddings + Chat en un SDK
- 1 millón tokens/mes gratis
- text-embedding-004: 768 dims
- gemini-1.5-flash: Rápido y gratuito

Límites gratuitos:
- 15 requests/minuto
- 1 millón tokens/mes
- 32k context window
```

## 🏗️ Arquitectura: Monolito Modular

### Diagrama de Alto Nivel

```
┌─────────────────────────────────────────────────────────┐
│         RAG SYSTEM BACKEND (Monolito Modular)           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   Module    │  │   Module    │  │   Module    │    │
│  │    CHAT     │  │    RAG      │  │    LLM      │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
│         ↑                ↑                 ↑           │
│         └────────────────┴─────────────────┘           │
│                          │                             │
│                   ┌──────▼──────┐                      │
│                   │  API Layer  │                      │
│                   │ (FastAPI +  │                      │
│                   │  WebSocket) │                      │
│                   └──────┬──────┘                      │
└──────────────────────────┼──────────────────────────────┘
                           │
                           ▼
                    Frontend React
```

### Módulos del Sistema

```yaml
modulos:
  shared:
    descripcion: "Código compartido entre módulos"
    contenido: ["types", "exceptions", "utils", "config"]
    
  chat:
    descripcion: "Gestión de conversaciones y mensajes"
    responsabilidades:
      - "CRUD de conversaciones"
      - "Gestión de mensajes"
      - "Historial de chat"
    
  rag:
    descripcion: "Sistema completo RAG"
    responsabilidades:
      - "Ingesta desde Google Sheets"
      - "Chunking de documentos"
      - "Generación de embeddings (Gemini)"
      - "Búsqueda vectorial"
      - "Construcción de contexto"
    
  llm:
    descripcion: "Integración con Gemini"
    responsabilidades:
      - "Chat con streaming"
      - "Embeddings"
      - "Rate limiting"
      - "Error handling"
    
  storage:
    descripcion: "Persistencia de datos"
    responsabilidades:
      - "En memoria (Fase 1)"
      - "PostgreSQL (Fase 2)"
      - "Caché con Redis (Fase 3)"
    
  api:
    descripcion: "Capa de presentación"
    responsabilidades:
      - "REST endpoints"
      - "WebSocket handlers"
      - "Validación de requests"
      - "Serialización de responses"
    
  cli:
    descripcion: "Comandos administrativos"
    responsabilidades:
      - "Ingesta de documentos"
      - "Rebuild de índices"
      - "Mantenimiento"

comunicacion_entre_modulos:
  regla: "Solo a través de interfaces públicas (api/__init__.py)"
  prohibido: "Importar internals de otros módulos"
  ejemplo_correcto: "from src.modules.rag.api import search_documents"
  ejemplo_incorrecto: "from src.modules.rag.domain.services import ..."
```

## 📁 Estructura de Carpetas Completa

```
rag-system-backend/
├── src/
│   ├── __init__.py
│   │
│   ├── shared/                    # SHARED KERNEL
│   │   ├── __init__.py
│   │   ├── types/
│   │   │   ├── __init__.py
│   │   │   └── common.py         # Types compartidos
│   │   │
│   │   ├── exceptions/
│   │   │   ├── __init__.py
│   │   │   └── base.py           # Excepciones base
│   │   │
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   ├── logger.py
│   │   │   └── dates.py
│   │   │
│   │   └── config/
│   │       ├── __init__.py
│   │       └── settings.py       # Settings globales
│   │
│   ├── modules/                   # MÓDULOS
│   │   ├── __init__.py
│   │   │
│   │   ├── chat/                  # MÓDULO: CHAT
│   │   │   ├── __init__.py
│   │   │   │
│   │   │   ├── domain/           # Dominio del módulo
│   │   │   │   ├── __init__.py
│   │   │   │   ├── entities/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── message.py
│   │   │   │   │   └── conversation.py
│   │   │   │   │
│   │   │   │   ├── services/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── chat_service.py
│   │   │   │   │
│   │   │   │   ├── ports/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── storage_port.py
│   │   │   │   │
│   │   │   │   └── exceptions/
│   │   │   │       ├── __init__.py
│   │   │   │       └── chat_exceptions.py
│   │   │   │
│   │   │   ├── application/      # Casos de uso
│   │   │   │   ├── __init__.py
│   │   │   │   ├── use_cases/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── send_message.py
│   │   │   │   │   ├── get_conversation.py
│   │   │   │   │   └── list_conversations.py
│   │   │   │   │
│   │   │   │   └── dto/
│   │   │   │       ├── __init__.py
│   │   │   │       └── chat_dto.py
│   │   │   │
│   │   │   ├── infrastructure/   # Implementaciones
│   │   │   │   ├── __init__.py
│   │   │   │   └── storage/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── memory_storage.py
│   │   │   │       └── postgres_storage.py
│   │   │   │
│   │   │   └── api/              # API PÚBLICA del módulo
│   │   │       └── __init__.py   # Exporta solo lo necesario
│   │   │
│   │   ├── rag/                   # MÓDULO: RAG
│   │   │   ├── __init__.py
│   │   │   │
│   │   │   ├── domain/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── entities/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── document.py
│   │   │   │   │   ├── chunk.py
│   │   │   │   │   └── source.py
│   │   │   │   │
│   │   │   │   ├── services/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── ingestion_service.py
│   │   │   │   │   ├── chunking_service.py
│   │   │   │   │   ├── embedding_service.py
│   │   │   │   │   └── retrieval_service.py
│   │   │   │   │
│   │   │   │   ├── ports/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── data_source_port.py
│   │   │   │   │   ├── vector_store_port.py
│   │   │   │   │   └── embedding_port.py
│   │   │   │   │
│   │   │   │   └── exceptions/
│   │   │   │       ├── __init__.py
│   │   │   │       └── rag_exceptions.py
│   │   │   │
│   │   │   ├── application/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── use_cases/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── ingest_documents.py
│   │   │   │   │   ├── search_documents.py
│   │   │   │   │   └── build_context.py
│   │   │   │   │
│   │   │   │   └── dto/
│   │   │   │       ├── __init__.py
│   │   │   │       └── rag_dto.py
│   │   │   │
│   │   │   ├── infrastructure/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── adapters/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── google_sheets_adapter.py
│   │   │   │   │   ├── azure_search_adapter.py
│   │   │   │   │   └── chromadb_adapter.py  # Alternativa gratuita
│   │   │   │   │
│   │   │   │   └── strategies/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── fixed_size_chunking.py
│   │   │   │       └── semantic_chunking.py
│   │   │   │
│   │   │   └── api/
│   │   │       └── __init__.py
│   │   │
│   │   ├── llm/                   # MÓDULO: LLM (Gemini)
│   │   │   ├── __init__.py
│   │   │   │
│   │   │   ├── domain/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── entities/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── llm_message.py
│   │   │   │   │
│   │   │   │   ├── services/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── chat_service.py
│   │   │   │   │   ├── embedding_service.py
│   │   │   │   │   └── rate_limiter.py
│   │   │   │   │
│   │   │   │   ├── ports/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── llm_provider_port.py
│   │   │   │   │
│   │   │   │   └── exceptions/
│   │   │   │       ├── __init__.py
│   │   │   │       └── llm_exceptions.py
│   │   │   │
│   │   │   ├── application/
│   │   │   │   ├── __init__.py
│   │   │   │   └── use_cases/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── generate_response.py
│   │   │   │       └── generate_embedding.py
│   │   │   │
│   │   │   ├── infrastructure/
│   │   │   │   ├── __init__.py
│   │   │   │   └── adapters/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── gemini_adapter.py
│   │   │   │       └── openai_adapter.py  # Por si migras
│   │   │   │
│   │   │   └── api/
│   │   │       └── __init__.py
│   │   │
│   │   └── storage/               # MÓDULO: STORAGE
│   │       ├── __init__.py
│   │       │
│   │       ├── domain/
│   │       │   ├── __init__.py
│   │       │   └── ports/
│   │       │       ├── __init__.py
│   │       │       ├── conversation_repository.py
│   │       │       ├── document_repository.py
│   │       │       └── cache_port.py
│   │       │
│   │       ├── infrastructure/
│   │       │   ├── __init__.py
│   │       │   ├── memory/
│   │       │   │   ├── __init__.py
│   │       │   │   └── in_memory_storage.py
│   │       │   │
│   │       │   ├── postgres/
│   │       │   │   ├── __init__.py
│   │       │   │   ├── models.py
│   │       │   │   └── repositories.py
│   │       │   │
│   │       │   └── redis/
│   │       │       ├── __init__.py
│   │       │       └── cache.py
│   │       │
│   │       └── api/
│   │           └── __init__.py
│   │
│   ├── api/                       # CAPA API (FastAPI)
│   │   ├── __init__.py
│   │   ├── main.py               # FastAPI app
│   │   │
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── chat.py           # /api/chat/*
│   │   │   ├── rag.py            # /api/rag/*
│   │   │   └── health.py         # /health
│   │   │
│   │   ├── websocket/
│   │   │   ├── __init__.py
│   │   │   └── chat_handler.py
│   │   │
│   │   ├── middleware/
│   │   │   ├── __init__.py
│   │   │   ├── cors.py
│   │   │   ├── error_handler.py
│   │   │   └── logging.py
│   │   │
│   │   └── dependencies.py       # Dependency injection
│   │
│   └── cli/                       # CLI Commands
│       ├── __init__.py
│       ├── main.py               # Click app
│       │
│       └── commands/
│           ├── __init__.py
│           ├── ingest.py         # Ingesta de docs
│           ├── rebuild.py        # Rebuild index
│           └── stats.py          # Estadísticas
│
├── tests/
│   ├── __init__.py
│   ├── unit/                     # Tests unitarios por módulo
│   │   ├── test_chat/
│   │   ├── test_rag/
│   │   ├── test_llm/
│   │   └── test_storage/
│   │
│   ├── integration/              # Tests entre módulos
│   │   ├── test_chat_with_rag.py
│   │   └── test_rag_with_llm.py
│   │
│   ├── e2e/                      # Tests end-to-end
│   │   └── test_complete_flow.py
│   │
│   ├── fixtures/
│   │   └── sample_data.py
│   │
│   └── conftest.py
│
├── docs/
│   ├── architecture/
│   │   ├── modules.md
│   │   └── diagrams/
│   │
│   └── api/
│       └── openapi.json
│
├── scripts/
│   ├── setup.sh
│   └── deploy.sh
│
├── .env.example
├── .gitignore
├── pyproject.toml
├── Dockerfile
├── docker-compose.yml
├── README.md
└── AGENTS.md                     # Este archivo
```

## 🛠️ Stack Tecnológico

### Core Framework
```yaml
framework:
  web: "FastAPI 0.104+"
  server: "Uvicorn 0.24+"
  websocket: "python-socketio 5.10+"
  cli: "Click 8.1+"
```

### LLM y Embeddings
```yaml
llm:
  provider: "Google Gemini"
  sdk: "google-generativeai 0.3+"
  
  modelos:
    chat: "gemini-1.5-flash"
    embeddings: "text-embedding-004"
  
  caracteristicas:
    - "GRATIS: 15 req/min, 1M tokens/mes"
    - "Embeddings: 768 dimensiones"
    - "Context: 32k tokens"
    - "Streaming nativo"
    - "API Key sin tarjeta"
```

### Vector Store
```yaml
vector_stores:
  opcion_1:
    nombre: "ChromaDB"
    tipo: "Open source, local"
    ventajas: ["Gratis", "Fácil setup", "Bueno para dev"]
    instalacion: "pip install chromadb"
  
  opcion_2:
    nombre: "Azure AI Search"
    tipo: "Cloud, managed"
    ventajas: ["Escalable", "Managed", "Features avanzadas"]
    nota: "Requiere cuenta Azure"
  
  recomendacion: "Empezar con ChromaDB, migrar a Azure si es necesario"
```

### Data Sources
```yaml
data:
  google_sheets:
    sdk: "gspread 5.12+"
    auth: "oauth2client 4.1+"
  
  postgres:
    orm: "SQLAlchemy 2.0+"
    driver: "asyncpg 0.29+"
    migrations: "Alembic 1.13+"
```

### Utilities
```yaml
utils:
  config: "pydantic-settings 2.1+"
  logging: "structlog 23.2+"
  validation: "pydantic 2.5+"
  env: "python-dotenv 1.0+"
  http_client: "httpx 0.25+"
```

### Testing
```yaml
testing:
  framework: "pytest 7.4+"
  async: "pytest-asyncio 0.21+"
  coverage: "pytest-cov 4.1+"
  mocks: "pytest-mock 3.12+"
```

### Quality
```yaml
quality:
  formatter: "black 23.12+"
  linter: "ruff 0.1+"
  type_checker: "mypy 1.7+"
```

## 🚀 Comandos de Setup Completo

### 1. Crear Proyecto

```bash
# Crear directorio principal
mkdir rag-system-backend
cd rag-system-backend

# Inicializar Poetry
poetry init \
  --name="rag-system-backend" \
  --description="Sistema RAG monolítico modular con Gemini" \
  --python="^3.11" \
  --no-interaction

# Agregar dependencias CORE
poetry add \
  fastapi \
  "uvicorn[standard]" \
  pydantic \
  pydantic-settings \
  python-socketio \
  click

# LLM y Embeddings (GEMINI)
poetry add google-generativeai

# Vector Store (ChromaDB - gratuito)
poetry add chromadb

# Data sources
poetry add gspread oauth2client

# Database (opcional para Fase 2)
poetry add sqlalchemy asyncpg alembic

# Utilities
poetry add \
  python-dotenv \
  structlog \
  httpx

# Dev dependencies
poetry add --group dev \
  pytest \
  pytest-asyncio \
  pytest-cov \
  pytest-mock \
  black \
  ruff \
  mypy \
  ipython

# Instalar todo
poetry install
```

### 2. Crear Estructura de Carpetas

```bash
# Shared
mkdir -p src/shared/{types,exceptions,utils,config}

# Módulos
mkdir -p src/modules/chat/{domain/{entities,services,ports,exceptions},application/{use_cases,dto},infrastructure/storage,api}
mkdir -p src/modules/rag/{domain/{entities,services,ports,exceptions},application/{use_cases,dto},infrastructure/{adapters,strategies},api}
mkdir -p src/modules/llm/{domain/{entities,services,ports,exceptions},application/use_cases,infrastructure/adapters,api}
mkdir -p src/modules/storage/{domain/ports,infrastructure/{memory,postgres,redis},api}

# API Layer
mkdir -p src/api/{routes,websocket,middleware}

# CLI
mkdir -p src/cli/commands

# Tests
mkdir -p tests/{unit/{test_chat,test_rag,test_llm,test_storage},integration,e2e,fixtures}

# Docs
mkdir -p docs/{architecture/diagrams,api}

# Scripts
mkdir scripts

# Crear todos los __init__.py
find src tests -type d -exec touch {}/__init__.py \;

# Archivos principales
touch src/api/main.py
touch src/cli/main.py
touch src/shared/config/settings.py
touch .env
touch .env.example
touch .gitignore
touch README.md
```

### 3. Configurar Git

```bash
# .gitignore
cat > .gitignore << 'EOF'
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
build/
dist/
*.egg-info/

# Poetry
poetry.lock

# Environment
.env
.env.local
.env.production

# IDEs
.vscode/
.idea/
*.swp
*.swo

# Testing
.pytest_cache/
.coverage
htmlcov/

# Logs
*.log
logs/

# Database
*.db
*.sqlite

# ChromaDB
chroma_data/

# OS
.DS_Store
Thumbs.db
EOF

git init
git add .
git commit -m "feat: initial monolithic modular structure"
```

### 4. Configurar Variables de Entorno

```bash
# .env.example
cat > .env.example << 'EOF'
# === APPLICATION ===
ENVIRONMENT=development
LOG_LEVEL=INFO
API_HOST=0.0.0.0
API_PORT=8000

# === CORS ===
CORS_ORIGINS=http://localhost:5173,http://localhost:3000

# === GOOGLE GEMINI (GRATIS) ===
GEMINI_API_KEY=your-gemini-api-key-here
GEMINI_CHAT_MODEL=gemini-1.5-flash
GEMINI_EMBEDDING_MODEL=text-embedding-004

# Obtener API Key GRATIS:
# 1. Ir a https://makersuite.google.com/app/apikey
# 2. Crear API Key (no requiere tarjeta de crédito)
# 3. Límites: 15 req/min, 1M tokens/mes

# === GOOGLE SHEETS ===
GOOGLE_SHEETS_CREDENTIALS_PATH=./credentials/google_service_account.json
GOOGLE_SHEETS_SPREADSHEET_ID=your-spreadsheet-id
GOOGLE_SHEETS_SHEET_NAME=Sheet1

# === VECTOR STORE ===
# Opción 1: ChromaDB (Gratis, Local)
VECTOR_STORE_TYPE=chromadb
CHROMADB_PATH=./chroma_data

# Opción 2: Azure AI Search (Requiere cuenta)
# VECTOR_STORE_TYPE=azure
# AZURE_SEARCH_ENDPOINT=https://xxx.search.windows.net
# AZURE_SEARCH_KEY=xxx
# AZURE_SEARCH_INDEX=rag-documents

# === CHUNKING ===
CHUNK_SIZE=500
CHUNK_OVERLAP=50
CHUNK_MIN_SIZE=50

# === DATABASE (Fase 2) ===
# DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/rag_db

# === REDIS (Fase 3) ===
# REDIS_URL=redis://localhost:6379/0
EOF

# Copiar a .env
cp .env.example .env
echo "⚠️  Edita .env y agrega tu GEMINI_API_KEY"
```

### 5. Configurar pyproject.toml

```bash
# Agregar al final de pyproject.toml
cat >> pyproject.toml << 'EOF'

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
python_files = "test_*.py"
python_classes = "Test*"
python_functions = "test_*"
addopts = """
    --cov=src
    --cov-report=html
    --cov-report=term-missing
    --cov-fail-under=80
    -v
"""

[tool.black]
line-length = 88
target-version = ['py311']
include = '\.pyi?$'
exclude = '''
/(
    \.git
  | \.venv
  | build
  | dist
)/
'''

[tool.ruff]
line-length = 88
target-version = "py311"
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort
    "N",   # pep8-naming
    "UP",  # pyupgrade
    "B",   # flake8-bugbear
    "SIM", # flake8-simplify
]
ignore = ["E501"]  # line-too-long (black se encarga)

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
ignore_missing_imports = true
EOF
```

## 📝 Implementación por Fases

### FASE 1: Módulo RAG + LLM (Semana 1-2)

#### Objetivos
- ✅ Ingesta desde Google Sheets
- ✅ Chunking con estrategias
- ✅ Embeddings con Gemini
- ✅ Vector store (ChromaDB)
- ✅ Búsqueda vectorial
- ✅ CLI funcional

#### Día 1-3: Módulo RAG - Domain

**Archivos a crear:**

```bash
# 1. Entidades
src/modules/rag/domain/entities/document.py
src/modules/rag/domain/entities/chunk.py
src/modules/rag/domain/entities/source.py

# 2. Services
src/modules/rag/domain/services/chunking_service.py
src/modules/rag/domain/services/retrieval_service.py

# 3. Ports
src/modules/rag/domain/ports/data_source_port.py
src/modules/rag/domain/ports/vector_store_port.py
src/modules/rag/domain/ports/embedding_port.py

# 4. Excepciones
src/modules/rag/domain/exceptions/rag_exceptions.py
```

**Criterios de Aceptación:**
- [ ] Entidades con dataclasses frozen
- [ ] Type hints completos
- [ ] Validaciones en __post_init__
- [ ] Ports con @abstractmethod
- [ ] Tests unitarios > 80%

#### Día 4-6: Módulo RAG - Infrastructure

**Archivos a crear:**

```bash
# 1. Google Sheets Adapter
src/modules/rag/infrastructure/adapters/google_sheets_adapter.py

# 2. ChromaDB Adapter
src/modules/rag/infrastructure/adapters/chromadb_adapter.py

# 3. Estrategias de Chunking
src/modules/rag/infrastructure/strategies/fixed_size_chunking.py
src/modules/rag/infrastructure/strategies/semantic_chunking.py
```

**Ejemplo - ChromaDB Adapter:**

```python
# src/modules/rag/infrastructure/adapters/chromadb_adapter.py

import chromadb
from chromadb.config import Settings
from typing import List
from src.modules.rag.domain.entities.chunk import Chunk
from src.modules.rag.domain.ports.vector_store_port import IVectorStore

class ChromaDBAdapter(IVectorStore):
    """
    Adapter para ChromaDB (Vector Store gratuito)
    
    Ventajas:
    - Gratis y open source
    - Fácil de usar
    - Bueno para desarrollo y producción pequeña
    - Persistente en disco
    """
    
    def __init__(self, persist_directory: str = "./chroma_data"):
        self._client = chromadb.Client(Settings(
            persist_directory=persist_directory,
            anonymized_telemetry=False
        ))
        self._collection = self._client.get_or_create_collection(
            name="rag_documents",
            metadata={"hnsw:space": "cosine"}  # Similitud coseno
        )
    
    async def store_chunks(self, chunks: List[Chunk]) -> bool:
        """Almacena chunks con embeddings"""
        try:
            self._collection.add(
                ids=[chunk.id for chunk in chunks],
                embeddings=[chunk.embedding for chunk in chunks],
                documents=[chunk.content for chunk in chunks],
                metadatas=[chunk.metadata for chunk in chunks]
            )
            return True
        except Exception as e:
            raise VectorStoreException(f"Error storing: {e}")
    
    async def search(
        self,
        query_embedding: List[float],
        top_k: int = 5
    ) -> List[Chunk]:
        """Busca chunks similares"""
        results = self._collection.query(
            query_embeddings=[query_embedding],
            n_results=top_k
        )
        
        # Transformar resultados a Chunks
        chunks = []
        for i in range(len(results['ids'][0])):
            chunk = Chunk(
                id=results['ids'][0][i],
                content=results['documents'][0][i],
                embedding=results['embeddings'][0][i],
                document_id=results['metadatas'][0][i]['document_id'],
                metadata=results['metadatas'][0][i]
            )
            chunks.append(chunk)
        
        return chunks
```

#### Día 7-9: Módulo LLM (Gemini)

**Archivos a crear:**

```bash
src/modules/llm/infrastructure/adapters/gemini_adapter.py
src/modules/llm/domain/services/chat_service.py
src/modules/llm/domain/services/rate_limiter.py
```

**Ejemplo - Gemini Adapter:**

```python
# src/modules/llm/infrastructure/adapters/gemini_adapter.py

import google.generativeai as genai
from typing import AsyncIterator
from src.modules.llm.domain.ports.llm_provider_port import ILLMProvider

class GeminiAdapter(ILLMProvider):
    """
    Adapter para Google Gemini (GRATIS)
    
    Modelos:
    - Chat: gemini-1.5-flash (rápido, gratuito)
    - Embeddings: text-embedding-004 (768 dims)
    
    Límites gratuitos:
    - 15 requests/minuto
    - 1 millón tokens/mes
    - 32k context window
    """
    
    def __init__(
        self,
        api_key: str,
        chat_model: str = "gemini-1.5-flash",
        embedding_model: str = "text-embedding-004"
    ):
        genai.configure(api_key=api_key)
        self._chat_model = genai.GenerativeModel(chat_model)
        self._embedding_model = embedding_model
    
    async def generate_chat(
        self,
        messages: List[dict],
        stream: bool = False
    ) -> str | AsyncIterator[str]:
        """Genera respuesta de chat"""
        
        # Convertir mensajes a formato Gemini
        prompt = self._build_prompt(messages)
        
        if stream:
            return self._stream_response(prompt)
        else:
            response = self._chat_model.generate_content(prompt)
            return response.text
    
    async def _stream_response(self, prompt: str) -> AsyncIterator[str]:
        """Stream de respuesta palabra por palabra"""
        response = self._chat_model.generate_content(
            prompt,
            stream=True
        )
        
        for chunk in response:
            if chunk.text:
                yield chunk.text
    
    async def generate_embedding(self, text: str) -> List[float]:
        """Genera embedding (768 dimensiones)"""
        result = genai.embed_content(
            model=self._embedding_model,
            content=text,
            task_type="retrieval_document"
        )
        return result['embedding']
    
    async def generate_embeddings_batch(
        self,
        texts: List[str]
    ) -> List[List[float]]:
        """Genera embeddings en batch"""
        # Gemini no tiene batch nativo, procesar uno por uno
        embeddings = []
        for text in texts:
            emb = await self.generate_embedding(text)
            embeddings.append(emb)
        return embeddings
    
    def _build_prompt(self, messages: List[dict]) -> str:
        """Construye prompt desde mensajes"""
        prompt_parts = []
        for msg in messages:
            role = msg["role"]
            content = msg["content"]
            if role == "system":
                prompt_parts.append(f"Instrucciones: {content}\n")
            elif role == "user":
                prompt_parts.append(f"Usuario: {content}\n")
            elif role == "assistant":
                prompt_parts.append(f"Asistente: {content}\n")
        
        return "\n".join(prompt_parts)
```

#### Día 10-12: Use Cases + CLI

**Archivos a crear:**

```bash
src/modules/rag/application/use_cases/ingest_documents.py
src/modules/rag/application/use_cases/search_documents.py
src/cli/commands/ingest.py
```

**Ejemplo - CLI Ingest:**

```python
# src/cli/commands/ingest.py

import click
from src.modules.rag.application.use_cases.ingest_documents import (
    IngestDocumentsUseCase
)
from src.shared.config.settings import get_settings

@click.command()
@click.option('--source', default='google_sheets', help='Data source')
@click.option('--verbose', is_flag=True, help='Verbose output')
def ingest(source: str, verbose: bool):
    """
    Ingesta de documentos al sistema RAG
    
    Ejemplo:
        poetry run python -m src.cli.main ingest --verbose
    """
    settings = get_settings()
    
    # TODO: Factory para crear use case con todas las deps
    use_case = create_ingest_use_case(settings)
    
    click.echo(f"🚀 Iniciando ingesta desde {source}...")
    
    result = use_case.execute()
    
    if result.success:
        click.echo(f"✅ Ingesta exitosa!")
        click.echo(f"   📄 Documentos: {result.documents_processed}")
        click.echo(f"   📦 Chunks: {result.chunks_created}")
        click.echo(f"   🔢 Vectores: {result.vectors_indexed}")
    else:
        click.echo(f"❌ Error: {result.error_message}", err=True)
```

**Criterios de Aceptación Fase 1:**
- [ ] Ingesta completa funcionando
- [ ] ChromaDB guardando vectores
- [ ] Búsqueda vectorial operativa
- [ ] CLI funcional con comandos
- [ ] Tests E2E de ingesta
- [ ] Documentación de uso

---

### FASE 2: Módulo Chat + API (Semana 3-4)

#### Objetivos
- ✅ Gestión de conversaciones
- ✅ API REST con FastAPI
- ✅ WebSocket para streaming
- ✅ Integración Chat + RAG + LLM
- ✅ Frontend conectado

#### Día 1-4: Módulo Chat

**Archivos a crear:**

```bash
src/modules/chat/domain/entities/message.py
src/modules/chat/domain/entities/conversation.py
src/modules/chat/domain/services/chat_service.py
src/modules/chat/application/use_cases/send_message.py
src/modules/chat/infrastructure/storage/memory_storage.py
```

#### Día 5-8: API Layer

**Archivos a crear:**

```bash
src/api/main.py                    # FastAPI app
src/api/routes/chat.py             # Endpoints de chat
src/api/routes/rag.py              # Endpoints de RAG
src/api/websocket/chat_handler.py  # WebSocket handler
src/api/dependencies.py            # DI container
```

**Ejemplo - FastAPI Main:**

```python
# src/api/main.py

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
import socketio

from src.api.routes import chat, rag, health
from src.api.websocket.chat_handler import ChatWebSocketHandler
from src.shared.config.settings import get_settings

# Settings
settings = get_settings()

# FastAPI app
app = FastAPI(
    title="RAG System API",
    description="Sistema RAG monolítico modular con Gemini",
    version="1.0.0"
)

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Socket.IO
sio = socketio.AsyncServer(
    async_mode='asgi',
    cors_allowed_origins=settings.cors_origins
)
socket_app = socketio.ASGIApp(sio)

# Montar Socket.IO
app.mount("/socket.io", socket_app)

# Routes
app.include_router(health.router, tags=["Health"])
app.include_router(chat.router, prefix="/api/chat", tags=["Chat"])
app.include_router(rag.router, prefix="/api/rag", tags=["RAG"])

# WebSocket handler
chat_ws_handler = ChatWebSocketHandler(sio)

@app.on_event("startup")
async def startup():
    print("🚀 RAG System Backend iniciado")
    print(f"📍 Docs: http://{settings.api_host}:{settings.api_port}/docs")

@app.on_event("shutdown")
async def shutdown():
    print("👋 Cerrando RAG System Backend")
```

**Ejemplo - Chat Routes:**

```python
# src/api/routes/chat.py

from fastapi import APIRouter, Depends, HTTPException
from pydantic import BaseModel
from typing import List

from src.modules.chat.application.use_cases.send_message import (
    SendMessageUseCase
)
from src.api.dependencies import get_send_message_use_case

router = APIRouter()

class ChatRequest(BaseModel):
    message: str
    conversation_id: str | None = None

class ChatResponse(BaseModel):
    message_id: str
    content: str
    sources: List[dict] | None = None
    conversation_id: str

@router.post("/message", response_model=ChatResponse)
async def send_message(
    request: ChatRequest,
    use_case: SendMessageUseCase = Depends(get_send_message_use_case)
):
    """
    Envía un mensaje y obtiene respuesta del RAG
    
    Flow:
    1. Usuario envía mensaje
    2. RAG busca contexto relevante
    3. Gemini genera respuesta
    4. Retorna respuesta + sources
    """
    try:
        result = await use_case.execute(
            message=request.message,
            conversation_id=request.conversation_id
        )
        
        return ChatResponse(
            message_id=result.message_id,
            content=result.content,
            sources=result.sources,
            conversation_id=result.conversation_id
        )
        
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@router.get("/conversations")
async def list_conversations():
    """Lista todas las conversaciones"""
    # TODO: Implementar
    return {"conversations": []}

@router.get("/conversations/{conversation_id}")
async def get_conversation(conversation_id: str):
    """Obtiene una conversación específica"""
    # TODO: Implementar
    return {"conversation_id": conversation_id, "messages": []}
```

**Ejemplo - WebSocket Handler:**

```python
# src/api/websocket/chat_handler.py

import socketio
from src.modules.chat.application.use_cases.send_message import (
    SendMessageUseCase
)

class ChatWebSocketHandler:
    """
    Handler de WebSocket para chat con streaming
    
    Eventos:
    - chat_message: Cliente envía mensaje
    - chat_chunk: Servidor envía chunks de respuesta
    - chat_complete: Servidor indica respuesta completa
    - chat_error: Error en el proceso
    """
    
    def __init__(self, sio: socketio.AsyncServer):
        self._sio = sio
        self._register_handlers()
    
    def _register_handlers(self):
        @self._sio.on('chat_message')
        async def handle_message(sid, data):
            """Maneja mensaje del cliente"""
            try:
                message = data['message']
                conversation_id = data.get('conversation_id')
                
                # TODO: Crear use case con streaming
                # use_case = create_send_message_use_case()
                
                # Simular streaming
                async for chunk in self._generate_response_stream(message):
                    await self._sio.emit(
                        'chat_chunk',
                        {'chunk': chunk},
                        room=sid
                    )
                
                # Respuesta completa
                await self._sio.emit(
                    'chat_complete',
                    {
                        'message_id': 'msg_123',
                        'content': 'Respuesta completa',
                        'sources': [],
                        'conversation_id': conversation_id
                    },
                    room=sid
                )
                
            except Exception as e:
                await self._sio.emit(
                    'chat_error',
                    {'error': str(e)},
                    room=sid
                )
    
    async def _generate_response_stream(self, message: str):
        """Genera respuesta palabra por palabra"""
        # TODO: Integrar con Gemini streaming
        words = f"Respuesta a: {message}".split()
        for word in words:
            yield word + " "
```

#### Día 9-12: Integración completa

- Conectar todos los módulos
- Tests E2E completos
- Optimizaciones de performance
- Documentación de API

**Criterios de Aceptación Fase 2:**
- [ ] API REST funcionando
- [ ] WebSocket con streaming
- [ ] Chat + RAG + LLM integrados
- [ ] Tests E2E > 80%
- [ ] Documentación OpenAPI
- [ ] Frontend conectado y funcional

---

### FASE 3: Persistencia + Optimización (Semana 5-6)

#### Objetivos
- ✅ PostgreSQL para datos persistentes
- ✅ Redis para caché
- ✅ Optimizaciones de performance
- ✅ Monitoring y logging

#### Tecnologías
```yaml
database:
  postgres:
    orm: "SQLAlchemy 2.0+ (async)"
    driver: "asyncpg"
    migrations: "Alembic"

cache:
  redis:
    client: "redis-py (async)"
    uso: "Caché de embeddings, sesiones"

monitoring:
  logging: "structlog (JSON logs)"
  tracing: "OpenTelemetry (opcional)"
```

---

## 🧪 Testing Guidelines

### Estructura de Tests por Módulo

```python
# tests/unit/test_rag/test_chunking_service.py

import pytest
from src.modules.rag.domain.services.chunking_service import ChunkingService
from src.modules.rag.domain.entities.document import Document

class TestChunkingService:
    """Tests del servicio de chunking"""
    
    @pytest.fixture
    def chunking_service(self):
        """Fixture: instancia del servicio"""
        from src.modules.rag.infrastructure.strategies import (
            FixedSizeChunkingStrategy
        )
        strategy = FixedSizeChunkingStrategy(
            chunk_size=500,
            overlap=50
        )
        return ChunkingService(strategy=strategy)
    
    @pytest.fixture
    def sample_document(self):
        """Fixture: documento de prueba"""
        return Document.create_new(
            content="Este es un texto de prueba. " * 50,
            metadata={"source": "test"},
            source="test"
        )
    
    def test_should_create_chunks_from_document(
        self,
        chunking_service,
        sample_document
    ):
        """
        GIVEN un documento con contenido largo
        WHEN se aplica chunking
        THEN debe crear múltiples chunks
        """
        # Act
        chunks = chunking_service.create_chunks([sample_document])
        
        # Assert
        assert len(chunks) > 1
        assert all(chunk.document_id == sample_document.id for chunk in chunks)
        assert all(len(chunk.content) > 0 for chunk in chunks)
```

### Tests de Integración Entre Módulos

```python
# tests/integration/test_rag_with_llm.py

import pytest
from src.modules.rag.api import search_documents
from src.modules.llm.api import generate_embedding

@pytest.mark.asyncio
async def test_rag_search_with_llm_embeddings():
    """
    GIVEN un query del usuario
    WHEN se genera embedding con LLM y se busca en RAG
    THEN debe retornar documentos relevantes
    """
    # Arrange
    query = "¿Cuál es el precio del producto X?"
    
    # Act - Generar embedding con módulo LLM
    query_embedding = await generate_embedding(query)
    
    # Act - Buscar con módulo RAG
    results = await search_documents(
        query_embedding=query_embedding,
        top_k=5
    )
    
    # Assert
    assert len(results) > 0
    assert all(r.similarity_score > 0.5 for r in results)
```

### Comandos de Testing

```bash
# Todos los tests
poetry run pytest

# Solo unitarios
poetry run pytest tests/unit/

# Solo un módulo
poetry run pytest tests/unit/test_rag/

# Con coverage
poetry run pytest --cov=src --cov-report=html

# Ver coverage
open htmlcov/index.html

# Tests en watch mode (desarrollo)
poetry run pytest-watch

# Tests con output verbose
poetry run pytest -vv

# Tests que fallan primero
poetry run pytest --failed-first
```

---

## 🎨 Principios de Modularidad

### Reglas de Comunicación Entre Módulos

```python
# ✅ CORRECTO: Usar API pública del módulo
from src.modules.rag.api import search_documents, ingest_documents
from src.modules.llm.api import generate_chat, generate_embedding

result = await search_documents(query_embedding, top_k=5)

# ❌ INCORRECTO: Acceder a internals
from src.modules.rag.domain.services.retrieval_service import RetrievalService

# ❌ INCORRECTO: Importar desde infrastructure
from src.modules.rag.infrastructure.adapters.chromadb_adapter import ChromaDBAdapter
```

### Estructura de API Pública de Módulo

```python
# src/modules/rag/api/__init__.py
"""
API Pública del Módulo RAG

Solo expone funciones y tipos necesarios para otros módulos.
Los detalles de implementación quedan encapsulados.
"""

from src.modules.rag.application.use_cases.ingest_documents import (
    IngestDocumentsUseCase
)
from src.modules.rag.application.use_cases.search_documents import (
    SearchDocumentsUseCase
)
from src.modules.rag.domain.entities.source import Source

# Factory functions (ocultan complejidad de construcción)
def create_ingest_use_case() -> IngestDocumentsUseCase:
    """Crea instancia configurada del use case de ingesta"""
    # TODO: Implementar factory con todas las dependencias
    pass

def create_search_use_case() -> SearchDocumentsUseCase:
    """Crea instancia configurada del use case de búsqueda"""
    pass

# Funciones de conveniencia
async def ingest_documents(source: str = "google_sheets") -> dict:
    """Ingesta documentos desde una fuente"""
    use_case = create_ingest_use_case()
    return await use_case.execute(source=source)

async def search_documents(
    query_embedding: list[float],
    top_k: int = 5
) -> list[Source]:
    """Busca documentos por similitud"""
    use_case = create_search_use_case()
    return await use_case.execute(
        query_embedding=query_embedding,
        top_k=top_k
    )

# Exponer solo lo público
__all__ = [
    "Source",
    "ingest_documents",
    "search_documents",
    "create_ingest_use_case",
    "create_search_use_case",
]
```

---

## 🐳 Docker y Deployment

### Dockerfile Optimizado

```dockerfile
# Multi-stage build para imagen pequeña
FROM python:3.11-slim as builder

WORKDIR /app

# Instalar Poetry
RUN pip install poetry==1.7.0

# Copiar dependencias
COPY pyproject.toml poetry.lock ./

# Instalar dependencias (sin dev)
RUN poetry config virtualenvs.create false \
    && poetry install --no-dev --no-interaction --no-ansi

# Stage final
FROM python:3.11-slim

WORKDIR /app

# Copiar dependencias instaladas
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=builder /usr/local/bin /usr/local/bin

# Copiar código
COPY src/ ./src/
COPY credentials/ ./credentials/

# Usuario no-root
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8000/health')"

EXPOSE 8000

CMD ["uvicorn", "src.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  backend:
    build: .
    container_name: rag-backend
    ports:
      - "8000:8000"
    environment:
      - ENVIRONMENT=production
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - DATABASE_URL=postgresql+asyncpg://rag:rag@postgres:5432/rag_db
      - REDIS_URL=redis://redis:6379/0
    env_file:
      - .env
    depends_on:
      - postgres
      - redis
    volumes:
      - ./chroma_data:/app/chroma_data
      - ./credentials:/app/credentials:ro
    networks:
      - rag-network
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    container_name: rag-postgres
    environment:
      - POSTGRES_USER=rag
      - POSTGRES_PASSWORD=rag
      - POSTGRES_DB=rag_db
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - rag-network
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    container_name: rag-redis
    volumes:
      - redis_data:/data
    networks:
      - rag-network
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:

networks:
  rag-network:
    driver: bridge
```

---

## 📊 Métricas de Calidad

### Objetivos del Proyecto

| Métrica | Objetivo | Comando de Verificación |
|---------|----------|------------------------|
| **Test Coverage** | ≥ 80% | `pytest --cov` |
| **Type Coverage** | 100% funciones públicas | `mypy src/` |
| **Complejidad** | ≤ 10 por función | `ruff check` |
| **Modularidad** | Alta cohesión, bajo acoplamiento | Code review |
| **Documentación** | 100% módulos públicos | Manual |

### Comandos de Calidad

```bash
# Formatear código
poetry run black src/ tests/

# Linting
poetry run ruff check src/

# Fix automático
poetry run ruff check --fix src/

# Type checking
poetry run mypy src/

# Todo junto
poetry run black src/ tests/ && \
poetry run ruff check --fix src/ && \
poetry run mypy src/ && \
poetry run pytest --cov

# Pre-commit (instalar primero)
poetry run pre-commit install
poetry run pre-commit run --all-files
```

---

## 🚀 Comandos Rápidos de Desarrollo

```bash
# Activar entorno
poetry shell

# Desarrollo API
uvicorn src.api.main:app --reload --port 8000

# Desarrollo con logs detallados
LOG_LEVEL=DEBUG uvicorn src.api.main:app --reload

# CLI - Ingesta
poetry run python -m src.cli.main ingest --verbose

# CLI - Stats
poetry run python -m src.cli.main stats

# Tests en watch
poetry run ptw

# Tests específicos
poetry run pytest tests/unit/test_rag/test_chunking_service.py -v

# Docs interactivas
# Abrir http://localhost:8000/docs
```

---

## 🎯 Definición de "Done"

Una feature de un módulo está completa cuando:

- [ ] **Código implementado** siguiendo Clean Architecture
- [ ] **Type hints** en todas las funciones públicas
- [ ] **Tests escritos** (cobertura ≥ 80%)
- [ ] **Tests pasan** en local y CI
- [ ] **Black + Ruff + MyPy** sin errores
- [ ] **Docstrings** en clases y funciones públicas
- [ ] **API pública del módulo** exporta solo lo necesario
- [ ] **Sin importaciones cruzadas** entre módulos (usar API)
- [ ] **Documentación** actualizada si es necesario
- [ ] **Code review** aprobado

---

## 🚨 Errores Comunes a Evitar

### ❌ Violaciones de Modularidad

```python
# ❌ MAL: Importar desde otro módulo directamente
from src.modules.rag.domain.services.chunking_service import ChunkingService
from src.modules.llm.infrastructure.adapters.gemini_adapter import GeminiAdapter

# ✅ BIEN: Usar API pública
from src.modules.rag.api import search_documents
from src.modules.llm.api import generate_embedding
```

### ❌ Acoplamiento entre Módulos

```python
# ❌ MAL: Chat depende de detalles de implementación de RAG
class ChatService:
    def __init__(self):
        self.chroma_client = chromadb.Client()  # Detalle de RAG
        
# ✅ BIEN: Chat depende de abstracción
class ChatService:
    def __init__(self, rag_search_function: Callable):
        self._search = rag_search_function  # Abstracción
```

### ❌ Shared Kernel Hinchado

```python
# ❌ MAL: Poner lógica de negocio en shared
# src/shared/utils/business_logic.py
def calculate_relevance_score(chunk, query):
    # ❌ Esto es lógica de RAG, no va en shared
    
# ✅ BIEN: Solo utilidades generales en shared
# src/shared/utils/dates.py
def format_iso_date(date: datetime) -> str:
    return date.isoformat()
```

---

## 📚 Recursos y Referencias

- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [Google Gemini API](https://ai.google.dev/)
- [ChromaDB Docs](https://docs.trychroma.com/)
- [Clean Architecture - Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Modular Monolith](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer)

---

## 💡 Tips Finales

1. **Empieza simple**: Fase 1 con ChromaDB local es suficiente
2. **Tests desde el inicio**: TDD ayuda a diseñar mejor
3. **Módulos pequeños**: Si un módulo crece mucho, divídelo
4. **API pública clara**: El `api/__init__.py` de cada módulo es clave
5. **Gemini es gratis**: Aprovecha los límites generosos para desarrollo
6. **Documenta decisiones**: Por qué elegiste X sobre Y
7. **Git commits semánticos**: `feat:`, `fix:`, `docs:`, `test:`

---

**¡Éxito con tu monolito modular! 🎉**

**Próximo paso**: Leer QUICK_START.md y ejecutar comandos de setup