# V Flights (Flight Comparison Tool) - Comparador Inteligente de Vuelos Recurrentes

Plataforma SaaS diseñada para detectar oportunidades de vuelo basadas en patrones semanales flexibles (por ejemplo, viajar siempre de viernes a domingo o de lunes a miércoles) dentro de un rango temporal, número de pasajeros, preferencia de escalas (solo vuelos directos o con escalas) y un límite de presupuesto opcional (pudiendo buscar también el vuelo más barato posible sin tope).

Incorpora a **Vera**, un agente conversacional de Inteligencia Artificial Multi-Skill que procesa peticiones en lenguaje natural, recomienda destinos verificando conexiones directas y orquesta la monitorización asíncrona mediante tareas en segundo plano y avisos enriquecidos por Telegram.

Proyecto desarrollado como **Trabajo de Fin de Máster (TFM)** en Desarrollo de Software con Inteligencia Artificial (BigSchool).

---

## Recursos de Entrega del TFM

| Recurso | Enlace / Acceso |
|---|---|
| **Aplicación desplegada (Producción)** | [https://flight-comparison-tool.vercel.app/](https://flight-comparison-tool.vercel.app/) *(requiere parámetro `?key=...` de acceso privado; la clave de invitación se adjunta en el formulario de entrega de BigSchool)* |
| **Repositorio público (GitHub)** | [https://github.com/seforox/flight-comparison-tool](https://github.com/seforox/flight-comparison-tool) |
| **Presentación (Slides)** | [https://docs.google.com/presentation/d/1GK2zMz-uGHmlkwsic9vGDZWg8XTgO4mLeW2YVIe0F7c/edit?usp=sharing](https://docs.google.com/presentation/d/1GK2zMz-uGHmlkwsic9vGDZWg8XTgO4mLeW2YVIe0F7c/edit?usp=sharing) |
| **Vídeo explicativo (con captura de pantalla)** |[https://www.youtube.com/watch?v=TLi21pkfTI8](https://www.youtube.com/watch?v=TLi21pkfTI8) |

---

## Acceso a la Aplicación y Credenciales de Prueba

### 1. Acceso al Despliegue en Producción
La plataforma está desplegada en producción con una arquitectura distribuida (**Vercel** para el frontend Next.js y **Railway** para el backend NestJS, PostgreSQL 15 y Redis 7).

Por seguridad y control de cuotas de API externas, el despliegue cuenta con una puerta de acceso privado activable por variable de entorno (`PRIVATE_ACCESS_ENABLED`):
- **URL base:** [https://flight-comparison-tool.vercel.app/](https://flight-comparison-tool.vercel.app/)
- **Acceso con clave de invitación:** `https://flight-comparison-tool.vercel.app/?key=<CLAVE_ADJUNTA_EN_BIGSCHOOL>`
  > La clave `key` se entrega directamente en el formulario de evaluación de **BigSchool**. Al abrir el enlace con `?key=...`, se emite una cookie `HttpOnly` firmada (válida durante 30 días) y se redirige automáticamente a la aplicación limpia.

Para más detalles sobre la arquitectura de despliegue y las capas de privacidad, consulta [`docs/10-despliegue-produccion-y-acceso-privado.md`](./docs/10-despliegue-produccion-y-acceso-privado.md).

### 2. Usuario y Contraseña de Prueba
Puedes iniciar sesión directamente desde `/login` con la siguiente cuenta de evaluación:

- **Email:** `tfmbigschool@test.com`
- **Contraseña:** `tfmbigschoolpass`

> **Opcional (Notificaciones en Telegram):** Una vez dentro del panel, puedes vincular tu propio `Chat ID` desde el botón **Telegram** de la barra superior siguiendo la guía interactiva de 3 pasos (`@userinfobot` ➔ `@asistente_comparador_vuelos_bot`).

---

## Stack Tecnológico

* **Frontend (`apps/web`):** Next.js `16.4.6` (App Router + Turbopack + `Proxy`), React `19.3.0`, TypeScript 5, Tailwind CSS v4, diseño accesible (WAI-ARIA) y responsivo bajo la marca **V Flights**.
* **Backend (`apps/api`):** NestJS 11, TypeScript, Arquitectura Hexagonal (Puertos y Adaptadores), validación estricta con `class-validator` / `class-transformer` y pruebas unitarias con Jest (TDD).
* **Base de Datos & ORM:** PostgreSQL 15, Prisma ORM 6 (con histórico de migraciones SQL y catálogo autosembrado de **+8.000 aeropuertos IATA** + códigos metropolitanos).
* **Colas, Asincronía y Sesiones:** Redis 7, BullMQ 5 (control de tasa, deduplicación por alerta, cancelación de jobs), `@nestjs/schedule` (Cron Job configurable) y lista negra de tokens JWT en Redis.
* **Inteligencia Artificial:** Firebase Genkit + Google Gemini API (`@genkit-ai/googleai`, *Structured Outputs*) con arquitectura modular basada en `SKILL.md` (`DEFINED_SEARCH` y `DESTINATION_RECOMMENDER`) y motor local determinista de respaldo (`USE_AGENT_MOCK`).
* **Servicios Externos:** Ignav Flight API (datos de vuelos reales en vivo y modo Mock configurable `USE_IGNAV_MOCK`), Telegram Bot API vía `telegraf` (notificaciones push enriquecidas).
* **Infraestructura y Despliegue:** Monorepo gestionado con `pnpm workspaces` (`pnpm@12.9.1`), Docker y Docker Compose (desarrollo local), **Vercel** (frontend + BFF Proxy `/api/proxy`) y **Railway** (backend Dockerizado 24/7 + PostgreSQL + Redis).

---

## Estructura del Proyecto

```text
flight-comparison-tool/
├── apps/
│   ├── api/                                      # Backend NestJS 11 (Puerto 3001)
│   │   ├── prisma/
│   │   │   ├── migrations/                       # Histórico SQL (init, adults, airports, directOnly, maxPriceEur opcional)
│   │   │   ├── airports-seed.json                # Catálogo semilla con +8.000 aeropuertos IATA mundiales
│   │   │   ├── seed-airports.js                  # Script auxiliar de sembrado manual de aeropuertos
│   │   │   └── schema.prisma                     # Esquema de datos (User, Alert, Match, Airport)
│   │   ├── src/
│   │   │   ├── domain/                           # Capa de Dominio (Puertos, DTOs con validaciones y Calculadora de Fechas)
│   │   │   ├── application/                      # Casos de Uso (Controladores, Scheduler, Processor, Agente IA y Skills)
│   │   │   │   ├── controllers/                  # Auth, Alerts, Agent, Airports y HealthController
│   │   │   │   ├── services/                     # AlertScheduler, FlightSearchProcessor, AlertParserAgent (+ tests .spec.ts)
│   │   │   │   └── skills/                       # defined-search/SKILL.md y destination-recommender/SKILL.md
│   │   │   ├── infrastructure/                   # Adaptadores (IgnavAdapter, TelegramAdapter, Prisma, Auth JWT/Redis, ApiGatewayGuard, Worker)
│   │   │   ├── genkit.flows.ts                   # Flujos exportados para Firebase Genkit Developer UI
│   │   │   ├── app.module.ts
│   │   │   └── main.ts
│   │   ├── .env.example                          # Plantilla de variables del backend (lista para modo local)
│   │   └── Dockerfile                            # Imagen de producción para Railway (node:22-slim + Prisma + NestJS)
│   └── web/                                      # Frontend Next.js 16 "V Flights" (Puerto 3000)
│       ├── public/                               # Activos estáticos e identidad visual (logo.jpg, iconos)
│       ├── src/
│       │   ├── app/
│       │   │   ├── api/proxy/[...path]/route.ts  # Proxy BFF en servidor para ocultar el backend y reenviar cabeceras seguras
│       │   │   ├── login/page.tsx                # Inicio de sesión y registro con botón para mostrar/ocultar contraseña
│       │   │   ├── robots.ts                     # Generación dinámica de robots.txt según BLOCK_SEARCH_ENGINES
│       │   │   ├── layout.tsx                    # Layout raíz en español con skip-link de accesibilidad
│       │   │   ├── page.tsx                      # Dashboard principal (Comparador, Mis alertas, Modal guía de Telegram)
│       │   │   └── globals.css                   # Estilos globales Tailwind CSS v4
│       │   ├── components/
│       │   │   ├── LandingView.tsx               # Landing Page pública explicativa para usuarios no autenticados
│       │   │   ├── CreateAlertForm.tsx           # Buscador de patrones semanales con atajos de fecha, escalas y precio opcional
│       │   │   ├── AirportSelector.tsx           # Selector autocompletable conectado a los +8.000 aeropuertos IATA
│       │   │   ├── AlertCard.tsx                 # Detalle de alerta, edición inline, tuplas y gráfica comparativa
│       │   │   └── AgentChatbot.tsx              # Widget flotante y ampliable del Agente IA "Vera" (botón compacto en móvil)
│       │   ├── lib/
│       │   │   └── api.ts                        # Cliente HTTP tipado (directo o vía /api/proxy), gestión JWT y caché de aeropuertos
│       │   └── proxy.ts                          # Next.js Proxy: puerta de acceso privado (?key=...) y cabecera X-Robots-Tag
│       └── .env.example                          # Plantilla de variables del frontend (lista para modo local)
├── docs/                                         # Documentación técnica detallada (01 al 11)
├── docker-compose.yml                            # Servicios de infraestructura local (PostgreSQL 15 y Redis 7)
├── railway.json                                  # Configuración de build Docker y healthcheck (/health) para Railway
├── .dockerignore                                 # Exclusiones para la imagen Docker de producción
├── package.json                                  # Scripts raíz del monorepo (dev, build, test:api)
├── pnpm-workspace.yaml                           # Configuración del monorepo pnpm
├── SPEC.md                                       # Especificación técnica del sistema
├── AGENTS.md                                     # Reglas de desarrollo, arquitectura y TDD
└── README.md
```

---

## Funcionalidades Principales

1. **Gestión de Alertas por Patrones Semanales, Pasajeros, Escalas y Presupuesto Flexible:**
   - Configuración de alertas basadas en días fijos de la semana (ej. salida en viernes y regreso en domingo), rango de fechas, número de pasajeros (`adults`), preferencia de escalas (`directOnly`: solo vuelos directos o con escalas) y presupuesto máximo **opcional** (`maxPriceEur`, pudiendo dejarlo vacío para buscar el vuelo más barato disponible).
   - Validaciones de negocio en frontend y backend para impedir búsquedas inválidas (mismo aeropuerto de origen y destino, ida y vuelta el mismo día o rangos sin combinaciones válidas).
   - Edición inline de cualquier parámetro de una alerta activa o pausada directamente desde la interfaz.
2. **Buscador Global de +8.000 Aeropuertos IATA:**
   - Base de datos autosembrada al arranque con más de 8.000 aeropuertos mundiales e inclusión de códigos metropolitanos (`LON`, `PAR`, `ROM`, `TYO`, `NYC`, `TCI`, `MIL`, `STO`, etc.), ordenados por popularidad y relevancia, combinada con caché híbrida en memoria en el frontal.
3. **Ciclo de Vida Inteligente (`ACTIVE`, `PAUSED`, `TRIGGERED`, `COMPLETED`):**
   - Pausa manual para ahorrar cuota y silenciar avisos (cancelando jobs pendientes en BullMQ).
   - Paso automático a `TRIGGERED` (*Vuelo encontrado*) en cuanto se detecta al menos un vuelo válido que cumpla los criterios de la alerta, evitando spam en ejecuciones repetidas.
   - Aviso proactivo tras nuevos ciclos del Cron (`pendingCompletionPrompt`) preguntando al usuario si desea archivar la alerta como `COMPLETED` o mantenerla activa.
   - Expiración automática a `COMPLETED` cuando el rango de fechas finaliza.
4. **Agente IA Conversacional Multi-Skill ("Vera"):**
   - **Skill 1 (`DEFINED_SEARCH`):** Extrae rutas, días de la semana, fechas o meses naturales, número de pasajeros, preferencia de escalas (directo/escalas) y presupuesto opcional; aclara automáticamente si el presupuesto es **máximo por persona o máximo total** cuando viajan varios pasajeros y solicita confirmación explícita antes de crear la alerta.
   - **Skill 2 (`DESTINATION_RECOMMENDER`):** Solicita primero el aeropuerto de origen, verifica la disponibilidad de vuelos directos desde dicho origen y presenta **5 recomendaciones interactivas** adaptadas a la temática (playa, montaña, país concreto o escapadas económicas).
5. **Interfaz Visual "V Flights" (Next.js 16 + React 19):**
   - **Landing Page pública** explicativa con demostración visual de escapadas semanales.
   - **Panel de Control en dos vistas:** *Comparador de vuelos* (buscador + última alerta en tiempo real) y *Mis alertas* (filtros combinados por estado y escalas, grid responsivo con paginación por scroll en móvil y gráfica comparativa de barras por combinación de fechas).
   - **Accesibilidad y UX móvil:** Navegación por teclado, skip-link, atributos WAI-ARIA, botón de mostrar/ocultar contraseña en `/login`, guía paso a paso integrada para vincular Telegram y widget flotante de Vera minimizado en la esquina inferior derecha en dispositivos móviles.
6. **Motor Asíncrono y Notificaciones Push en Telegram:**
   - Búsqueda inmediata al crear o editar la alerta y revisión recurrente mediante Cron Job (`ALERT_CRON_SCHEDULE`), enviando un resumen unificado por Telegram con aerolínea, escalas, hora de salida, duración y enlace directo a Google Flights (incluyendo filtro de vuelos directos cuando aplica).
7. **Seguridad Multicapa:**
   - Autenticación JWT con `bcryptjs`, protección por Guards, validación global con `ValidationPipe` y cierre de sesión real (`POST /auth/logout`) con revocación en Redis.
   - Capas opcionales de privacidad para producción activables por entorno: puerta de acceso por enlace con `?key=...` (`src/proxy.ts`), proxy BFF (`/api/proxy`) + `ApiGatewayGuard` (`x-api-gateway-secret`), bloqueo de indexación (`robots.txt` + `X-Robots-Tag`) y control de registro (`ALLOW_REGISTRATION` / `ALLOWED_EMAILS`).

---

## Instalación y Ejecución en Local

Esta guía explica paso a paso cómo preparar un equipo desde cero (Windows, macOS o Linux) y levantar **V Flights** en local.

> **Listo para funcionar en local sin claves externas:** las plantillas `apps/api/.env.example` y `apps/web/.env.example` vienen preconfiguradas para desarrollo local:
> - **Sin puerta de acceso privado (`PRIVATE_ACCESS_ENABLED="false"`):** entras directamente a `http://localhost:3000` sin necesidad de `?key=...`.
> - **Registro de usuarios abierto (`ALLOW_REGISTRATION="true"` y `ALLOWED_EMAILS=""`):** puedes crear tus propias cuentas desde `/login`.
> - **Mocks activados por defecto (`USE_IGNAV_MOCK="true"` y `USE_AGENT_MOCK="true"`):** no necesitas API Key de Ignav ni de Google Gemini para probar vuelos ni el chat de Vera.
> - **Sin gateway bloqueado (`API_GATEWAY_ENABLED="false"`):** el frontend conecta directamente con `http://localhost:3001`.

---

### Parte 1: Requisitos Previos e Instalación de Herramientas

Necesitarás instalar **Git**, **Node.js**, **pnpm** y **Docker** (con Docker Compose). Si ya tienes alguna de estas herramientas instalada, comprueba su versión con el comando de verificación correspondiente y pasa a la siguiente.

#### 1. Instalar Git
- **Windows:** descarga el instalador desde [git-scm.com/downloads](https://git-scm.com/downloads) o instálalo con `winget`:
  ```powershell
  winget install --id Git.Git -e --source winget
  ```
- **macOS:** ejecuta `xcode-select --install` o usa Homebrew (`brew install git`).
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt update && sudo apt install -y git
  ```
- **Verificar instalación:**
  ```bash
  git --version
  ```

#### 2. Instalar Node.js (v20+ requerido, recomendado v22 LTS)
- **Windows / macOS (opción más sencilla):** descarga el instalador **LTS (v22)** desde [nodejs.org](https://nodejs.org/) y sigue el asistente (incluye `npm` y `corepack`).
  - En Windows también puedes instalarlo con `winget`:
    ```powershell
    winget install OpenJS.NodeJS.LTS
    ```
  - En macOS también puedes usar Homebrew:
    ```bash
    brew install node@22
    ```
- **Linux (Ubuntu/Debian) con `nvm` (recomendado):**
  ```bash
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
  # Reinicia la terminal (o ejecuta: source ~/.bashrc) y luego:
  nvm install 22
  nvm use 22
  ```
- **Verificar instalación** *(cierra y vuelve a abrir la terminal tras instalar)*:
  ```bash
  node -v   # Debe mostrar v20.x o superior (recomendado v22.x)
  npm -v
  ```

#### 3. Instalar `pnpm` (`pnpm@12.9.1`)
El proyecto utiliza `pnpm workspaces` con la versión fijada en `package.json` (`pnpm@12.9.1`). Elige **una** de las siguientes opciones:

- **Opción A — Con Corepack (recomendada, viene incluido con Node.js):**
  ```bash
  corepack enable
  corepack prepare pnpm@12.9.1 --activate
  ```
- **Opción B — Instalación global mediante `npm`:**
  ```bash
  npm install -g pnpm@12.9.1
  ```
- **Opción C — Gestores de paquetes del sistema:**
  - **Windows (PowerShell):** `winget install pnpm.pnpm`
  - **macOS (Homebrew):** `brew install pnpm`
- **Verificar instalación:**
  ```bash
  pnpm -v   # Debe mostrar 12.x (idealmente 12.9.1)
  ```
  > **Nota en Windows (PowerShell):** si al ejecutar `pnpm` aparece un error indicando que la ejecución de scripts (`pnpm.ps1`) está deshabilitada, tienes dos soluciones:
  > 1. Habilitar scripts locales para tu usuario en PowerShell:
  >    ```powershell
  >    Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
  >    ```
  > 2. O ejecutar todos los comandos desde **CMD (Símbolo del sistema)** o **Git Bash**.

#### 4. Instalar Docker y Docker Compose
Se utilizan para levantar **PostgreSQL 15** y **Redis 7** en contenedores sin tener que instalarlos ni configurarlos a mano en tu sistema.

- **Windows y macOS:** descarga e instala [Docker Desktop](https://www.docker.com/products/docker-desktop/) *(en Windows requiere tener WSL 2 activado; el propio instalador de Docker Desktop te guía)*. **Asegúrate de abrir Docker Desktop** antes de continuar hasta que indique que el motor está en ejecución (*Engine running*).
- **Linux (Ubuntu/Debian):** sigue la guía oficial de [Docker Engine + Compose Plugin](https://docs.docker.com/engine/install/).
- **Verificar instalación:**
  ```bash
  docker --version
  docker compose version
  ```

---

### Parte 2: Instalación y Puesta en Marcha del Proyecto

#### Paso 1: Clonar el repositorio
```bash
git clone https://github.com/seforox/flight-comparison-tool.git
cd flight-comparison-tool
```

#### Paso 2: Crear los archivos de variables de entorno (`.env`)
Copia las plantillas `.env.example` (sin eliminar ni renombrar los archivos originales). Ambas vienen **listas para funcionar en local tal cual**:

- **En macOS / Linux / Git Bash:**
  ```bash
  cp apps/api/.env.example apps/api/.env
  cp apps/web/.env.example apps/web/.env.local
  ```
- **En Windows (PowerShell):**
  ```powershell
  Copy-Item apps/api/.env.example apps/api/.env
  Copy-Item apps/web/.env.example apps/web/.env.local
  ```
- **En Windows (CMD):**
  ```cmd
  copy apps\api\.env.example apps\api\.env
  copy apps\web\.env.example apps\web\.env.local
  ```

> **¿Qué queda configurado por defecto al copiar estas plantillas?**
>
> | Archivo | Configuración por defecto en local | Efecto |
> |---|---|---|
> | `apps/api/.env` | `CORS_ORIGIN="http://localhost:3000"` | Permite peticiones desde el frontal local |
> | `apps/api/.env` | `DATABASE_URL` y `REDIS_URL` apuntando a `localhost` | Conectan directamente con los contenedores de `docker-compose.yml` |
> | `apps/api/.env` | `ALLOW_REGISTRATION="true"` y `ALLOWED_EMAILS=""` | Permite registrar cualquier usuario nuevo desde `/login` |
> | `apps/api/.env` | `API_GATEWAY_ENABLED="false"` | Permite llamadas directas del frontal al backend |
> | `apps/api/.env` | `USE_IGNAV_MOCK="true"` y `USE_AGENT_MOCK="true"` | Vuelos y agente IA "Vera" funcionan sin API keys externas |
> | `apps/web/.env.local` | `NEXT_PUBLIC_USE_API_PROXY="false"` y `NEXT_PUBLIC_API_URL="http://localhost:3001"` | El navegador llama directamente a la API local |
> | `apps/web/.env.local` | `PRIVATE_ACCESS_ENABLED="false"` | Acceso directo en `http://localhost:3000` sin parámetro `?key=...` |
>
> **Opcional (activar servicios reales en local):** si en algún momento quieres probar las APIs reales, edita `apps/api/.env`:
> - **Vuelos reales (Ignav):** cambia `USE_IGNAV_MOCK="false"` y rellena `IGNAV_API_KEY`.
> - **Agente IA real (Google Gemini):** cambia `USE_AGENT_MOCK="false"` y rellena `GOOGLE_GENAI_API_KEY`.
> - **Notificaciones push reales (Telegram):** rellena `TELEGRAM_BOT_TOKEN` con el token de [@BotFather](https://t.me/BotFather).

#### Paso 3: Levantar PostgreSQL 15 y Redis 7 con Docker
Desde la raíz del proyecto, arranca los contenedores en segundo plano:
```bash
docker compose up -d
```
Puedes comprobar que ambos servicios (`flight-db` en el puerto `5432` y `flight-redis` en el puerto `6379`) están activos con:
```bash
docker compose ps
```

#### Paso 4: Instalar las dependencias del monorepo
Desde la raíz del proyecto, ejecuta:
```bash
pnpm install
```
Esto instalará todas las dependencias del monorepo (`apps/api` y `apps/web`) respetando el `pnpm-lock.yaml`.

#### Paso 5: Generar el cliente de Prisma y aplicar las migraciones
Con PostgreSQL ya arrancado en Docker, genera el cliente de Prisma y crea las tablas en la base de datos local:
```bash
pnpm --filter api exec prisma generate
pnpm --filter api exec prisma migrate deploy
```
> **Notas importantes:**
> - Usa siempre `pnpm --filter api exec prisma` en lugar de `npx prisma` para asegurar que se ejecuta Prisma 6 instalado en el proyecto.
> - **Si en redes corporativas o Windows `prisma generate` falla con `unable to verify the first certificate`**, ejecútalo indicando los certificados del sistema:
>   - **PowerShell:** `$env:NODE_OPTIONS="--use-system-ca"; pnpm --filter api exec prisma generate`
>   - **CMD:** `set NODE_OPTIONS=--use-system-ca && pnpm --filter api exec prisma generate`
> - **Catálogo de aeropuertos:** al iniciar el backend por primera vez, `AirportsController` comprobará la tabla `Airport` y sembrará automáticamente los **+8.000 aeropuertos IATA** desde `apps/api/prisma/airports-seed.json` (no requiere paso manual; si alguna vez quieres ejecutarlo manualmente, existe `node apps/api/prisma/seed-airports.js`).

#### Paso 6: Iniciar la aplicación en modo desarrollo
- **Opción 1 — Backend y Frontend en paralelo desde la raíz (recomendada):**
  ```bash
  pnpm dev
  ```
- **Opción 2 — Por separado en dos terminales:**
  - Terminal 1 — Backend NestJS (`http://localhost:3001`):
    ```bash
    pnpm dev:api
    ```
  - Terminal 2 — Frontend Next.js (`http://localhost:3000`):
    ```bash
    pnpm dev:web
    ```

Comprueba que todo está operativo:
- **API (healthcheck):** abre [http://localhost:3001/health](http://localhost:3001/health) → debe responder `{"status":"ok",...}`.
- **Frontend:** abre [http://localhost:3000](http://localhost:3000) → verás la landing page de **V Flights** directamente, sin pedir ninguna clave.

#### Paso 7: Crear un usuario local y probar la aplicación
La base de datos PostgreSQL local arranca vacía *(la cuenta de evaluación `tfmbigschool@test.com` solo existe en producción)*.

1. Entra en [http://localhost:3000/login](http://localhost:3000/login).
2. Selecciona la pestaña **Crear Cuenta** e introduce un correo electrónico y una contraseña (mínimo 6 caracteres).
3. Una vez dentro del panel, ya puedes:
   - Buscar rutas en el selector de **+8.000 aeropuertos IATA**.
   - Crear, editar, pausar o reanudar alertas semanales (el motor BullMQ devolverá vuelos simulados al instante gracias a `USE_IGNAV_MOCK="true"`).
   - Abrir el chat de **Vera** y probar tanto búsquedas definidas como recomendaciones de destinos en modo local (`USE_AGENT_MOCK="true"`).

#### Paso 8: Tests unitarios, compilación y utilidades (opcional)
- **Ejecutar la suite de tests unitarios (Jest) del backend:**
  ```bash
  pnpm test:api
  ```
- **Compilar backend y frontend para verificar que no hay errores de TypeScript/build:**
  ```bash
  pnpm build
  ```
- **Abrir la interfaz de depuración de Firebase Genkit:**
  ```bash
  cd apps/api && pnpm genkit:ui
  ```
- **Detener los contenedores de Docker al terminar:**
  ```bash
  docker compose down
  ```
  *(Si quieres borrar completamente los datos locales de PostgreSQL y Redis para empezar con una base de datos limpia, usa `docker compose down -v` y vuelve a ejecutar los Pasos 3 y 5.)*

---

### Solución Rápida de Problemas Comunes en Local

- **Error de conexión a PostgreSQL o Redis (`ECONNREFUSED`):** verifica que Docker Desktop está abierto y ejecuta `docker compose up -d`.
- **Puertos ocupados (`3000`, `3001`, `5432` o `6379`):** asegúrate de no tener otro servidor Next.js, NestJS, PostgreSQL o Redis local usando esos puertos.
- **El frontal pide acceso privado (`403 Acceso privado`):** comprueba que `PRIVATE_ACCESS_ENABLED="false"` en `apps/web/.env.local` y reinicia `pnpm dev`.
- **No deja registrar nuevos usuarios (`403` en `/auth/register`):** comprueba que `ALLOW_REGISTRATION="true"` y `ALLOWED_EMAILS=""` en `apps/api/.env` y reinicia `pnpm dev`.
- **Error de CORS en el navegador:** verifica que `CORS_ORIGIN="http://localhost:3000"` en `apps/api/.env` (sin barra `/` al final).

---

## Evolución Futura / Roadmap (Post-MVP)

Algunas capacidades pensadas para la evolución del producto se han dejado fuera del alcance de este MVP y se detallan en [`docs/11-roadmap-y-evolucion-futura.md`](./docs/11-roadmap-y-evolucion-futura.md):

* **Cuenta de Usuario y Notificaciones Multicanal:** verificación de correo electrónico tras el registro, envío de alertas por **email** (como nuevo adaptador del puerto `NotificationProvider` complementario a Telegram), recuperación de contraseña, preferencias de canal en el perfil e inicio de sesión con Google (OAuth2).
* **Capa de Monetización y Modelo *Freemium* (Stripe):** diferenciación entre usuarios gratuitos y suscriptores Pro:

| Capacidad | Plan Gratuito (`FREE`) | Plan Suscripción (`PRO`) |
|---|---|---|
| **Frecuencia de búsqueda (Cron)** | Fija estándar | Configurable (menos horas entre revisiones) |
| **Rango máximo por alerta** | Máximo 1 mes | Múltiples meses |
| **Recarga manual de tarifas** | Bloqueada hasta el siguiente ciclo del Cron | Disponible bajo demanda |
| **Límite de alertas activas** | Cupo máximo reducido | Ampliado / ilimitado |
| **Agente IA "Vera"** | Solo `DEFINED_SEARCH` | `DEFINED_SEARCH` + `DESTINATION_RECOMMENDER` |
| **Funciones avanzadas** | Comparativa estándar | Histórico de evolución de precios y alertas multi-origen/multi-destino |

* **Escalabilidad, Resiliencia y Calidad Técnica:** persistencia de sesiones conversacionales de **Vera** en Redis + bloqueo distribuido del Cron para escalado horizontal multi-réplica, caché compartida de búsquedas de vuelos en Redis (TTL) para optimizar cuota, estrategia **multi-proveedor** sobre `FlightSearchProvider` y pipeline **CI/CD** (GitHub Actions) junto a tests **E2E con Playwright**.

---

## Presentación y Vídeo Explicativo

### Slides del Proyecto
- **Enlace a la presentación:** _[https://docs.google.com/presentation/d/1GK2zMz-uGHmlkwsic9vGDZWg8XTgO4mLeW2YVIe0F7c/edit?usp=sharing]_

### Vídeo Explicativo (con captura de pantalla)
- **Enlace al vídeo demostrativo:** _[https://www.youtube.com/watch?v=TLi21pkfTI8]_

---

## Índice de Documentación Técnica (`docs/`)

1. [`01-infraestructura-y-arquitectura.md`](./docs/01-infraestructura-y-arquitectura.md): Monorepo `pnpm`, Docker Compose, Arquitectura Hexagonal y componentes de producción.
2. [`02-modelo-de-datos-y-migraciones.md`](./docs/02-modelo-de-datos-y-migraciones.md): Esquema Prisma (`User`, `Alert`, `Match`, `Airport`), ciclo de vida, presupuesto opcional e histórico de migraciones.
3. [`03-dominio-tdd-y-motor-asincrono.md`](./docs/03-dominio-tdd-y-motor-asincrono.md): Desarrollo TDD, agrupación de búsquedas, deduplicación en BullMQ y recordatorios de completado en el Cron.
4. [`04-proveedor-vuelos-ignav-y-mocks.md`](./docs/04-proveedor-vuelos-ignav-y-mocks.md): Adaptador `IgnavAdapter`, filtrado de vuelos directos (`directOnly`), enlaces a Google Flights y catálogo de Mocks.
5. [`05-seguridad-jwt-y-notificaciones-telegram.md`](./docs/05-seguridad-jwt-y-notificaciones-telegram.md): Autenticación JWT, revocación en Redis, control de registro, `ApiGatewayGuard` y notificaciones en Telegram.
6. [`06-agente-conversacional-y-skills.md`](./docs/06-agente-conversacional-y-skills.md): Agente IA "Vera", arquitectura Multi-Skill (`SKILL.md`), verificación de vuelos directos, presupuesto opcional/por persona/total y Genkit Flows.
7. [`07-guia-de-pruebas-postman-curl.md`](./docs/07-guia-de-pruebas-postman-curl.md): Colección completa de ejemplos `cURL` para probar Auth, Aeropuertos, Alertas y el Agente IA.
8. [`08-arquitectura-y-componentes-frontend.md`](./docs/08-arquitectura-y-componentes-frontend.md): Arquitectura del Frontend **V Flights** (Next.js 16 + React 19), proxy BFF, cliente API, caché de aeropuertos y desglose de componentes.
9. [`09-ux-ui-accesibilidad-y-flujos-frontal.md`](./docs/09-ux-ui-accesibilidad-y-flujos-frontal.md): Diseño UX/UI, flujos interactivos, gráficas comparativas, responsividad móvil y accesibilidad WAI-ARIA.
10. [`10-despliegue-produccion-y-acceso-privado.md`](./docs/10-despliegue-produccion-y-acceso-privado.md): Guía de despliegue en Vercel + Railway, variables de entorno y capas de acceso privado activables por flag.
11. [`11-roadmap-y-evolucion-futura.md`](./docs/11-roadmap-y-evolucion-futura.md): Futuros pasos Post-MVP (verificación y alertas por email, monetización Free vs. Pro, histórico de precios, escalado horizontal en Redis, multi-proveedor y CI/CD).
