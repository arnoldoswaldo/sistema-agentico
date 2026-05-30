# 🗺️ Itinerary Agent

> Planificador conversacional de itinerarios de viaje impulsado por IA — chatea, planifica y modifica tu viaje en tiempo real.

Construido con **LangGraph**, **CopilotKit** y **Next.js**, este proyecto demuestra cómo construir un sistema agéntico completo con estado compartido entre el backend de Python y el frontend de React, usando el protocolo **AG-UI** como puente de comunicación.

---

## ✨ Funcionalidades

- 💬 **Chat conversacional** con memoria por sesión
- 🧠 **Clasificación de intención** automática (nuevo plan / modificar / pedir info / conversación)
- 🗓️ **Generación de itinerarios** con actividades reales y horarios
- ✏️ **Modificación por chat** — "quita los museos del día 2"
- ✕ **Eliminación de actividades** con un solo clic
- ✈️ **Generative UI** — tarjeta resumen renderizada automáticamente por el agente

---

## 🏗️ Arquitectura

```
agente/
├── itinerary-agent/     → Backend: FastAPI + LangGraph
│   ├── agent.py         → Grafo de intención y nodos
│   ├── server.py        → Servidor FastAPI con endpoint AG-UI
│   └── .env             → Variables de entorno (no se sube a Git)
└── frontend/            → Frontend: Next.js + CopilotKit
    ├── app/
    │   ├── page.tsx             → Panel de itinerario + chat
    │   ├── layout.tsx           → Provider de CopilotKit
    │   ├── api/copilotkit/      → Runtime proxy hacia LangGraph
    │   └── components/
    │       └── TripSummaryCard.tsx  → Tarjeta Generative UI
    └── package.json
```

### Flujo del grafo

```
START → classify → ┬→ plan     → respond → END
                   ├→ modify   → respond → END
                   ├→ ask               → END
                   └→ respond           → END
```

| Intención | Descripción |
|-----------|-------------|
| `new_plan` | Ciudad y días claros → genera itinerario |
| `modify` | Hay itinerario existente → aplica cambios |
| `missing_info` | Faltan datos → pregunta al usuario |
| `chat` | Pregunta general → responde sin itinerario |

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Backend | Python 3.11+, FastAPI, LangGraph, LangChain |
| LLM | Google Gemini (reemplazable — ver sección de LLMs) |
| Protocolo agente | AG-UI (`ag-ui-langgraph`) |
| Frontend | Next.js 14, TypeScript, CopilotKit |
| Validación UI | Zod |
| Gestión dependencias Python | uv |

---

## 📋 Requisitos previos

### Python — uv

