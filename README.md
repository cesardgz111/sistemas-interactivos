# Sistemas Interactivos · Unidad 1

Demo comparativa de dos paradigmas de interacción sobre un mismo contenido:
un **quiz por selección** (GUI) frente a un **asistente conversacional** en
lenguaje natural (NUI), con una visualización del ciclo de interacción de
7 elementos que se anima con cada acción del usuario en cualquiera de los
dos paneles.

**Equipo**
- María Fernanda Márquez López
- César Eduardo Rodríguez Murillo
- Efrén Álvarez Macedo

## Qué incluye

| Panel | Paradigma | Mecánica |
|---|---|---|
| Izquierdo | GUI · interacción por selección | Quiz de 10 tarjetas: se muestra una definición y se elige el término correcto entre 4 opciones |
| Derecho | NUI · lenguaje natural | Chat con un asistente que responde preguntas sobre los temas de la Unidad 1 |

Arriba de ambos paneles, el **ciclo de interacción** (usuario → entrada →
procesamiento → salida → retroalimentación) se ilumina en secuencia cada vez
que se responde una tarjeta o se envía un mensaje, para hacer visible que los
dos paradigmas recorren el mismo ciclo.

El pie de página resume la evolución histórica CLI → GUI → NUI → XR.

## Estructura

```
backend/
  server.js      Servidor Express: sirve el frontend y expone POST /api/chat
  package.json   Dependencias (express, dotenv)
frontend/
  index.html     Aplicación completa: HTML + CSS + JS, sin build step
.env.example     Plantilla de variables de entorno
```

El frontend es HTML/JS plano —sin frameworks ni compilación— y se sirve como
estático desde el mismo Express.

## Cómo ejecutarlo

Requiere Node.js 18 o superior (usa `fetch` nativo).

```bash
cd backend
npm install
cp ../.env.example .env    # y editar con la API key real
npm start
```

Abrir <http://localhost:4100>.

### Variables de entorno

| Variable | Descripción |
|---|---|
| `ANTHROPIC_API_KEY` | API key de Anthropic, usada por `/api/chat` |
| `PORT` | Puerto del servidor (por defecto `4100`) |

La API key se lee **solo** desde `.env` en el servidor y nunca se expone al
navegador: el frontend llama a `/api/chat` y es el backend quien habla con la
API de Anthropic.

## API

### `POST /api/chat`

```json
{ "message": "¿Qué es NUI?" }
```

Respuesta:

```json
{ "reply": "NUI significa Natural User Interface..." }
```

Los mensajes se limitan a 500 caracteres de forma intencional, para evitar
abuso del endpoint en una demo pública.

| Código | Cuerpo | Causa |
|---|---|---|
| 400 | `{"error":"missing_message"}` | Falta el campo `message` o viene vacío |
| 400 | `{"error":"message_too_long"}` | Más de 500 caracteres |
| 502 | `{"error":"upstream_error"}` | Error al llamar a la API de Anthropic |
| 500 | `{"error":"server_error"}` | Error interno |
