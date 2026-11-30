# 🏀 NUESTRO CLUB (ex ClubManager) — SaaS de Gestión Integral de Clubes Deportivos
## Handover / Contexto para Continuidad del Desarrollo

> **Última actualización:** 30/11/2026 — Sincronizado contra el código real, repositorio GitHub y despliegue en Producción (Netlify + Supabase).
> Contiene todas las implementaciones completadas: dirección histórica Calle 33 N° 334,
> los 10 clubes de la liga con sus escudos, landing page centenaria, separación estricta
> de roles (RBAC), desvinculación de cuotas del carnet digital, despliegue a producción
> y Manual de Usuario entregable.

---

### 1. Resumen Ejecutivo y Cliente Objetivo

- **Producto:** **Nuestro Club** (nombre de plataforma validado, dominio objetivo: `nuestroclub.com.ar`). SaaS multitenant para la gestión deportiva, médica, financiera y comunicacional de clubes deportivos.
- **Cliente Demo Target:** **Club Atlético Estudiantes de Mercedes (Buenos Aires)** — básquetbol, **Centenario (1926-2026)**. Sede Oficial: **Calle 33 N° 334, Mercedes (Buenos Aires)**.
- **Objetivo:** MVP hiper-pulido y funcional para presentar ante la Comisión Directiva y desplegado en producción para pruebas en vivo.
- **Estado Actual:**
  - ✅ **Desplegado en Producción en Netlify:** `https://clubmanager-n6tc.netlify.app`
  - ✅ **Base de Datos en Producción (Supabase):** PostgreSQL migrada con Drizzle Kit y sembrada con los 10 clubes, categorías, cuotas y usuarios de prueba.
  - ✅ **Manual de Usuario:** Creado y entregable en `Manual-Nuestro-Club.html` (15 módulos para clientes y base de conocimiento de bot).
  - ✅ **Código:** 100% commiteado y pusheado a GitHub (`main`). `npm run typecheck` limpio (0 errores).

---

### 2. Stack Tecnológico y Arquitectura

| Capa | Tecnología |
|---|---|
| Framework | **Next.js 16.4.6** (App Router, Turbopack, RSC + Server Actions) |
| UI | React **19.3.0**, Tailwind CSS **4.3.3** (`@tailwindcss/turbopack`) |
| ORM | Drizzle ORM **0.45.4** + drizzle-kit 0.31 |
| DB Local | **PGlite** embebido (WASM) en `.data/pglite` — sin Docker |
| DB Producción | **PostgreSQL en Supabase** (`us-east-2`) vía `DATABASE_URL` + driver `postgres` 4.1 |
| Hosting Producción | **Netlify** (`@netlify/plugin-nextjs`) en `https://clubmanager-n6tc.netlify.app` |
| Validación | Zod **4.6.7** |
| Pagos | SDK `mercadopago` **2.9.0** + checkout demo propio |
| Notificaciones | WhatsApp Cloud API (links `wa.me` + outbox) |
| Runtime | Node 20+, Windows (`D:\000_SaaS\clubmanager`) |

**Detalles críticos de arquitectura**

- **Multitenancy:** toda tabla de datos de club lleva `club_id` y se consulta **siempre** a través de `getTenant()` (`src/server/tenant.ts`). Nunca consultar sin el filtro de club.
- **Separación Estricta de Permisos (RBAC):** `src/lib/permissions.ts` (roles `platform_admin`, `club_admin`, `coach`, `guardian`, `player`). Se valida con `can(ctx, "permiso")` en cada página y Server Action.
- **Planes:** el plan del club habilita módulos (`module: "jugadores" | "cuotas" | "deportivo" | "comunicaciones" | "reportes"`); los ítems de nav se ocultan si el plan no incluye el módulo.
- **Config Next:** usar siempre **`next.config.mjs`**. No renombrar a `.ts` (bug de canonicalización de rutas en Windows con Turbopack/SWC).
- **DB client:** `src/db/client.ts` usa `DATABASE_URL` si existe; si no, PGlite en `.data/pglite`.
- **Marca:** paleta roja institucional (`--color-brand-*` de `#dc2626` a `#7f1d1d`), azul marino/ink, blanco y dorado centenario en `src/app/globals.css`.