Este proyecto usa [uv](https://docs.astral.sh/uv/) como gestor de paquetes de Python (más rápido que pip).

**macOS / Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verifica la instalación:
```bash
uv --version
```

> Si no quieres usar `uv`, puedes usar `pip` con un entorno virtual clásico, pero tendrás que adaptar los comandos de instalación.

---

### Node.js

Descarga la versión **LTS** desde [nodejs.org](https://nodejs.org/en).

Verifica:
```bash
node --version   # debe ser 18 o superior
npm --version
```

---

### API Key del LLM

El proyecto usa Google Gemini por defecto. Obtén una clave gratuita en [Google AI Studio](https://aistudio.google.com/apikey).

> **¿Prefieres otro proveedor?** Consulta la sección [Cambiar de LLM](#-cambiar-de-llm).

---

## 🚀 Instalación y uso

### 1. Clona el repositorio

```bash
git clone https://github.com/tu-usuario/itinerary-agent.git
cd itinerary-agent
```

### 2. Backend

```bash
cd itinerary-agent

# Copia el archivo de variables de entorno
cp .env.example .env
```

Edita `.env` y añade tu API key:
```
GOOGLE_API_KEY=tu-clave-aqui
```

Instala dependencias e inicia el servidor:
```bash
uv sync
uv run uvicorn server:app --reload --port 8000
```

El backend queda disponible en `http://localhost:8000`.
Puedes explorar la API en `http://localhost:8000/docs`.

### 3. Frontend

En una nueva terminal:
```bash
cd frontend
npm install
npm run dev
```

Abre **http://localhost:3000** en tu navegador.

### 4. ¡Pruébalo!

Escribe en el chat:
```
Planea un viaje de 3 días a Cartagena
```

---

## 💻 Instrucciones por sistema operativo

<details>
<summary><strong>Windows</strong></summary>

- Usa **PowerShell** (no CMD) para todos los comandos.
- Si `npx` no se reconoce después de instalar Node.js, cierra y vuelve a abrir PowerShell.
- Si `uv` no se reconoce tras instalarlo, reinicia la terminal o ejecuta:
  ```powershell
  $env:PATH += ";$env:USERPROFILE\.local\bin"
  ```
- Las rutas usan `\` pero los comandos de este README funcionan igual con `/`.

</details>

<details>
<summary><strong>macOS</strong></summary>

- Necesitas Xcode Command Line Tools para instalar uv:
  ```bash
  xcode-select --install
  ```
- Si usas `zsh` (macOS Catalina+), añade uv al PATH en `~/.zshrc`:
  ```bash
  echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
  source ~/.zshrc
  ```

</details>

<details>
<summary><strong>Linux</strong></summary>

- En distribuciones basadas en Debian/Ubuntu puede que necesites `python3-venv`:
  ```bash
  sudo apt install python3-venv
  ```
- Si encuentras problemas de permisos con npm, usa nvm en lugar de la instalación global de Node.

</details>

---

## 🔄 Cambiar de LLM

El backend está desacoplado del proveedor de LLM. Solo necesitas cambiar dos líneas en `agent.py`:

### OpenAI (GPT-4o)
```python
# Instala: uv add langchain-openai
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(model="gpt-4o-mini")
```
Y en `.env`:
```
OPENAI_API_KEY=tu-clave
```

### Anthropic (Claude)
```python
# Instala: uv add langchain-anthropic
from langchain_anthropic import ChatAnthropic
llm = ChatAnthropic(model="claude-3-5-haiku-20241022")
```
Y en `.env`:
```
ANTHROPIC_API_KEY=tu-clave
```

### Ollama (local, sin API key)
```python
# Instala: uv add langchain-ollama
from langchain_ollama import ChatOllama
llm = ChatOllama(model="llama3.2")
```

> **Nota:** `classifier` y `planner` usan `.with_structured_output()`, que requiere que el modelo soporte llamadas a herramientas (tool calling). Verifica que el modelo elegido tenga esta capacidad.

---

## 🐛 Solución de problemas comunes

| Error | Causa probable | Solución |
|-------|---------------|----------|
| `429 RESOURCE_EXHAUSTED` | Cuota del modelo agotada | Espera unos minutos o cambia de modelo en `agent.py` |
| `503 UNAVAILABLE` | Alta demanda temporal en la API | Reintenta en 1-2 minutos |
| `npx no se reconoce` | Node.js no instalado o PATH no actualizado | Reinstala Node.js y reinicia la terminal |
| `uv no se reconoce` | uv no en el PATH | Reinicia la terminal o añade uv al PATH manualmente |
| `CORS error` en consola | Backend no está corriendo | Asegúrate de tener `uvicorn` corriendo en el puerto 8000 |
| `404` en `/api/copilotkit` | Ruta del runtime no creada | Verifica que existe `app/api/copilotkit/route.ts` |
| `agent.state` siempre vacío | `agent` del `useAgent` no coincide con `name=` del backend | Verifica que `agentId` en el frontend coincida exactamente con `name=` en `server.py` |
| `IndentationError` en Python | Mezcla de tabs y espacios | Usa solo espacios (4 por nivel) en todo el archivo |
| Modelo no reconocido (`404 model`) | Nombre del modelo incorrecto para tu API key | Revisa los modelos disponibles en [Google AI Studio](https://aistudio.google.com/apikey) |

---

## 📦 Dependencias clave

### Backend (`itinerary-agent/`)
| Paquete | Propósito |
|---------|-----------|
| `langgraph` | Motor del grafo agéntico |
| `langchain-google-genai` | Integración con Gemini |
| `ag-ui-langgraph` | Protocolo AG-UI para streaming de estado |
| `copilotkit` | Estado compartido con el frontend |
| `fastapi` + `uvicorn` | Servidor HTTP |
| `pydantic` | Validación de esquemas y salida estructurada |

### Frontend (`frontend/`)
| Paquete | Propósito |
|---------|-----------|
| `@copilotkit/react-core` | Chat, hooks `useAgent`, `useComponent` |
| `@copilotkit/runtime` | Proxy runtime hacia LangGraph |
| `zod` | Schema de validación para Generative UI |

> **Sobre Zod:** Se instala con `npm install zod` en la carpeta `frontend/`. Define el contrato entre el agente y el componente `TripSummaryCard` — lo que escribas en `.describe()` se convierte en instrucciones para el LLM.

---

## 🗺️ Posibles extensiones

- [ ] Persistencia con PostgreSQL o Redis (reemplazar `InMemorySaver`)
- [ ] Exportar itinerario a PDF
- [ ] Integración con Google Maps para mostrar las ubicaciones
- [ ] Soporte multi-idioma
- [ ] Autenticación de usuarios
- [ ] Búsqueda de vuelos y hoteles con herramientas externas

---

## 📄 Licencia

MIT — úsalo, modifícalo y compártelo libremente.
