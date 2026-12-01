# ITESCO AI — Proyecto inicial

Base inicial multiplataforma para desarrollar ITESCO AI.

## Requisitos
- Windows 11, Linux o macOS
- Python 3.11+
- Node.js LTS y npm
- Una clave de API de OpenAI (opcional para activar respuestas con IA)

## Estructura
- `backend/`: API con FastAPI
- `frontend/`: interfaz React + Vite + TypeScript
- `.env.example`: variables de entorno de ejemplo

## 1. Preparar el backend

En PowerShell, Terminal o Bash:

```bash
cd backend
python -m venv .venv
```

Activar entorno:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux/macOS**
```bash
source .venv/bin/activate
```

Instalar y ejecutar:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

API: http://127.0.0.1:8000  
Documentación: http://127.0.0.1:8000/docs

## 2. Preparar el frontend

Abre otra terminal:

```bash
cd frontend
npm install
npm run dev
```

Abre la dirección que Vite muestre (normalmente http://localhost:5173).

## 3. Activar la conexión con IA

Copia `backend/.env.example` como `backend/.env` y agrega tu clave:

```env
OPENAI_API_KEY=tu_clave_aqui
OPENAI_MODEL=gpt-4.1-mini
```

No compartas ni subas el archivo `.env` a GitHub. La clave debe permanecer en el servidor, nunca en el frontend.

La ruta `/api/chat` devuelve una respuesta de demostración si no hay clave configurada. Al configurar la clave, intenta conectarse al modelo mediante el SDK oficial.

## 4. Próximas etapas sugeridas
1. Autenticación y perfiles.
2. PostgreSQL y persistencia de conversaciones.
3. Importación y análisis de Excel.
4. Carga y extracción de documentos.
5. Voz.
6. Automatizaciones con confirmación explícita.
7. Empaquetado de escritorio con Tauri y pruebas en cada sistema operativo.

Este paquete es un punto de partida funcional, no una plataforma terminada. Antes de usarlo con datos reales, agrega autenticación, permisos, validación de archivos, límites de uso, copias de seguridad y controles de seguridad.