---

### 3. Estado del Repositorio Git y Producción

- **Repo:** `https://github.com/panchito49-cloud/clubmanager.git` — branch `main`.
- **URL Producción:** `https://clubmanager-n6tc.netlify.app`
- **Últimos commits de referencia:**
  - `deea704` *fix: clean toml env vars for production deploy*
  - `397af67` *feat(branding): rename platform to Nuestro Club across UI, auth, landing, reports and exports*
  - `480ab5e` *docs: update handover codex with full MVP implementation, 10 league clubs, landing page and RBAC security*
  - `fa540ee` *fix(medical): consider expiring soon certificates as still legally eligible until expiration date*
  - `c7598fd` *fix(carnet): remove fee status from digital credential and decouple sports eligibility from financial balance*
  - `24ffadd` *fix(players): adapt header, metrics and family links for coach role*
  - `93a92f5` *feat(security): strict RBAC isolation - hide finance/debt/charges from coaches and confine role views*
  - `c86bbe0` *fix(landing): clean transparent circular crest, fix typography and compact fixture cards*
  - `4beb673` *feat(landing): Club Atletico Estudiantes Centenario basketball landing page with official crest and 10 league clubs*
  - `0aa51c0` *feat: complete MVP modules - mobile attendance, guardian portal, WhatsApp comms, executive reports, trips and fixture import*
  - `067a62e` *feat(sports): 10 official basketball league clubs with badges, GPS venues, match scoreboard, fixture seed and CSV template*

---

### 4. Credenciales y Cuentas de Acceso

#### A. Acceso a la Aplicación (Tanto en Local como en Producción)

- **URL Producción:** `https://clubmanager-n6tc.netlify.app`
- **URL Local:** `http://localhost:3000`

| Rol | Usuario | Clave | Perfil de Acceso |
|---|---|---|---|
| Superadmin plataforma | `admin@clubmanager.app` | `CambiarEstaClave123!` | Visión global multiclub (`/admin`) |
| Admin del club | `admin@barrio-norte.demo` | `Demo2026!` | Acceso total directivo y tesorería |
| Entrenador (DT) | `martin.ferreyra@barrio-norte.demo` | `Demo2026!` | Exclusivo deportivo (sin ver finanzas) |
| Entrenadora (DT) | `lucia.benitez@barrio-norte.demo` | `Demo2026!` | Exclusivo deportivo (sin ver finanzas) |
| Tutor / Familia | `carla.gomez@barrio-norte.demo` | `Demo2026!` | Portal familiar de sus propios hijos |
| Jugador | `tomas.gomez@barrio-norte.demo` | `Demo2026!` | Carnet digital y calendario |

#### B. Infraestructura en la Nube

| Servicio | Identificador / Proyecto | Cuenta / Acceso |
|---|---|---|
| **GitHub** | `panchito49-cloud/clubmanager` | `panchito49@gmail.com` |
| **Netlify** | `clubmanager-n6tc` (`clubmanager-n6tc.netlify.app`) | `francisco.smoljanovich@tmoviles.com.ar` |
| **Supabase** | `NuestroClub` (Project ref: `wnqdybprpkojtszdriuv`, Región: `us-east-2`) | `francisco.smoljanovich@tmoviles.com.ar` |
| **DB Password** | Supabase Postgres: `NuestroClub2026!` | Conexión pooler puerto `6543` |

---

### 5. Comandos Habituales de Trabajo

```bash
# Desarrollo local
cd /d D:\000_SaaS\clubmanager
npm run dev         # Servidor local (Turbopack) en http://localhost:3000
npm run typecheck   # tsc --noEmit (debe mantenerse en 0 errores)
npm run lint        # eslint

# Base de datos local (PGlite)
npm run db:reset    # Borra, migra y re-siembra la DB demo completa local

# Base de datos producción (Supabase)
$env:DATABASE_URL="postgresql://postgres.wnqdybprpkojtszdriuv:NuestroClub2026!@aws-0-us-east-2.pooler.supabase.com:6543/postgres"
npx drizzle-kit push  # Empuja cambios de schema a Supabase
npm run db:seed       # Siembra datos iniciales en Supabase
```

