# Agente IA — Actas Terpel
**Arquitectura de Soluciones · Tecnología**

Agente de Inteligencia Artificial que analiza transcripciones de Microsoft Teams y genera automáticamente actas de reunión estructuradas en formato corporativo Terpel, exportables a Word (.docx).

---

## 🏗️ Arquitectura del Sistema

```
terpel-agent/
├── backend/
│   ├── main.py              ← FastAPI: endpoints REST
│   ├── acta_generator.py    ← Núcleo del agente (Claude + Word)
│   ├── models.py            ← Esquemas de datos (Pydantic)
│   ├── requirements.txt     ← Dependencias Python
│   └── Dockerfile
├── frontend/
│   └── index.html           ← Interfaz web completa (vanilla)
├── docker/
│   └── nginx.conf
├── docker-compose.yml       ← Despliegue completo
├── .env.example
└── README.md
```

### Stack Tecnológico
| Capa | Tecnología |
|---|---|
| IA | Anthropic Claude Sonnet (claude-sonnet-4-20250514) |
| Backend | Python 3.11 + FastAPI + Uvicorn |
| Generación Word | python-docx |
| Frontend | HTML5 + CSS3 + Vanilla JS |
| Servidor Web | Nginx (Alpine) |
| Contenedores | Docker + Docker Compose |

---

## ⚡ Despliegue Rápido (Docker)

### Prerrequisitos
- Docker Desktop instalado
- API Key de Anthropic: https://console.anthropic.com

### Pasos

```bash
# 1. Clonar / descomprimir el proyecto
cd terpel-agent

# 2. Configurar variables de entorno
cp .env.example .env
# Editar .env y agregar tu ANTHROPIC_API_KEY

# 3. Levantar el sistema completo
docker-compose up --build

# ✅ Backend disponible en: http://localhost:8000
# ✅ Frontend disponible en: http://localhost:3000
# ✅ Documentación API en: http://localhost:8000/docs
```

---

## 💻 Despliegue Local (sin Docker)

```bash
# ── BACKEND ──
cd backend

# Crear entorno virtual
python -m venv .venv
source .venv/bin/activate        # Mac/Linux
# .venv\Scripts\activate         # Windows

# Instalar dependencias
pip install -r requirements.txt

# Configurar API Key
export ANTHROPIC_API_KEY="sk-ant-api03-..."

# Iniciar servidor
uvicorn main:app --reload --port 8000

# ── FRONTEND ──
# Abre frontend/index.html en tu navegador
# (doble clic o arrastra a Chrome/Edge)
```

---

## 🔌 Endpoints de la API

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/` | Health check del servicio |
| `POST` | `/api/generar-acta` | Genera acta desde texto JSON |
| `POST` | `/api/subir-transcripcion` | Sube archivo .txt/.vtt |
| `POST` | `/api/exportar-word` | Descarga acta en .docx |
| `POST` | `/api/editar-acta` | Edita acta con lenguaje natural |

### Documentación interactiva (Swagger)
```
http://localhost:8000/docs
```

---

## 📋 Uso del Agente

### Opción 1: Interfaz Web
1. Abre `http://localhost:3000`
2. Pega la transcripción de Teams o sube el archivo `.txt`/`.vtt`
3. Completa metadata opcional (fecha, líder, área)
4. Click **"Generar Acta con IA"**
5. Revisa el resultado y edita si es necesario
6. Exporta a Word con el botón **"Descargar .docx"**

### Opción 2: API REST (cURL)
```bash
# Generar acta
curl -X POST http://localhost:8000/api/generar-acta \
  -H "Content-Type: application/json" \
  -d '{
    "transcript": "10:00 - Santiago: Buenos días...",
    "metadata": {"fecha_reunion": "15/07/2025"}
  }'

# Subir archivo
curl -X POST http://localhost:8000/api/subir-transcripcion \
  -F "file=@mi_transcripcion.txt"
```

---

## 🔒 Seguridad

- La API Key de Anthropic NUNCA se expone al cliente — solo existe en el backend
- Las transcripciones no se almacenan en disco (procesamiento en memoria)
- Para producción, agregar autenticación JWT al backend
- Configurar CORS para limitar dominios permitidos en `main.py`

---

## 🚀 Roadmap

- [ ] Integración directa con Microsoft Teams Graph API
- [ ] Autenticación con Azure AD (SSO Terpel)
- [ ] Historial de actas en base de datos PostgreSQL
- [ ] Notificaciones automáticas de compromisos por email
- [ ] Dashboard de seguimiento de compromisos pendientes
- [ ] Soporte multilingüe (inglés/español)

---

**Desarrollado por:** Santiago Olarte Castro — Practicante Ingeniería / Arquitectura  
**Área:** Arquitectura de Soluciones · Tecnología · Terpel
