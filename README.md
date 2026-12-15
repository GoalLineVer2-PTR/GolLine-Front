# GolLine-Front — Cartel Gigante del Estadio (FIFA GLT) 🏟️

Pantalla broadcast oficial del estadio para el ecosistema **GoalLine v2.0**. Desarrollada en **HTML5, CSS3 y JavaScript Vanilla** (sin frameworks ni bundler), muestra en tiempo real las resoluciones arbitrales de **Goal-Line Technology (`ESPERANDO JUGADA...`, `¡GOL CONFIRMADO!`, `NO ES GOL`)** junto con la telemetría del disparo en menos de `10 ms`.

---

## Ecosistema GoalLine v2.0

| Repositorio | Rol en la Arquitectura |
| :--- | :--- |
| **`GolLine-Front`** *(este repo)* | Cartel Gigante del Estadio sincronizado en tiempo real (`/ws/var-state` + fallback REST). |
| [`GolLine-Back`](https://github.com/GoalLineVer2-PTR/GolLine-Back) | Backend `.NET 8` (Azure Container Apps), API REST, SignalR, WebSocket Relay, MongoDB/Cosmos DB y Cabina VAR Web. |
| [`GolLine-Godot`](https://github.com/GoalLineVer2-PTR/GolLine-Godot) | Simulador 3D en Godot 4.3 (`240 Hz`), sensor FIFA GLT, Replay VAR y emisor multicámara 4x. |

---

## Características Principales

- **Sincronización instantánea (`< 10 ms`)**: conexión directa por **WebSocket nativo** (`/ws/var-state`) sin bloqueos CORS (funciona incluso abierto localmente vía `file://`) y reconexión automática cada `1.5 s`.
- **Fallback automático a REST**: si el WebSocket se desconecta, activa automáticamente polling contra `GET /api/EstadoVAR` cada `250 ms` hasta recuperar la conexión en vivo.
- **Consistencia garantizada por secuencia (`seq`)**: valida `seqNuevo > ultimoSeqServidor` para evitar retrocesos o estados fuera de orden.
- **3 Estados Broadcast a Pantalla Completa**:
  - `idle` (`pantalla--idle`): `ESPERANDO JUGADA...` (`FIFA GOAL-LINE TECHNOLOGY • 240Hz`).
  - `gol` (`pantalla--gol`): `¡GOL CONFIRMADO!` con velocidad (`KM/H`), porcentaje `GLT %` y detalle de la jugada.
  - `nogol` (`pantalla--nogol`): `NO ES GOL` con telemetría del cruce de línea.
- **Indicador de conectividad (`syncBadge`)**: informa en vivo `WS LIVE`, `POLLING LIVE`, `RECONECTANDO...` o `BACKEND OFFLINE`.
- **Modo prueba visual**: botonera discreta inferior (`Gol`, `No Gol`, `Reposo`) para validar los estados de pantalla sin depender del backend.
- **Contenedor listo para Cloud**: empaquetado sobre `nginx:1.27-alpine` con inyección dinámica de `API_URL` al arranque (`docker-entrypoint.sh`).

---

## Arquitectura y Flujo de Sincronización

```mermaid
flowchart LR
    G["GolLine-Godot 4.3\nSensor FIFA GLT (240 Hz)"] -- "POST /api/EstadoVAR & /api/Disparos" --> B["GoalLineBackend (.NET 8)\nAzure Container Apps"]
    B -- "WSS /ws/var-state (<10 ms, push)" --> F["GolLine-Front\nCartel Gigante del Estadio"]
    F -. "Fallback GET /api/EstadoVAR (250 ms)" .-> B
```

---

## Estructura del Proyecto

```text
GolLine-Front/
├── .github/workflows/      # CI/CD automático hacia Azure Static Web Apps
├── index.html              # Redirección de entrada en raíz para Azure Static Web Apps
├── staticwebapp.config.json# Regla de enrutamiento SWA (/ → /html/index.html, 302)
├── Dockerfile              # Imagen nginx:1.27-alpine (:80) con redirect / → /html/index.html
├── docker-entrypoint.sh    # Inyecta la variable API_URL en js/config.js antes de iniciar Nginx
├── html/
│   └── index.html          # Estructura semántica del Cartel Gigante + botonera de prueba
├── css/
│   └── style.css           # Estilos broadcast full-screen para estados idle, gol y nogol
└── js/
    ├── config.js           # Configuración inyectable (window.GOALLINE_API_URL)
    └── app.js              # Cliente WebSocket (/ws/var-state), control seq y fallback REST
```

---

## Configuración de URL del Backend

`js/app.js` resuelve la URL base del backend en el siguiente orden de prioridad (derivando automáticamente `wss://` desde `https://` y `ws://` desde `http://`):

1. **Parámetro de query string** *(máxima prioridad)*:
   ```text
   https://<tu-frontend>/html/index.html?api=https://<tu-backend>.azurecontainerapps.io
   ```
2. **Variable global en `js/config.js`** *(inyectada por Docker o configurada en Static Web Apps)*:
   ```javascript
   window.GOALLINE_API_URL = 'https://<tu-backend>.azurecontainerapps.io';
   ```
3. **Fallback local por defecto**: `http://127.0.0.1:8080`.

---

## Ejecución y Despliegue

### 1. Ejecución Local Directa
Abrí `html/index.html` directamente en el navegador (o agregá `?api=http://localhost:8080` si apuntás a otro host/puerto).

### 2. Ejecución con Docker
```bash
docker build -t goalline-front .
docker run -d -p 8081:80 -e API_URL="http://localhost:8080" --name goalline-front goalline-front
```
Luego accedé a `http://localhost:8081` (Nginx redirige automáticamente `/` → `/html/index.html`).

### 3. Despliegue en Microsoft Azure (Azure Static Web Apps / Container Apps)
- **Azure Static Web Apps (CI/CD activo)**: el workflow en `.github/workflows/` despliega automáticamente en cada push a `main`. `staticwebapp.config.json` e `index.html` redirigen `/` hacia `/html/index.html`, y `js/config.js` apunta al backend productivo en Azure Container Apps.
- **Azure Container Apps**: alternativamente, se puede desplegar el `Dockerfile` definiendo la variable de entorno `API_URL` apuntando a la URL pública HTTPS de `GoalLineBackend`.