---

### 6. Módulos Implementados y Características Clave

#### A. Landing Page Institucional Centenaria (`/`)
- Portada pública institucional para el **Centenario (1926 - 2026)** de Estudiantes de Mercedes.
- Nuevo escudo oficial de básquetbol en alta resolución circular (`/escudo-estudiantes-basquet-hd.png`).
- Grilla con los **10 Clubes Oficiales de la Liga Regional** con sus escudos.
- Sección de **16 Categorías de Básquetbol Activas** (Escuelita hasta Primera).
- Próximos encuentros con escudos enfrentados y condición Local/Visitante.
- Historia y pilares formativos centenarios.
- Sede oficial en **Calle 33 N° 334** con botón interactivo de **Google Maps**.
- Enlaces directos a Secretaría por WhatsApp y a Nuestro Club.

#### B. Liga Regional de Básquetbol (10 Clubes Validados)
`src/lib/venues.ts` registra los 10 clubes oficiales con nombres, escudos en `public/escudos/` y navegación GPS:
1. **Club Atlético Estudiantes** (`/escudo-estudiantes-basquet-hd.png` - Calle 33 N° 334, Mercedes) [Anfitrión]
2. **Ateneo de la Juventud** (`/escudos/ateneo.png` - Calle 11 N° 750, Mercedes)
3. **Club Mercedes** (`/escudos/club-mercedes.png` - Av. 29 N° 720, Mercedes)
4. **Club San Carlos** (`/escudos/san-carlos.png` - Ruta 8 y Belgrano, Capitán Sarmiento)
5. **Club Tempestad** (`/escudos/tempestad.png` - Lavalle 450, San Antonio de Areco)
6. **Club Unión Carmeña** (`/escudos/union-carmena.png` - Sarmiento y Rivadavia, Carmen de Areco)
7. **Club Social y Deportivo Costa Brava** (`/escudos/costa-brava.png` - Av. 25 de Mayo 650, Suipacha)
8. **Club Social y Deportivo Coronel Dorrego** (`/escudos/dorrego.png` - Calle 22 N° 550, Navarro)
9. **Club Sarmiento** (`/escudos/sarmiento.png` - Mitre y Alem, Rawson / Chacabuco)
10. **Club Náutico El Timón** (`/escudos/timon.png` - Av. Flandes y Río Luján, Jáuregui, Luján)

#### C. Separación Estricta de Roles (RBAC) y Privacidad Pedagógica
- **Entrenador (`coach`):**
  - **Cero información financiera:** Sin pestañas de *Cuotas*, *Pagos*, *Familias* ni *Reportes*.
  - En `/app` tiene un **Dashboard Deportivo**: *Jugadores en tu plantel*, *Asistencias*, *Partidos y Fixture*, *Próximos eventos*.
  - En `/app/jugadores` no ve la columna *Deuda* ni enlaces a fichas de familias.
  - En la ficha individual del jugador se oculta la tarjeta de deuda y la tabla de cuotas.
- **Familia (`guardian`):**
  - Confinada al **Portal Familiar (`/app/portal`)**: saldo exclusivo de sus hijos, botón Mercado Pago, carnets QR y calendario de sus categorías.
- **Admin del Club (`club_admin`):**
  - Acceso total a tesorería, cobro en caja, recibos oficiales, padrones, reportes y comunicados.
- **Superadmin (`platform_admin`):**
  - Panel multi-tenant en `/admin`.

#### D. Apto Médico (EMDAP) y Carnet Digital Independiente de Cuotas
- Carnet Digital en `/app/jugadores/[id]/carnet` y verificación pública en `/verificar/jugador/[id]`.
- **Desvinculación deportiva de deudas:** Se eliminó `"Situación de Cuota"` del carnet. El estado de habilitación para jugar (`✓ HABILITADO`) depende exclusivamente del Apto Médico y de estar activo en el padrón, evitando exponer a chicos o familias en cancha.
- Los certificados médicos con aviso próximo a vencer se mantienen legalmente habilitados hasta la fecha de caducidad.

#### E. Partidos, Fixture y Tanteador Final
- `/app/partidos` — Listado con escudos de ambos equipos enfrentados, resultado final, localía y métricas.
- `/app/partidos/nuevo` — Selector visual con los 10 clubes de la liga para autocompletar cancha y GPS.
- `/app/partidos/importar` — Importador masivo de fixture mediante CSV (`/api/plantilla-fixture`).
- `/app/partidos/[id]` — Detalle: tanteador final (`MatchScoreboard`), mapa GPS (`VenueMapCard`), convocatoria del plantel (WhatsApp pre-armado) y botón de suspensión/reactivación.
- `/app/partidos/[id]/planilla` — Planilla oficial A4 imprimible para la mesa de control de la liga.

#### F. Asistencias en Cancha (Mobile-First)
- `/app/asistencias` — Hub con métricas de presentismo y botón `⚡ Iniciar Entrenamiento Ahora`.
- `/app/asistencias/[id]` — Planilla táctil con semáforo EMDAP en vivo y 4 estados (`Presente`, `Tarde`, `Ausente`, `Justificado`).

#### G. Tesorería, Recibos y Refinanciación
- `/app/cuotas` — Facturación, cobros, morosidad y alertas +90 días.
- `/app/pagos/nuevo` — Cobro en caja con imputación automática a cuotas más viejas.
- `/app/pagos/[id]/recibo` — Recibo oficial A4 numerado con QR y sello.
- `/app/cuotas/refinanciar` y `/app/cuotas/convenio` — Simulador de convenios y documento oficial con firmas.
- `/checkout/demo` — Simulador de pago con Mercado Pago.

#### H. Comunicaciones por WhatsApp
- `/app/comunicaciones` — Avisos institucionales con segmentación por audiencia y links prearmados `wa.me`.

#### I. Giras y Viajes Deportivos
- `/app/viajes` y `/app/viajes/[id]` — Hojas de ruta de viajes a torneos, control de butacas y autorizaciones parentales.

#### J. Reportes Ejecutivos para Comisión Directiva
- `/app/reportes` — Tablero directivo con balance de cobranza, morosidad, récord deportivo y auditoría médica EMDAP, exportables a CSV.

#### K. Manual de Usuario Entregable (`Manual-Nuestro-Club.html`)
- Archivo autocontenido diseñado para impresión profesional o conversión a PDF vía `Ctrl + P`.
- Cubre 15 secciones detalladas con diagramas, tablas de permisos, pasos guiados y preguntas frecuentes.
- Sirve tanto como manual entregable a clientes directivos como base de conocimiento para futuros agentes o chatbots de soporte.

---

### 7. Pendientes para Siguientes Versiones

1. **Tabla de Posiciones de la Liga de Básquetbol:**
   - Vista en `/app/partidos/posiciones` con la tabla oficial de los 10 clubes (PJ, PG, PP, Puntos, PF, PC, Diferencia).
2. **Estadísticas Individuales de Jugador por Partido:**
   - Carga de puntos individuales (goleadores), faltas (con alerta a las 5 faltas) y elección de MVP.
3. **Dominio Propio:**
   - Delegar `nuestroclub.com.ar` desde Nic.ar a los DNS de Netlify.

---

### 8. Convenciones de Trabajo

- **Dirección oficial única:** `Calle 33 N° 334, Mercedes, Buenos Aires` (Sede Histórica de C.A. Estudiantes).
- **Config Next.js:** Mantener siempre **`next.config.mjs`** (no renombrar a `.ts`).
- **Consultas Multi-tenant:** Siempre utilizar `ctx.club.id` en las queries mediante `getTenant()`.
- **TypeScript:** Validar siempre con `npm run typecheck` antes de finalizar tareas (debe mantenerse en 0 errores).
