# ReMatch — Casos de Uso v2.2

> Documento generado en etapa de Planning — Fase 0  
> Última actualización: Mayo 2026  
> Clasificación: Confidencial  
> Versión: 2.2 — Agrega Schedule Manual/Migración (v2.1) + Reputación/No-Show/Cuenta (v2.2)

---

## Actores del sistema

| Actor | Descripción |
|---|---|
| **Jugador registrado** | Usuario con cuenta en la app. Puede reservar, unirse a crews y declararse jugador extra |
| **Organizador** | Jugador con rol de gestión sobre un crew. Puede crear reservas, cargar stats y administrar el equipo |
| **Miembro** | Jugador que pertenece a uno o más crews con rol fijo |
| **Suplente** | Jugador con rol secundario en un crew. Convocable cuando hay cupos libres |
| **Jugador casual** | Usuario logueado sin pertenencia a crew |
| **Guest / Anónimo** | Visitante sin login. Solo puede reservar por web o usar el balanceador público |
| **Observador externo** | Persona ajena al crew habilitada por el organizador para cargar stats con código de turno |
| **Club Admin** | Usuario que gestiona un complejo desde el backoffice |
| **Supervisor** | Usuario del complejo con permisos limitados, asignado por el admin |
| **GhostPlayer** | Jugador cargado por el organizador sin cuenta propia. Se activa al instalarse la app |
| **Sistema** | ReMatch — acciones automáticas y jobs programados |
| **TaloPay** | Pasarela de pagos vía transferencia |
| **WhatsApp Business API** | Canal de notificaciones y bot conversacional |

---

## Índice de módulos

1. [Mobile — App Jugador](#1-mobile--app-jugador)
2. [Módulo Crew](#2-módulo-crew)
3. [Balanceador de Equipos](#3-balanceador-de-equipos)
4. [Captura de Stats Post-Partido](#4-captura-de-stats-post-partido)
5. [Tabla, Perfil y Compartición](#5-tabla-perfil-y-compartición)
6. [Cierre de Temporada](#6-cierre-de-temporada)
7. [CU Transversales](#7-cu-transversales)
8. [Web / PWA — Canal Anónimo](#8-web--pwa--canal-anónimo)
9. [WhatsApp Bot](#9-whatsapp-bot)
10. [Backoffice — Panel Complejo](#10-backoffice--panel-complejo)
11. [Pendientes MVP2](#11-pendientes-mvp2)
12. [Schedule Manual y Migración](#12-schedule-manual-y-migración)
13. [Reputación, No-Show y Cuenta](#13-reputación-no-show-y-cuenta)

---

## 1. Mobile — App Jugador

---

### CU01 — Registro y Login

**Actor:** Jugador

**Flujo principal:**
1. Usuario ingresa mail y contraseña
2. Usuario ingresa nombre, apellido, sexo (M/F/NC), edad
3. Sistema envía mail de verificación
4. Usuario verifica → acceso habilitado

**Login:**
- Mail + contraseña
- FaceID / TouchID como método preferido post-registro
- Fallback a mail + contraseña si biometría falla
- Social login: Google
- Recuperación de contraseña vía link por mail

**Borrado de cuenta:**
- Disponible desde perfil
- Obligatorio por Ley 25.326 de protección de datos personales Argentina

---

### CU02 — Onboarding del Jugador

**Actor:** Jugador recién registrado

**Flujo principal:**
1. Usuario completa perfil: nombre, apellido, sexo (M/F/NC), edad, deporte favorito, localización habitual
2. Avatar → desplegable de íconos con colores del fútbol argentino (sin nombres reales)
3. **Sistema pregunta a TODOS los usuarios sus días y horarios preferidos para jugar** (por deporte) → se guarda como disponibilidad declarada (alimenta las alertas de turnos liberados, CU06)
4. Sistema pide permiso para **notificar turnos que se liberen cerca de su ubicación** en esos días/horarios → activa `notify_freed_slots` (opt-in)
5. Sistema consulta: ¿Te interesaría que te convoquen como jugador extra si falta uno?

**Escenario SÍ (quiere ser jugador extra):**
- Se marca el flag de jugador extra (`wants_extra_player`)
- Usuario selecciona niveles de convocatoria (múltiple): Tranqui / Amateur / Por la Coca / Me da igual
- **La disponibilidad ya recopilada (paso 3) se reutiliza** tanto para las alertas de turnos liberados como para el pool de jugadores extra (CU08) — no se vuelve a pedir
- Usuario acepta notificaciones push (o WhatsApp como fallback)

**Escenario NO (no quiere ser extra):**
- La disponibilidad declarada (paso 3) y el permiso de alertas (paso 4) **igual se conservan** — sirven para avisarle de turnos liberados cerca suyo si alguien cancela
- No se lo incluye en el pool de jugadores extra
- La preferencia de extra es modificable desde el perfil en cualquier momento

> **Por qué este diseño (CU06 v2.7):** al recopilar disponibilidad + ubicación + permiso en el onboarding, las alertas de turnos liberados se resuelven cruzando datos ya guardados, en vez de hacer una consulta en tiempo real contra toda la grilla cada vez que se libera un turno. El jugador solo ve turnos realmente disponibles al momento de reservar. Más simple, más escalable.

**Popup recurrente:**
- Si el usuario ignora la consulta de jugador extra → popup semanal randomizado hasta obtener respuesta definitiva
- La disponibilidad declarada es **editable** desde el perfil cuando quiera

**Lógica de home personalizada:**
```
Usuario abre la app
        ↓
Deporte favorito declarado → filtro automático
        ↓
¿Tiene complejos favoritos?
  ├── SÍ → Muestra disponibilidad de favoritos para su deporte
  └── NO → Muestra complejos cercanos para su deporte
```

---

### CU03 — Reserva Exitosa (Mobile)

**Actor:** Jugador registrado

**Precondición:** Usuario logueado

**Flujo principal:**
1. Home muestra opciones pre-filtradas por deporte favorito y ubicación
2. Usuario selecciona categoría (deporte)
3. Usuario selecciona subcategoría (ej: Fútbol 5)
4. Usuario recibe complejos según ubicación actual o configurada manualmente
5. Usuario selecciona complejo
6. Usuario selecciona cancha, subcategoría y horario dentro del complejo
7. Sistema bloquea el turno por **8 minutos**
8. Usuario ve preview de la reserva
9. Usuario confirma reserva
10. Sistema muestra las opciones de pago según lo que configuró el complejo:
    - **Modalidad** (seña / total con descuento por pago anticipado, si el complejo lo habilitó)
    - **Proveedor de pago** (si el complejo activó más de uno): el jugador elige TaloPay (transferencia) o Mercado Pago (tarjeta). Si TaloPay tiene **descuento por transferencia** configurado, se muestra el ahorro (ej: "Pagá con TaloPay y ahorrá 5%")
11. Usuario elige modalidad + proveedor y ve el importe final
12. Sistema redirige al flujo del proveedor elegido (transferencia TaloPay o checkout MP)
13. Usuario completa el pago en el proveedor
14. El proveedor confirma vía webhook
15. Usuario es redirigido a la app con confirmación
16. Usuario recibe notificación por **mail + WhatsApp**

**Reglas:**
- Turno bloqueado 8 minutos durante el proceso de pago
- Si el usuario no finaliza en 8 minutos → turno liberado automáticamente
- El **% de seña, el descuento por pago anticipado, los proveedores activos, el descuento por TaloPay y la política de reembolso** los define el complejo (CU56)
- Si el complejo solo activó un proveedor, el paso de elección de proveedor se omite
- El **descuento por TaloPay lo absorbe el complejo** — es su decisión empujar al medio más barato (transferencia, sin comisión de tarjeta)
- Si el complejo no habilitó el pago anticipado con descuento, solo se ofrece la seña

---

### CU04 — Modificación de Reserva

**Actor:** Jugador registrado

**Flujo principal:**
1. Usuario selecciona reserva activa desde la app
2. Usuario solicita modificación
3. Usuario selecciona nuevo turno disponible (cancha y/o horario dentro del mismo complejo)
4. Sistema advierte penalización aplicable según regla del complejo
5. Usuario confirma modificación
6. Sistema procesa el cambio
7. Usuario notificado por **push + WhatsApp**

**Estructura de penalización económica:**

| Situación | Penalización |
|---|---|
| Modificación con tiempo suficiente | 25% de la reserva |
| Modificación con poco tiempo | 50% de la reserva |
| Modificación no permitida | 100% — pérdida de seña |

**Reglas:**
- Solo se puede modificar dentro del mismo complejo
- No se puede cambiar de complejo → implica cancelar y reservar de nuevo
- El turno original permanece bloqueado durante el proceso de modificación
- El complejo configura sus propias reglas de cuándo aplica cada porcentaje
- Límite de modificaciones configurable por complejo → al alcanzarlo se pierde la reserva
- Notificación: push + WhatsApp

---

### CU05 — Anulación de Reserva

**Actor:** Jugador registrado / Guest

**Flujo principal:**
1. Usuario selecciona reserva activa
2. App muestra penalidad aplicable según regla del complejo
3. App solicita confirmación explícita
4. Usuario confirma anulación
5. TaloPay ejecuta devolución automática e inmediata según penalidad

**Escenario alternativo:**
- Si el tiempo remanente no permite la baja → opción de anular bloqueada/deshabilitada

**Canales de cancelación:**

| Canal | Registrado | Guest |
|---|---|---|
| App | ✅ | ❌ |
| Link en mail | ✅ | ✅ |

**Política de cancelación — sets configurables por complejo:**
- Sin devolución
- Devolución inteligente (escala de días):

| Días antes de la reserva | Devolución |
|---|---|
| 5+ días | 100% |
| 4 días | 75% |
| 3 días | 50% |
| 2 días | 25% |
| 1 día | 0% |
| 0 días | Cancelación bloqueada |

**Notificaciones:**

| Usuario | Canal |
|---|---|
| Registrado | Push + WhatsApp |
| Guest | Mail |

---

### CU05b — Gestión de Reserva Web (ABM → app)

**Actor:** Cliente web (con o sin cuenta)

**Contexto:** La web es un canal de **reserva**, no de gestión. Para simplificar la operación y evitar mecanismos de autorización complejos, cualquier **modificación** de un turno reservado por web se hace **desde la app**. Cancelar tiene una vía simple aparte (link del mail para guests). Esto elimina la gestión manual cliente-complejo y los códigos de control.

**Precondición:** Reserva web confirmada y pagada.

**Flujo principal:**

```
Cliente reservó por web y quiere gestionar su turno
        ↓
¿Qué quiere hacer?
  ├── MODIFICAR (cambiar horario/cancha)
  │     → Debe bajar la app y registrarse
  │     → La reserva se vincula a su cuenta (matcheo por mail/teléfono)
  │     → Gestiona la modificación por app (CU04)
  │
  └── CANCELAR
        ├── Guest (sin cuenta) → usa el LINK DE CANCELACIÓN del mail (CU49),
        │     se aplica la política de reembolso del complejo
        └── Registrado → cancela desde la app (CU05)
```

**Reglas:**

- **Modificación de reserva web → exclusivamente por app.** No hay modificación web ni gestión manual por código de control.
- **Cancelación:** el guest la hace con el link único del mail (estándar, sin fricción); el registrado, por la app. En ambos casos aplica la política de reembolso del complejo.
- Al bajar la app y registrarse, la reserva web previa se vincula a la cuenta por matcheo de mail/teléfono.
- Las acciones que **origina el complejo** sobre un turno web (mover/bajar) no se rigen por este CU — siguen CU73/CU74 (el complejo avisa por mail/WhatsApp y resuelve, o baja forzada por mantenimiento con devolución 100%).

**Postcondiciones:** Modificación gestionada por app (cliente registrado), o cancelación ejecutada por link/app con la política de reembolso correspondiente.

---

### CU06 — Alertas de Turnos Liberados (por disponibilidad declarada)

**Actor:** Jugador registrado, Sistema

**Contexto:** En vez de pedirle al jugador que marque turno por turno (wishlist), ReMatch usa la **disponibilidad declarada en el onboarding** (CU02): días, horarios y deporte preferidos + ubicación + permiso de notificación. Cuando un turno se libera y matchea con esa disponibilidad, el sistema avisa. Esto evita consultas en tiempo real contra toda la grilla y reocupa turnos de forma targeteada.

**Flujo principal:**
1. En el onboarding (CU02), el usuario declara sus días/horarios preferidos por deporte y, si da permiso, se activa `notify_freed_slots`
2. Un turno se libera (cancelación CU05, modificación, o no-pago)
3. El sistema cruza el turno liberado contra:
   - La **disponibilidad declarada** del usuario (día + horario + deporte)
   - Su **ubicación** y el **radio de cercanía** configurado (`freed_slots_radius_km`)
   - Que tenga `notify_freed_slots = TRUE`
4. Si matchea **y el usuario no recibió alerta hoy** → push: "Se liberó una cancha el [día] a las [hora] cerca tuyo"
5. El usuario entra a la app y reserva — **gana quien llega primero** (lock de 8 min)
6. El jugador solo ve turnos realmente disponibles al momento de reservar (no hay grilla de turnos "fantasma")

**Rate-limit:**
- **Máximo 1 alerta de turno liberado por usuario por día** (evita el spam de notificaciones que llevaría a desactivar los avisos)
- Criterio cuando hay varios matches el mismo día: **gana el primer matcheo** (refinable a "mejor match" con score a futuro)

**Reglas:**
- La disponibilidad se declara en el onboarding y es **editable** después desde el perfil
- El aviso es **opt-in explícito**: si el usuario no dio permiso, no recibe nada
- Aplica a usuarios registrados con push habilitado y ubicación cargada
- Reemplaza la wishlist por turno (más escalable: no acumula filas por reserva ni requiere limpieza)
- Los jugadores marcados como **extra** reusan esta misma disponibilidad para el pool de convocatorias (CU07/CU08)

**Postcondiciones:** Turnos liberados se reocupan notificando solo a quienes matchean, sin saturar a nadie.

---

### CU07 — Declararse Jugador Extra

**Actor:** Jugador registrado

**Flujo principal:**
1. Durante onboarding o desde perfil el usuario activa la función
2. Usuario declara preferencias:
   - Deporte/s
   - Complejo/s específicos o zona geográfica
   - Días y rangos horarios disponibles
   - Nivel/es de juego aceptados: Tranqui / Amateur / Por la Coca (múltiple)
3. Preferencias guardadas en perfil
4. Función On/Off desde perfil en cualquier momento

**Notificaciones:**
- Push como canal principal
- WhatsApp como fallback si no acepta push

**Popup recurrente:**
- Si ignora → una vez por semana de forma randomizada
- Si dice NO → no vuelve a aparecer nunca

---

### CU08 — Llamar Jugador Extra

**Actor:** Organizador de reserva

**Flujo principal:**
1. Organizador solicita N jugadores extras desde su reserva activa
2. Sistema filtra candidatos por: complejo preferido + horario compatible + nivel coincidente
3. Push a todos los candidatos que cumplan requisitos
4. Jugador extra decide postularse o ignorar
5. Organizador ve pool de postulantes en orden aleatorio
6. Organizador admite al jugador elegido
7. Se abre ventana de chat entre organizador y jugador admitido
8. Jugador admitido recibe push con datos del partido

**Reglas:**
- Ventana de solicitud: desde la reserva hasta **1 hora antes** del partido
- El organizador solo puede admitir, no rechazar explícitamente
- Si un jugador propio se suma a último momento → organizador puede cancelar la búsqueda
- Chat se elimina automáticamente al final del día del partido
- El costo del jugador extra es absorbido por el organizador

---

### CU08b — Reporte y Strikes del Jugador Extra

**Actor:** Organizador, Jugador extra, Sistema, ReMatch (revisión)

**Contexto:** La figura del jugador extra es vulnerable: el organizador lo convoca, absorbe su costo y cuenta con él. Si el extra es aceptado y no se presenta, o se comporta de manera indebida, el organizador puede reportarlo. Esto protege la confianza en el sistema de convocatorias.

**Dos tipos de reporte, tratados distinto:**

| Tipo | Naturaleza | Tratamiento |
|---|---|---|
| **No-show** (aceptado, no apareció) | Objetivo (hecho verificable) | Strike **automático** |
| **Mal comportamiento** | Subjetivo (criterio del organizador) | **Reporte** que revisa ReMatch antes de aplicar consecuencia |

**Flujo — no-show del extra:**

1. El extra se postuló, fue admitido y no se presentó al partido
2. El organizador lo marca como "no se presentó" (post-partido)
3. Sistema registra un **strike automático** al jugador extra (objetivo, no requiere revisión)
4. En el primer strike, el jugador extra recibe una advertencia

**Flujo — mal comportamiento:**

1. El organizador reporta al extra por comportamiento indebido, con descripción
2. El reporte entra en una **cola de revisión de ReMatch** en estado "pendiente"
3. Un admin de ReMatch evalúa el reporte y decide si corresponde sumar un strike o desestimarlo
4. El mal comportamiento **no suma strike automático** — siempre pasa por revisión humana

**Penalización por acumulación:**

```
3 strikes en una ventana de 3 meses
        ↓
El jugador NO puede ser convocado como jugador extra
durante 6 meses desde el tercer strike
```

**Reglas:**

- La ventana de conteo es de **3 meses móviles**; al llegar a 3 strikes, bloqueo de 6 meses como extra
- El bloqueo es **solo del rol de jugador extra** — no afecta sus reservas, su crew ni el resto de su cuenta (sistema independiente del de strikes de reserva, CU66b)
- El no-show como extra suma strike automático; el mal comportamiento siempre pasa por revisión de ReMatch
- Este sistema de strikes es **paralelo y separado** del de no-show en reservas propias (CU66b): distinta ventana (3 vs 6 meses), distinto disparador, distinto castigo, distinto alcance (global como extra vs por complejo)

**Postcondiciones:** Strike registrado (automático o tras revisión), advertencia en el primero, bloqueo del rol de extra por 6 meses al tercero.

---

### CU09 — Sistema Habituè (Jugador)

**Actor:** Jugador registrado

**Flujo principal:**
1. Usuario solicita petición de habituè para complejo + deporte + cancha + horario
2. Usuario elige set de duración: 1 mes / 3 meses / 6 meses
3. Complejo recibe petición y tiene **48 horas** para responder
4. Complejo ofrece descuento (5% / 10% / 15% / 20%)
5. Usuario acepta oferta
6. Sistema activa reserva permanente bloqueando el turno en el calendario

**Descuento progresivo (set 6 meses):**

| Mes | Descuento |
|---|---|
| 1-2 | 5% |
| 3-4 | 10% |
| 5-6 | 15% |

- Usuario recibe push cuando su descuento aumenta de escalón

**Pago:**
- Manual por parte del organizador
- Fecha límite definida por el complejo
- Push + WhatsApp reminder antes de la fecha límite

**Período de gracia por no pago:**
```
Fecha límite de pago
        ↓
¿Pagó?
  ├── SÍ → Turno confirmado
  └── NO → 24hs de gracia sin cargo
                ↓
          ¿Regularizó?
            ├── SÍ → Turno confirmado
            └── NO → Suscripción caída
                      Turno liberado al calendario general
```

---

### CU10 — Cancelación Suscripción Habituè (Jugador)

**Actor:** Jugador registrado

**Flujo principal:**
```
Usuario cancela suscripción
        ↓
¿Ya realizó el pago de la semana?
  ├── SÍ → ¿Desea usar la reserva o solicitar devolución?
  │          ├── Usar reserva → Reserva se consume, suscripción cancela después
  │          └── Devolución → TaloPay devuelve automáticamente
  └── NO → ¿Desea hacer uso de la reserva pendiente?
             ├── SÍ → Reserva se mantiene esa semana, suscripción cancela después
             └── NO → Cancelación inmediata sin cargo
```

**Reglas:**
- Sin penalización económica por cancelación anticipada del set
- Complejo notificado por push + mail

---

### CU11 — Armado de Equipos (Calculadora)

**Actor:** Jugador registrado / Guest

**Flujo principal:**
1. Usuario accede a la sección de armado de equipos
2. Selecciona deporte
3. Indica cantidad de jugadores por equipo
4. Ingresa nombres manualmente
5. Sistema divide equipos de forma aleatoria
6. Opción de shuffle para rerandomizar las veces que quiera

**Reglas:**
- Feature libre, sin relación con reservas activas
- No se persiste ningún dato — todo vive en memoria durante la sesión
- Disponible sin login

---

### CU12 — Marcar Complejo como Favorito

**Actor:** Jugador registrado

**Flujo principal:**
1. Usuario marca un complejo como favorito
2. Complejo aparece primero en home al buscar reserva

**Secciones en home:**
```
HOME
├── ⭐ Favoritos (sin límite)
└── 🕐 Recientes (últimas 5 reservas realizadas)
```

**Reglas:**
- Sin límite de favoritos
- Exclusivo de usuarios registrados

---

### CU13 — Historial de Reservas

**Actor:** Jugador registrado

**Pestaña Reservas muestra:**
```
├── Vigentes (próximas)
├── Pasadas (historial)
└── Botón CTA → "Reservar cancha"
```

**Detalle de reserva incluye:**
- Complejo, cancha, deporte, fecha y horario
- Importe pagado
- Estado (confirmada / cancelada / modificada)
- Código de reserva
- Datos del complejo (dirección, teléfono)
- Opción de screenshot de la pantalla de detalle

---

### CU14 — Búsqueda y Filtros

**Actor:** Jugador registrado / Guest

**Modo rápido desde home:**
```
¿Qué querés jugar? → Deporte
¿Cuándo?          → Fecha
¿Dónde?           → Ubicación actual o manual
```

**Filtros avanzados:**

| Filtro | Opciones |
|---|---|
| Deporte | Fútbol 5 / 7 / 11, Pádel… |
| Fecha y horario | Selector |
| Zona / distancia | Hasta X km |
| Tipo de cancha | Techada / descubierta |
| Superficie | Sintético / semi / natural |
| Precio | Rango min-max |
| Servicios | Estacionamiento, vestuarios, bar, parrilla |
| Disponibilidad inmediata | Solo turnos libres ahora |
| Política de cancelación | Solo con cancelación flexible (decisión 3.10) |

**Ordenamiento:** distancia (default) / precio / disponibilidad

> **Badge visible en cada complejo:** los complejos con `cancellation_policy = smart_refund` muestran un badge **"Cancelación flexible"** en la card del listado y en la ficha. Los de `no_refund` muestran un aviso menos atractivo: *"Política: sin devoluciones"*. La presión del mercado empuja a los complejos hacia el estándar sano sin que ReMatch los obligue (decisión 3.10).

---

### CU15 — Mapa Interactivo

**Actor:** Jugador registrado / Guest

**Flujo principal:**
1. Usuario alterna a vista mapa desde búsqueda
2. Mapa muestra pin por complejo disponible
3. Usuario toca pin → card con nombre, deporte, precio desde X y disponibilidad
4. Botón directo para iniciar reserva desde el pin

---

### CU16 — Compartir Reserva

**Actor:** Jugador registrado

**Opciones:**
- WhatsApp → link directo con detalle del turno
- Copiar link → para pegar en cualquier canal

**Link compartido muestra:**
- Complejo, cancha, deporte, fecha y hora
- Visible sin necesidad de tener la app instalada

---

### CU17 — Bandeja de Notificaciones

**Actor:** Jugador registrado

**Tipos de notificaciones:**

| Tipo | Canal | Desactivable |
|---|---|---|
| Confirmación de reserva | Push + Mail | ❌ |
| Modificación de reserva | Push + WhatsApp | ❌ |
| Cancelación de reserva | Push + WhatsApp | ❌ |
| Recordatorio pago habituè | Push + WhatsApp | ✅ |
| Turno liberado cerca tuyo | Push | ✅ |
| Jugador extra solicitado | Push | ✅ |
| Jugador extra admitido | Push | ✅ |
| Stats del partido cargadas | Push | ✅ |
| Disputa de stats | Push | ✅ |
| Cierre de temporada | Push | ✅ |

**Reglas:**
- Notificaciones transaccionales no desactivables
- Historial se elimina automáticamente a los 30 días
- Badge se limpia al abrir la bandeja

---

## 2. Módulo Crew

---

### CU18 — Creación de Crew

**Actor:** Organizador (cualquier jugador que crea su primer crew)

**Flujo principal:**
1. Usuario accede a "Crear crew"
2. Completa identidad: nombre, deporte, día habitual (opcional), complejo habitual (opcional), foto (opcional)
3. Configura reglas: cantidad esperada de jugadores, stats de color habilitadas
4. Sistema crea el crew y asigna rol de organizador al creador

**Postcondiciones:** Crew creado con un único miembro (el organizador)

---

### CU19 — Invitación de Miembros al Crew

**Actor:** Organizador

**Flujo principal:**
1. Organizador accede al crew
2. Selecciona "Sumar jugadores"
3. Elige método: importar contactos / ingresar manual (nombre + teléfono) / compartir link
4. Para cada jugador define rol (miembro fijo o suplente) y posición preferida (opcional)
5. Sistema envía invitación vía WhatsApp/SMS a cada teléfono
6. Sistema crea entradas de **GhostPlayer** para los que no tienen la app

**Postcondiciones:** Miembros invitados, GhostPlayers creados para no-usuarios

---

### CU20 — Aceptación de Invitación a Crew

**Actor:** Miembro nuevo (con o sin app)

**Flujo principal:**
1. Usuario recibe link vía WhatsApp/SMS
2. Abre el link
3. Si tiene la app instalada → se abre directamente la pantalla del crew
4. Si no tiene la app → landing web pública con info del crew + CTA para instalar
5. Usuario instala app y se registra
6. Sistema vincula registro con GhostPlayer existente por matching de número de teléfono

**Postcondiciones:** Usuario activo en el crew con su historial vinculado

---

### CU21 — Salida de Crew

**Actor:** Miembro, Suplente, Organizador

**Flujo principal:**
1. Usuario accede al crew
2. Selecciona "Salir del crew"
3. Sistema confirma acción
4. Sistema retiene historial de stats pasadas (no se borran) pero remueve del roster activo

**Escenario — sale el organizador (o borra su cuenta):**

```
El organizador sale del crew
        ↓
¿Quedan otros miembros activos en el roster?
  ├── SÍ → El rol de organizador se transfiere automáticamente a un miembro activo
  │         elegido al azar. El nuevo organizador es notificado.
  └── NO → El organizador era el único integrante → el crew se disuelve
            (soft delete). El historial se preserva por si algún ex-miembro
            o GhostPlayer lo necesita más adelante.
```

**Reglas:**

- Un crew **nunca queda sin organizador** — siempre hay transferencia o disolución
- La transferencia es **aleatoria entre miembros activos** (no entre suplentes ni GhostPlayers); si solo hay suplentes activos, se transfiere a un suplente
- El miembro que recibe el rol es notificado por push: "Ahora sos el organizador de [crew]"
- El borrado de cuenta del organizador dispara el mismo flujo antes de eliminar la cuenta
- La disolución es soft delete: el crew desaparece del roster activo de todos pero su historial de partidos y stats queda accesible

**Postcondiciones:** Usuario fuera del roster. Si era organizador: rol transferido o crew disuelto. Historial siempre preservado.

---

### CU22 — Edición del Crew

**Actor:** Organizador

**Flujo principal:**
1. Organizador accede a configuración del crew
2. Modifica datos (nombre, foto, reglas, stats de color habilitadas)
3. Sistema guarda cambios

---

### CU23 — Búsqueda de Suplentes para Completar Cupos

**Actor:** Organizador

**Flujo MVP1 — solo entre suplentes del crew:**
1. Organizador activa manualmente "Buscar cupo" para un partido próximo
2. Sistema notifica a suplentes del crew
3. Suplentes interesados confirman disponibilidad
4. Organizador acepta o rechaza a cada suplente

**Nota:** En Fase 3 se abre a pool público de jugadores extra (ver CU08)

---

## 3. Balanceador de Equipos

---

### CU24 — Balanceador Anónimo (Web Pública)

**Actor:** Usuario anónimo / Guest

**Flujo principal:**
1. Usuario abre la web del balanceador
2. Carga nombres de jugadores manualmente
3. Opcionalmente asigna nivel (1-5) a cada jugador
4. Selecciona modo: shuffle random o balanceado por nivel
5. Sistema genera dos equipos
6. Usuario puede rebalancear, fijar pares o separar pares
7. Usuario descarga/comparte imagen del armado por WhatsApp

**Reglas:**
- Sin persistencia en base de datos
- No requiere registro — funnel de adquisición

---

### CU25 — Balanceador Logueado sin Crew

**Actor:** Jugador casual logueado

**Flujo principal:**
1. Usuario accede al balanceador desde la app
2. Carga nombres manualmente (sistema sugiere nombres recientes)
3. Resto del flujo igual a CU24
4. Opcionalmente guarda el armado en historial personal

---

### CU26 — Balanceador con Crew

**Actor:** Organizador, Miembro

**Flujo principal:**
1. Usuario accede al crew el día del partido
2. Toca "Armar equipos"
3. Sistema muestra roster del crew
4. Usuario tilda quién vino esa noche
5. Sistema arma equipos usando stats históricas para balancear por nivel
6. Usuario puede rebalancear, fijar pares, separar pares o modificar manualmente
7. Sistema registra los equipos del día vinculados al partido

**Escenario alternativo:**
- Jugadores sin stats históricas → sistema marca como "nivel desconocido" → organizador asigna nivel inicial manual

**Postcondiciones:** Equipos del día registrados, listos para captura de stats post-partido

---

## 4. Captura de Stats Post-Partido

---

### CU27 — Notificación Post-Partido

**Actor:** Sistema, Organizador

**Flujo principal:**
1. Sistema detecta fin de slot + margen de gracia de 30 minutos
2. Sistema envía push al organizador: "¿Cómo salió el partido?"
3. Organizador toca la push
4. Sistema muestra dos opciones: **"Anotar"** o **"No se jugó"**

---

### CU28 — Marcar Partido como No Jugado

**Actor:** Organizador

**Flujo principal:**
1. Organizador selecciona "No se jugó"
2. Sistema cierra el flujo sin registrar nada

**Postcondiciones:** Partido no registrado, no impacta historial del crew

---

### CU29 — Carga de Estadísticas del Partido

**Actor:** Organizador

**Flujo principal:**
1. Sistema muestra pantalla de resultado: marcador final por equipo
2. Organizador carga marcador y avanza
3. Sistema muestra pantalla de goleadores con counter por jugador
4. Organizador asigna goles a cada jugador
5. Sistema valida que la suma coincida con el marcador (validación blanda — permite continuar)
6. Sistema muestra pantalla de **stats de color** (opcional): caños hechos, caños recibidos, patadas, atajadas
7. Organizador carga stats de color o saltea
8. Sistema muestra pantalla de MVP del partido
9. Organizador selecciona MVP
10. Sistema muestra resumen y solicita confirmación
11. Organizador confirma y envía
12. Sistema notifica a participantes para validación (CU30)

**Escenario alternativo:**
- Organizador saltea stats de color → sistema continúa sin registrarlas

**Postcondiciones:** Stats cargadas en estado "pendiente de validación"

---

### CU30 — Notificación de Validación a Participantes

**Actor:** Sistema, Miembros del partido

**Flujo principal:**
1. Sistema envía push a cada participante del partido
2. Push: "Mauro cargó las stats del partido del jueves. Revisalas."
3. Cada participante abre la app y ve resumen con sus stats destacadas

---

### CU31 — Validación Rápida de Stats

**Actor:** Miembro participante del partido

**Flujo principal:**
1. Miembro ve resumen de stats
2. Selecciona "Todo bien"
3. Sistema registra validación

---

### CU32 — Abstención de Validación

**Actor:** Miembro participante del partido

**Flujo principal:**
1. Miembro ve resumen
2. Selecciona "No vi / no me importa"
3. Sistema registra abstención — no impacta publicación

---

### CU33 — Disputa de Stats

**Actor:** Miembro participante del partido

**Flujo principal:**
1. Miembro ve resumen
2. Selecciona "Algo está mal"
3. Sistema muestra detalle editable
4. Miembro marca qué stat está mal y propone corrección
5. Sistema notifica al organizador: "Pedro dice que él hizo 3 goles, no 2"
6. Stats quedan en estado "en disputa"

---

### CU34 — Respuesta del Organizador a Disputa

**Actor:** Organizador

**Flujo principal:**
1. Organizador recibe push de disputa
2. Ve la corrección propuesta
3. Elige entre:
   - **Aceptar corrección** → stats se actualizan, vuelven a "pendiente de validación"
   - **Rechazar** → mantiene su versión, queda en disputa
   - **Proponer nueva cifra** → contrapropuesta enviada al objetor

**Escenario alternativo:**
- Si propone nueva cifra → el objetor recibe nueva propuesta y puede aceptarla o contraproponer
- Loop de negociación abierto hasta consenso

---

### CU35 — Resolución de Disputa por Consenso

**Actor:** Organizador, Miembro objetor

**Flujo principal:**
1. Una de las partes acepta la propuesta de la otra
2. Sistema cierra disputa
3. Stats actualizadas vuelven a estado "pendiente de validación"

---

### CU36 — Publicación Automática de Stats

**Actor:** Sistema

**Flujo principal:**
1. Pasan 24hs desde la carga sin disputas activas
2. Sistema verifica estado de validaciones:
   - Al menos un validador confirmó → stats publicadas como **"validadas"**
   - Nadie validó ni objetó → stats publicadas como **"no validadas"** (con badge)
3. Sistema actualiza tabla del crew y perfiles individuales

---

### CU37 — Carga de Stats por Anotador Externo (código efímero)

**Actor:** Anotador externo, Organizador, Sistema

**Contexto:** El organizador puede delegar la carga de stats a un tercero (un amigo en la tribuna, alguien que no juega). El mecanismo es un **código efímero de un solo uso**, no un link enviado por mail. Esto es deliberado por seguridad: ReMatch nunca manda a un tercero un mail con un link de acción, porque eso entrena comportamiento vulnerable a phishing y un link interceptado permitiría carga maliciosa.

**Flujo principal:**
1. **10 minutos antes** de que el turno entre en vigencia, el sistema muestra un **popup al organizador**: "¿Querés que alguien anote las stats del partido?"
2. Si acepta → el sistema genera un **código de un solo uso** (4-6 dígitos) visible en la pantalla del organizador
3. El organizador **comparte el código por el canal que quiera** (se lo muestra en persona, se lo dicta por WhatsApp/llamada). ReMatch no envía nada al anotador.
4. El anotador abre la web pública de ReMatch o la app e **ingresa el código**
5. El sistema valida el código y abre el formulario de stats (mismo flujo que CU29)
6. El anotador carga las stats → finaliza
7. El código **se quema** (un solo uso) y las stats quedan en "pendiente de validación"
8. Validación sigue flujo normal (CU30 a CU36)

**Regla anti-phishing (importante):**
- ReMatch **nunca envía un mail con un link de acción** a un tercero que no es usuario
- El sistema **solo genera el código**; el organizador decide cómo y por dónde entregarlo
- El código es **de un solo uso** y caduca → aunque alguien lo intercepte, sirve una vez y por una ventana corta

**Restricciones:**
- Código válido solo durante una ventana acotada (slot + 2 horas después)
- Solo un anotador activo por turno
- El anotador no puede ser miembro del crew que juega
- El código se invalida al completarse la carga o al vencer la ventana

**Postcondiciones:** Stats cargadas por el tercero en estado "pendiente de validación", código consumido, validación normal en marcha.

---

## 5. Tabla, Perfil y Compartición

---

### CU38 — Visualización de Tabla del Crew

**Actor:** Miembro, Organizador, Suplente

**Flujo principal:**
1. Usuario accede al crew
2. Selecciona tab "Tabla"
3. Sistema muestra:
   - Ranking del mes (goleador, asistente, MVP recurrente)
   - Stats de color (rey del caño, rey de la patada, fair play)

---

### CU39 — Visualización de Historial del Crew

**Actor:** Miembro, Organizador, Suplente

**Flujo principal:**
1. Usuario accede al crew
2. Selecciona tab "Historial"
3. Sistema muestra lista de partidos pasados con resultado, fecha y MVP
4. Usuario toca un partido para ver detalle completo

---

### CU40 — Visualización de Miembros del Crew

**Actor:** Miembro, Organizador, Suplente

**Flujo principal:**
1. Usuario accede al crew
2. Selecciona tab "Crew"
3. Sistema muestra lista con foto, posición preferida y stats individuales
4. Usuario toca un miembro para ver su perfil completo

---

### CU41 — Visualización de Perfil Individual

**Actor:** Miembro, Organizador, Suplente

**Pantalla muestra:**
- Foto, nombre, deporte principal
- Crews a los que pertenece
- Stats acumuladas (partidos jugados, goles, asistencias)
- Stats de color
- Historial de partidos

---

### CU42 — Generación Automática de Tarjeta del Partido

**Actor:** Sistema

**Precondición:** Stats del partido publicadas

**Flujo principal:**
1. Sistema toma datos del partido
2. Genera tarjeta visual con: marcador, MVP destacado, top 3 goleadores, dato curioso auto-generado
3. Tarjeta queda disponible en el detalle del partido

---

### CU43 — Compartición de Tarjeta del Partido

**Actor:** Organizador, Miembro

**Flujo principal:**
1. Usuario accede al detalle del partido
2. Selecciona "Compartir"
3. Sistema abre share sheet del sistema operativo
4. Usuario elige destino (WhatsApp, Instagram, etc.)
5. Sistema envía imagen + link a landing pública del partido

---

### CU44 — Visualización Pública de Partido vía Link

**Actor:** No-usuario (sin app)

**Flujo principal:**
1. No-usuario abre link compartido
2. Sistema muestra landing web pública con:
   - Marcador final
   - Goleadores
   - Tabla histórica del crew
   - Nombre destacado si aparece en stats (matching por teléfono si está disponible)
3. CTA: "Bajate ReMatch para ver tu perfil completo"

---

### CU45 — Reclamo de Perfil por Instalación

**Actor:** No-usuario que instala la app (era GhostPlayer)

**Precondición clave:** la herencia de stats depende de que el organizador haya cargado el **número de teléfono** del GhostPlayer al invitarlo (CU19). El teléfono es la única llave de vinculación.

**Flujo principal:**
1. Usuario instala la app
2. Se registra con su número de teléfono
3. Sistema busca un GhostPlayer con ese mismo teléfono
4. **Si hay coincidencia:**
   - Sistema muestra: "Encontramos tu perfil con X partidos jugados. ¿Es tuyo?"
   - Usuario confirma
   - Sistema vincula la cuenta con el GhostPlayer y **hereda todo su historial**: stats individuales, pertenencia a crews, partidos jugados, premios
5. **Si no hay coincidencia** (el organizador nunca cargó su teléfono, o cargó otro):
   - El usuario se registra como cuenta nueva sin historial
   - Las stats que se le hayan cargado quedan huérfanas en el GhostPlayer original (no se pueden reclamar sin la llave del teléfono)

**Reglas:**

- La herencia es **todo o nada** y se ancla exclusivamente al **matcheo por teléfono**
- Si el organizador cargó mal el teléfono o no lo cargó, el historial no se puede vincular — es la razón por la que conviene insistir al organizador para que cargue el teléfono al invitar (CU19)
- Un GhostPlayer solo puede ser reclamado **una vez** — tras el reclamo, deja de ser ghost
- Las stats heredadas son inmutables (no se recalculan): el jugador entra con el historial tal cual quedó

**Postcondiciones:** Si hubo matcheo, cuenta activa con todo el historial vinculado. Si no, cuenta nueva sin historial y stats huérfanas en el ghost.

---

## 6. Cierre de Temporada

---

### CU46 — Cierre Automático de Temporada Mensual

**Actor:** Sistema

**Precondición:** Último día del mes

**Flujo principal:**
1. Sistema cierra temporada del crew
2. Calcula premios:
   - 🥇 Bota de oro — más goles
   - 🧤 Guante de oro — arquero menos goleado (si aplica)
   - 👑 Rey del caño — más caños hechos
   - 🤝 Premio fair play — menos patadas
   - ⭐ MVP del mes
   - 🏆 Mejor partido (por votación o stats)
3. Genera tarjeta visual del resumen mensual
4. Envía notificación a todos los miembros del crew
5. Inicia nueva temporada automáticamente

---

### CU47 — Visualización de Premios Mensuales

**Actor:** Miembro, Organizador, Suplente

**Flujo principal:**
1. Usuario recibe notificación de cierre de temporada
2. Accede al detalle del cierre
3. Sistema muestra tarjeta de premios mensuales
4. Usuario puede compartir la tarjeta (mismo flujo que CU43)

---

## 7. CU Transversales

---

### CU48 — Recordatorio de Carga Pendiente

**Actor:** Sistema, Organizador

**Precondición:** Partido terminado hace 24hs sin decisión (ni "Anotar" ni "No se jugó")

**Flujo principal:**
1. Sistema detecta partido sin cargar
2. Envía push suave al organizador: "¿Te acordás de cargar el partido del jueves? Tenés hasta el lunes."
3. Si pasan 7 días sin acción → sistema marca el partido como "sin registrar"

---

## 8. Web / PWA — Canal Anónimo

---

### CU49 — Reserva Exitosa (Web / Guest)

**Actor:** Usuario anónimo (guest)

**Flujo principal:**
1. Web muestra todas las categorías disponibles
2. Usuario navega sin login
3. Selecciona categoría, subcategoría y complejo
4. Selecciona cancha, subcategoría y horario
5. Ve preview de reserva
6. Sistema solicita: **nombre, mail y teléfono**
7. Sistema bloquea turno por **8 minutos**
8. Sistema indica importe y cuenta TaloPay
9. Usuario realiza transferencia
10. TaloPay confirma vía webhook
11. Usuario redirigido a web con confirmación
12. Usuario recibe confirmación por **mail** (incluye link único de cancelación)

**Cancelación para guest:**
- Link único `rematch.com/cancelar/TOKEN` incluido en el mail
- No requiere login ni intervención manual

---

## 9. WhatsApp Bot

> **Arquitectura — un número por complejo:** cada complejo tiene su propio número de WhatsApp Business (cargado en el onboarding, CU54). No existe un número único de ReMatch para todos. El cliente siempre habla con el número de su complejo. Sobre ese mismo número conviven el **bot** (atención automática por default) y la **atención humana** del complejo, que toma el control mediante handoff (CU53).

---

### CU50 — Alta de Reserva por WhatsApp

**Actor:** Cliente vía WhatsApp

**Flujo principal:**
1. Usuario contacta al complejo por WhatsApp
2. Bot consulta qué desea: Reservar / Modificar / Anular / Consultas
3. Usuario selecciona Reservar
4. Bot pregunta deporte → fecha → horario
5. Bot solicita **nombre y mail** antes del pago
6. Bot asigna primera cancha disponible que cumpla requisitos (sin optimización)
7. Bot muestra precio y consulta si desea continuar
8. Bot muestra link de pago TaloPay
9. Pago completado → bot confirma reserva
10. Bot invita a descargar la app

---

### CU51 — Modificación de Reserva por WhatsApp

**Actor:** Cliente vía WhatsApp

**Flujo principal:**
1. Usuario selecciona Modificar
2. Bot busca reservas en DB por número de teléfono
3. Bot verifica si la reserva está fuera de ventana de penalización

```
¿Dentro de ventana de penalización?
  ├── NO → Bot muestra horarios sin penalización disponibles
  │         Usuario elige → Bot confirma → invita a descargar app
  └── SÍ → "Para modificar esta reserva ingresá a la app"
```

---

### CU52 — Anulación de Reserva por WhatsApp

**Actor:** Cliente vía WhatsApp

**Flujo principal:**
1. Usuario selecciona Anular
2. Bot busca reservas por número de teléfono
3. Bot advierte: anular por este canal implica **perder la seña pagada** (sin devolución)
4. Bot sugiere ir a la app para evaluar devolución parcial
5. Usuario confirma → baja ejecutada, se pierde la seña

---

### CU53 — Consultas y Handoff a Humano por WhatsApp

**Actor:** Cliente vía WhatsApp, Agente del complejo (Admin/Supervisor), Bot

**Contexto:** Sobre el número del complejo, el bot atiende por default. Cuando el cliente necesita un humano, se hace el **handoff**: el bot se pausa y el complejo atiende desde una bandeja en el BO, en la misma conversación.

**Opciones del menú:**
- **FAQ:** preguntas y respuestas editables por el admin desde el BO
- **Hablar con alguien:** dispara el handoff a atención humana

**Flujo de handoff (bot → humano):**

1. El cliente pide "hablar con alguien" (palabra clave o botón)
2. El bot **se pausa** en esa conversación (deja de responder automáticamente)
3. **Si está dentro del horario de atención:**
   - La conversación entra en la **bandeja del BO** marcada como "requiere atención"
   - Un agente del complejo (admin/supervisor) la toma y responde desde el BO con el historial completo a la vista
   - El cliente sigue en el mismo chat de WhatsApp, ahora le responde una persona
4. **Si está fuera del horario de atención:**
   - El cliente recibe un **mensaje automático** informando el horario de disponibilidad
   - La conversación queda en la bandeja; el complejo la atiende al abrir

**Devolución del control (humano → bot):**

1. Al resolver, el agente marca la conversación como "resuelta" → **devuelve el control al bot manualmente**
2. **Red de seguridad (fallback):** si el agente no la devuelve, el bot retoma automáticamente tras inactividad prolongada (default 24hs) o cuando el cliente inicia una conversación claramente nueva — para que ninguna conversación quede trabada en modo humano

**Reglas:**
- El handoff lo **dispara el cliente**, no el complejo
- Mientras la conversación está en modo humano, el bot no interviene
- Horario de atención configurable por el complejo (CU54)
- El historial completo de la conversación (bot + humano) queda disponible para el agente
- Aplica a las consultas; las transacciones (reservar/modificar/cancelar) las sigue manejando el bot salvo que el cliente escale

**Postcondiciones:** Consulta resuelta por el bot, o conversación atendida por un humano del complejo con el bot pausado y luego retomado.

---

## 10. Backoffice — Panel Complejo

---

### CU54 — Onboarding del Complejo

**Actor:** Admin

**Datos requeridos:**

**Legal y fiscal:**
- Razón social, CUIT, domicilio fiscal, condición IVA
- CBU para liquidaciones ReMatch

**Ubicación:**
- Dirección exacta con geolocalización
- Zona / barrio, líneas de transporte cercanas
- Fotos del complejo y canchas individuales

**Servicios disponibles:**
- Baños / duchas / vestuarios, estacionamiento, bar
- Alquiler de pecheras, parrilla (precio si aplica)
- Servicio de cumpleaños, alquiler de paletas (pádel)
- Árbitros (importes y condiciones)

**Contacto:**
- Número WhatsApp Business
- Horario de atención para consultas del bot

**Configuración de canchas (deriva a CU55 / CU55b):**
- Carga de canchas con su deporte, subcategoría y características (CU55)
- **Consulta clave:** ¿alguna cancha **comparte espacio físico** con otra? (ej: 3 F5 que forman 1 F8). Si es así, se definen los grupos de espacio compartido (CU55b) para evitar overbooking

**Configuración de cobro:**
- **Proveedores de pago:** activar TaloPay, Mercado Pago o ambos. El complejo carga sus credenciales/cuentas en cada uno.
- **Política de cancelación:** **default = devolución inteligente** (decisión 3.10). Si quiere cambiar a "sin devolución" se muestra advertencia disuasoria.
- **Descuento por TaloPay (opcional):** si activa más de un proveedor, puede ofrecer descuento al jugador que elija TaloPay.

**Regla de modelo — una cuenta por complejo:**

- Cada cuenta de complejo equivale a **un único complejo físico** con su propia suscripción (un `venue` = una suscripción)
- Un dueño con **múltiples sucursales** maneja **una cuenta por sucursal**, cada una con su suscripción independiente
- No hay vista consolidada multi-sucursal en el MVP — cada complejo se administra por separado
- *(La administración multi-complejo unificada queda como posible feature MVP2+)*

---

### CU55 — Gestión de Canchas (CRUD)

**Actor:** Admin

**Crear cancha:**
- Nombre, deporte, subcategoría, condición (techada/descubierta), superficie
- Capacidad de jugadores, duración del turno (default: Fútbol 60min / Pádel 90min)
- Fotos individuales, estado (activa/inactiva)

**Bloquear cancha con reservas activas:**
```
Admin intenta bloquear → Sistema muestra reservas afectadas y total a devolver
        ↓
Botón: "Devolver todas y bloquear"
        ↓
ReMatch genera URL TaloPay con sumatoria
        ↓
Admin ejecuta → TaloPay confirma → bloqueo ejecutado
```

**Permisos:**
- Solo admin puede crear, editar y configurar canchas
- Bloqueo otorgable al supervisor a criterio del admin

---

### CU55b — Canchas que Comparten Espacio Físico

**Actor:** Admin

**Contexto:** No todos los complejos tienen canchas independientes. Es muy común que un mismo espacio físico se use de varias formas: por ejemplo, 3 canchas de F5 que, unidas, forman 1 de F8. Estas canchas **comparten el espacio**: si se usa la F8, las 3 de F5 quedan ocupadas, y si se reserva cualquiera de las F5, la F8 no se puede armar. Sin contemplar esto, habría **overbooking físico** (dos reservas para el mismo lugar al mismo tiempo).

**Configuración en el onboarding / gestión de canchas:**

1. Al cargar las canchas, el sistema pregunta: **"¿Alguna de estas canchas comparte espacio físico con otra?"**
2. Si el admin responde que sí:
   - Crea un **grupo de espacio compartido** (ej: "Sector A")
   - Asigna las canchas que comparten ese espacio (la F8 y las 3 F5 que la componen)
   - El sistema registra los conflictos físicos entre ellas (relación de exclusión mutua)
3. Si responde que no, las canchas son independientes (comportamiento por defecto)

**Comportamiento en la reserva (consecuencia):**

```
Usuario reserva la cancha de F8 para las 20:00
        ↓
El sistema confirma la reserva de la F8
        ↓
Las 3 canchas de F5 que comparten ese espacio
quedan automáticamente NO disponibles (space_blocked) a las 20:00
        ↓
Nadie puede reservar una F5 en ese horario (el espacio está ocupado)
        ↓
Si la reserva de F8 se cancela/modifica → las F5 vuelven a estar disponibles
```

Y a la inversa:

```
Usuario reserva UNA cancha de F5 para las 21:00
        ↓
La cancha de F8 que usa ese espacio queda NO disponible a las 21:00
(no se puede armar la grande si una de sus partes está ocupada)
        ↓
Las otras F5 del grupo siguen disponibles (no comparten entre sí más que vía la F8)
```

**Reglas:**

- La relación de conflicto es **simétrica y por horario**: dos canchas en conflicto nunca tienen reservas solapadas en el mismo rango horario
- El bloqueo por solape (`space_blocked`) es **automático** — lo dispara el sistema, no el complejo
- Al liberarse la reserva que causó el bloqueo, las canchas afectadas vuelven a `available`, salvo que otra reserva activa mantenga el conflicto
- Aplica a todos los canales: app, web, WhatsApp y carga manual del complejo
- La búsqueda y el mapa (CU14, CU15) solo muestran como disponibles las canchas realmente libres considerando los solapes
- Configurable y editable desde el BO en cualquier momento, no solo en el onboarding

**Postcondiciones:** Grupos de espacio compartido definidos; el motor de disponibilidad respeta los solapes físicos en todos los canales, evitando overbooking.

---

### CU56 — Horarios y Pricing

**Actor:** Admin

**Modelos de pricing disponibles:**

| Modelo | Configuración |
|---|---|
| Único | Un precio para todos los turnos |
| Bifurcado | Hora de corte + precio A y B |
| Mixto | 3 o 4 franjas horarias + precio por franja |

- Aplicable a todas las canchas o selección manual
- Tarifa diferencial SaDoFe activable/desactivable
- Cambios de precio respetan reservas ya confirmadas
- Sistema muestra opcionalmente cuántas reservas futuras no se verán afectadas

**Reglas de negocio configurables:**

Todas estas son **decisiones del complejo** — ReMatch solo ejecuta lo que cada complejo configura.

- **Política de cobro por franja** (anti-ausentismo): por cada franja horaria, el complejo define el **% de seña requerido** para reservar (ej. 30% en horarios tranquilos, 50% o 100% en prime time). Cuanto más alta la seña, más se desincentiva el ausentismo. El resto del turno se abona en el complejo.
- **Pago anticipado total con descuento:** opcionalmente, el complejo puede ofrecer que el jugador pague el **100% por adelantado a cambio de un descuento** (lo define el complejo). El jugador elige al reservar: pagar solo la seña, o pagar todo con descuento.
- **Política de cancelación:** sin devolución / devolución inteligente (escala por días). **Default: devolución inteligente** (3.10). Cambiar a "sin devolución" muestra una advertencia disuasoria: *"Los complejos con cancelación inteligente reciben en promedio más reservas. Tu política aparecerá visible para los jugadores."*
- **Proveedores de pago activos:** el complejo activa los que quiera (TaloPay, Mercado Pago, o ambos). Si activa varios, el jugador elige al pagar (CU03). El costo de las comisiones lo asume el complejo.
- **Descuento por TaloPay (opcional):** si activa varios proveedores, el complejo puede ofrecer un descuento al que elige TaloPay (transferencia inmediata, sin comisión de tarjeta). Lo absorbe el complejo y empuja al medio más barato.
- **Política de modificación:** no admite por app / admite 1 modificación de horario.
- **Sistema habituè:** activado / desactivado + sets de descuento.

> **Nota anti-ausentismo (dos capas):** ReMatch cobra al menos la seña por adelantado, así que ante un no-show el complejo retiene lo señado (hasta 100% en franjas premium). El anti-ausentismo combina: (1) la **seña anticipada** (estructural — el complejo siempre retiene lo que el jugador pagó) y (2) los **strikes por reincidencia** (CU66b — punitivo a partir del 3er no-show: bloqueo de reserva). No hay rating subjetivo del jugador en el MVP. Si el jugador pagó el 100% por adelantado, el no-show no es marcable (ya cobró todo, no corresponde strike).

---

### CU57 — Gestión de Habituès (BO)

**Actor:** Admin

**Gestión de solicitudes:**
```
Petición recibida → Admin tiene 48hs para responder
  ├── Aceptar → selecciona % de descuento
  └── Rechazar → motivo opcional
Timeout 48hs → petición expira automáticamente
```

**Dar de baja un habituè:**
```
Admin indica motivo
        ↓
¿Hay pago pendiente de consumir?
  ├── SÍ → ReMatch devuelve automáticamente al cliente vía TaloPay
  └── NO → Baja sin cargo
        ↓
Cliente notificado push + mail
Turno liberado al calendario general
```

**Alertas de pago:** al día ✅ / en período de gracia ⚠️ / vencido 🔴

---

### CU58 — Suscripción del Complejo

**Actor:** Admin

**Precio:** hasta $30.000 ARS mensuales — plan único **todo incluido** (vs. competencia que cobra por módulos) | Descuento anual: a definir | Prueba: 1 mes gratis

**Árbol de morosidad:**
```
Vencimiento → ¿Pagó?
  ├── SÍ → Servicio continúa
  └── NO → 48hs sin cargo
              → ¿Regularizó?
                ├── SÍ → Servicio continúa
                └── NO → 72hs adicionales +1% por día
                            → ¿Regularizó?
                              ├── SÍ → Continúa con recargo
                              └── NO → Corte del servicio
```

**Al corte:**
- Canchas dejan de aparecer en búsquedas
- Reservas futuras → ReMatch devuelve directamente al cliente vía TaloPay
- Complejo recibe exportable con turnos pendientes
- Contrato rescindido

---

### CU59 — Analytics del Complejo

**Actor:** Admin

**Bloque 1 — Hoy:** reservas del día, ocupación en tiempo real, ingresos, turnos libres

**Bloque 2 — Rendimiento:** ingresos por período, ocupación promedio, días/horarios con más demanda, tasa de cancelaciones

**Bloque 3 — Clientes:** nuevos vs recurrentes, ranking de frecuentes, habituès activos, reservas por canal

**Bloque 4 — Finanzas:** ingresos cobrados vs pendientes, historial de liquidaciones, devoluciones, proyección mensual

**Exportación:** CSV / Excel

---

### CU60 — Notificaciones y Promociones

**Actor:** Admin

**Sets estacionales predefinidos:**

| Set | Trigger |
|---|---|
| Superclásico | 1 semana antes |
| Fecha FIFA / Selección | 1 semana antes |
| Final Libertadores / Champions | 1 semana antes |
| Fin de año | 15 Nov |
| Inicio verano | 1 Dic |
| Baja ocupación | Turnos libres > umbral (default 40%) |

**Historial de campañas:** nombre, condiciones, audiencia alcanzada, tasa de apertura, reservas generadas

---

### CU61 — Sistema de Alertas Lluvia

**Actor:** Admin

**Flujo:**
1. API meteorológica detecta >50% probabilidad de lluvia con **12hs de antelación**
2. Complejo recibe alerta (solo canchas descubiertas)
3. Admin activa/desactiva manualmente (override de la API)
4. Admin puede ofrecer descuento provisional durante lluvia activa
5. Lluvia inactiva → descuento se desactiva automáticamente

**Reprogramación por imposibilidad de juego:**

| Situación | Opción cliente |
|---|---|
| Alta precipitación / tormenta | Reprogramar sin recargo |
| No quiere reprogramar | Devolución 100% vía TaloPay |

---

### CU62 — Roles y Permisos

**Actor:** Admin

| Permiso | Admin | Supervisor |
|---|---|---|
| Visualizar reservas | ✅ | ✅ |
| Modificar reservas | ✅ | ✅ con notif. al admin |
| Anular reservas | ✅ | ✅ con notif. al admin |
| Configurar canchas | ✅ | ❌ |
| Bloquear canchas | ✅ | ✅ si admin lo habilita |
| Configurar pricing | ✅ | ❌ |
| Ver analytics | ✅ | ❌ |
| Gestionar habituès | ✅ | ❌ |
| Enviar promociones | ✅ | ❌ |
| Asignar supervisores | ✅ | ❌ |
| Chat con clientes | ✅ | ✅ |
| Edición fiscal | ✅ | ❌ |

---

## 12. Schedule Manual y Migración

> Módulo agregado en v2.1 — Casos de uso que no interrumpen los procesos ya establecidos pero impactan el onboarding y el uso operativo del complejo.

-----

### CU63 — Carga Manual de Turno (Agenda Interna)

**Actor:** Admin, Supervisor

**Contexto:** El complejo necesita ocupar turnos de su calendario sin que exista una reserva formal desde la app. Casos típicos: reserva tomada por teléfono, cliente que paga en efectivo en mostrador, evento privado, clase fija de un profesor, o cualquier turno gestionado por fuera del marketplace de ReMatch.

**Precondición:** Usuario logueado en el BO con permiso de gestión de reservas.

**Flujo principal:**

1. Admin/Supervisor accede al calendario semanal (CU vista de reservas)
2. Selecciona un slot disponible (tap o drag-to-select sobre la grilla)
3. Sistema abre el modal de carga manual
4. Usuario elige el tipo de carga:
   - **Ocupar con cliente** → ingresa nombre y teléfono (ambos opcionales)
   - **Solo bloquear** → marca el horario como ocupado sin datos de cliente
5. Usuario confirma
6. Sistema crea el slot en estado `manual`
7. El turno deja de aparecer como disponible en la app del jugador
8. El turno cuenta para ocupación y analytics del complejo

**Reglas:**

- Los datos del cliente (nombre, teléfono) son **siempre opcionales** — el complejo decide en cada carga
- El turno manual **no pasa por pago de TaloPay** ni por el flujo de reserva de la app
- El turno manual **sí computa** para métricas de ocupación e ingresos del complejo (el admin puede registrar el monto cobrado por fuera, opcional)
- Un turno manual puede **convertirse en bloqueo** o liberarse en cualquier momento por el admin
- Si el complejo cargó teléfono, puede opcionalmente enviar recordatorio por WhatsApp (mismo canal del bot)
- No genera notificaciones push (no hay cuenta de jugador asociada)

**ABM completo del turno manual:**

| Operación | Descripción |
|---|---|
| **Alta** | Crear turno manual (flujo principal de arriba) |
| **Edición** | Cambiar horario, datos del cliente, monto o tipo (con cliente ↔ solo bloqueo) |
| **Baja** | Liberar el turno → el slot vuelve a `available` y reaparece en la app |
| **Conversión a bloqueo** | Pasar de `manual` a `blocked` (ej: la cancha entró en mantenimiento) |
| **Conversión desde bloqueo** | Pasar de `blocked` a `manual` (ej: se liberó el mantenimiento y se ocupó manualmente) |

**Reglas de edición:**

- Editar un turno manual que tiene cliente con teléfono puede disparar un nuevo recordatorio de WhatsApp si se cambió el horario
- Liberar un turno manual nunca genera devolución (no hubo pago vía TaloPay)
- Si el complejo registró un monto manual y luego libera el turno, ese ingreso se descuenta de los analytics del período

**Diferencia con el bloqueo por mantenimiento:**

| Estado | Significado | Cuenta para ocupación |
|---|---|---|
| `blocked` | Mantenimiento, cancha fuera de servicio | No |
| `manual` | Turno ocupado por gestión del complejo, fuera del marketplace | Sí |

**Postcondiciones:** Slot ocupado en estado `manual`, no disponible en la app, visible en el calendario del BO con indicador distintivo. Editable y eliminable en cualquier momento.

-----

### CU63b — Conversión de Turno Manual a Reserva Real

**Actor:** Sistema, Jugador

**Contexto:** Un cliente reservó por teléfono (turno cargado como `manual` con su número). Más tarde se baja la app y se registra con ese mismo teléfono. El turno manual debería poder enlazarse a su cuenta para que lo vea en su historial.

**Precondición:** Existe un turno `manual` con `manual_client_phone` cargado, futuro (no pasado).

**Flujo principal:**

1. Usuario se registra en la app con su número de teléfono
2. Sistema detecta turnos `manual` futuros que coinciden con ese teléfono
3. Sistema muestra: "Tu complejo te cargó un turno el [fecha]. ¿Querés verlo en tu app?"
4. Usuario confirma
5. Sistema vincula el turno a la cuenta del jugador (crea/asocia un `booking` ligado al slot)
6. El turno aparece en "Mis reservas" del jugador
7. El complejo ve el turno actualizado: ahora tiene cuenta de ReMatch asociada

**Reglas:**

- El enlace es **opt-in** del jugador — el complejo no fuerza la vinculación
- El turno ya estaba pago (o se cobra fuera de la app), así que **no se dispara un nuevo pago**: solo se vincula la titularidad
- Si el teléfono coincide con varios turnos manuales futuros, se ofrecen todos
- Una vez vinculado, el turno sigue las reglas normales de modificación/cancelación del complejo
- Aplica el matcheo por teléfono que se había diferido a MVP2 para la migración (CU64), pero acá es puntual y disparado por el registro del jugador, no masivo

**Postcondiciones:** Turno manual vinculado a una cuenta de jugador, visible en su historial, gestionable como reserva.

-----

### CU64 — Importación de Calendario (Migración de Datos)

**Actor:** Admin, Equipo ReMatch (onboarding asistido)

**Contexto:** Un complejo que viene de otro sistema (propio o de la competencia) quiere mudar su calendario existente a ReMatch sin integración técnica. La gran mayoría de estos sistemas permiten exportar su data a CSV/Excel. ReMatch ofrece un importador que parsea ese archivo y migra los turnos que cumplan con el esquema.

**Precondición:**

- El complejo está en estado de **onboarding** (todavía no operativo / calendario vacío)
- Las canchas ya fueron creadas en el BO (CU55)

**Flujo principal:**

1. Usuario accede a "Importar calendario" desde el onboarding o desde Configuración
2. Sistema muestra plantilla de columnas esperadas y permite descargar un CSV de ejemplo
3. Usuario sube el archivo CSV/Excel exportado de su sistema anterior
4. Sistema parsea el archivo y mapea columnas (con asistencia de mapeo manual si los headers no coinciden)
5. Sistema valida cada fila contra el esquema:
   - Turno dentro de la grilla horaria de la cancha
   - Cancha existente en el complejo
   - Fecha no pasada
   - Duración compatible (1h para la mayoría de deportes, variable para pádel)
   - Sin duplicados dentro del propio archivo
6. Sistema genera un **preview obligatorio**: muestra cómo quedaría el calendario, cuántas filas son válidas y cuántas fallaron
7. Usuario revisa el preview
8. Usuario confirma la importación
9. Sistema importa las filas válidas como turnos en estado `manual`
10. Sistema genera un **reporte descargable** con las filas que fallaron y el motivo de cada una

**Manejo de errores (validación blanda):**

- Las filas válidas **se importan**, las que fallan **se listan aparte** — nunca se rechaza el archivo completo por filas con error
- El usuario puede corregir las filas problemáticas en su archivo y re-subir solo esas
- Motivos de fallo típicos: horario fuera de grilla, cancha inexistente, fecha pasada, formato de fecha/hora inválido, duplicado en el archivo

**Tratamiento de turnos con cliente:**

- Si la fila trae nombre/teléfono del cliente → se importa como turno `manual` con esos datos (sin crear cuenta de ReMatch ni matchear por teléfono)
- Si la fila no trae cliente → se importa como bloqueo de horario sin datos
- El matcheo automático con cuentas existentes de ReMatch queda para **MVP2**

**Reglas:**

- La importación masiva está disponible **solo durante el onboarding** (calendario vacío). Una vez que el complejo pasa a estado `active` y empieza a recibir reservas reales, la importación masiva se cierra para no generar conflictos con reservas del marketplace
- El conflicto contra reservas existentes **no es posible por diseño**: la migración ocurre con el calendario vacío, antes de que el complejo esté operativo
- Cada importación queda **auditada** (archivo, filas totales, importadas, fallidas, quién la ejecutó, fecha)

**Datos que se migran:** turnos del calendario (fecha, hora, cancha, cliente opcional). Datos del complejo (nombre, fotos, canchas, amenities) se cargan en el onboarding estándar (CU54, CU55), no por importación.

**Postcondiciones:** Calendario poblado con los turnos migrados en estado `manual`, reporte de errores disponible, importación registrada en auditoría.

-----

### CU65 — Onboarding del Complejo con Migración

**Actor:** Admin, Equipo ReMatch

**Contexto:** Variante del onboarding estándar (CU54) para complejos que vienen de otro sistema y quieren mudar su calendario. Define quién ejecuta la migración y cómo se integra al flujo de alta.

**Flujo principal:**

1. Complejo completa el onboarding estándar: datos legales/fiscales, ubicación, fotos, servicios (CU54)
2. Complejo crea sus canchas (CU55) y configura horarios y pricing (CU56)
3. Sistema consulta: ¿Venís de otro sistema y querés mudar tu calendario?
4. **Escenario SÍ:**
   - Se ofrecen dos modalidades:
     - **Asistida** → el equipo de ReMatch recibe el archivo del complejo y ejecuta la importación por él (parte del servicio de onboarding premium)
     - **Autoservicio** → el complejo ejecuta la importación solo desde el BO (CU64)
   - Se completa la migración (CU64)
5. **Escenario NO:**
   - El complejo arranca con calendario vacío y se va poblando con reservas del marketplace
6. Complejo pasa a estado `active` → canchas visibles en la app, importación masiva cerrada

**Reglas:**

- Ambas modalidades (asistida y autoservicio) usan el mismo motor de importación (CU64)
- La modalidad asistida es recomendada para el lanzamiento (control de calidad y parte del valor del onboarding); el autoservicio escala sin depender del equipo de ReMatch a medida que crece el volumen de complejos
- El paso de migración es **opcional** — un complejo nuevo sin sistema previo simplemente lo saltea

**Postcondiciones:** Complejo activo con su calendario migrado (si aplica), listo para recibir reservas del marketplace.

-----

## 13. Reputación, No-Show y Cuenta

> Módulo agregado en v2.2 (rev. Opción A) — Casos de uso que se desprenden de la lógica ya definida: no-show (dato operativo), recuperación de cuenta, manejo de fallos de pago, rating del complejo (unidireccional) y bloqueo de clientes. El rating de jugador queda diferido a MVP2.

-----

### CU66 — Marcar No-Show (y sistema de strikes)

**Actor:** Admin, Supervisor, Sistema

**Contexto:** Una reserva fue tomada y pagada, pero el jugador no se presentó. El complejo lo registra. El no-show cumple dos funciones: alimenta los analytics (ocupación real vs reservada) **y** cuenta como un strike objetivo. Acumular 3 strikes en 6 meses bloquea al jugador (CU66b). Es una regla de hechos, no un rating subjetivo.

**Precondición:** Reserva confirmada cuyo slot ya terminó (+ margen de gracia), **pagada con seña parcial** (`payment_mode = 'deposit'`). Si el turno se pagó completo por adelantado (`full_prepaid`), la opción de marcar no-show está **deshabilitada** (ver regla abajo).

**Flujo principal:**

1. Pasado el turno, el sistema permite al complejo marcar el resultado de la reserva
2. Admin/Supervisor selecciona la reserva y marca "No se presentó"
3. Sistema registra el no-show asociado a la reserva y al jugador (o crew, ver abajo)
4. El no-show se refleja en analytics del complejo
5. Sistema incrementa el contador de strikes del jugador en una ventana móvil de 6 meses
6. **Si es el primer strike** → el jugador recibe una **advertencia**: "Registramos una inasistencia. Con 3 en 6 meses no vas a poder reservar por un tiempo."
7. **Si llega al tercer strike** → se dispara la penalización (CU66b)

**Penalización colectiva al crew:**

- Si el no-show ocurrió en un turno con **crew etiquetado**, el strike y la eventual penalización alcanzan a **todo el crew**, no solo a quien reservó
- *(Borde conocido: miembros que sí asistieron quedan alcanzados. La fianza de CU66b es la vía de escape del crew.)*

**Reglas:**

- **El no-show solo es marcable si el turno se pagó con seña parcial.** Si el jugador pagó el 100% por adelantado (`full_prepaid`), la opción se deshabilita: el complejo ya cobró todo, no hay nada que proteger y no corresponde strike. El pago anticipado total **blinda al jugador contra strikes** en ese turno.
- El no-show **no genera devolución** — el jugador pagó (seña o total) y no fue, el complejo retiene
- Margen de gracia configurable (default: 30 min después del inicio del turno)
- Ventana de conteo: **6 meses móviles** — strikes más viejos que 6 meses ya no cuentan
- El strike es objetivo (hecho registrado), no una calificación

**Postcondiciones:** No-show registrado, analytics actualizados, contador de strikes incrementado, jugador advertido o penalizado según corresponda.

-----

### CU66b — Penalización por Strikes y Fianza

**Actor:** Sistema, Jugador, Crew, Complejo

**Contexto:** Cuando un jugador (o crew) acumula 3 no-shows en 6 meses, queda penalizado: no puede reservar por la app durante un set de tiempo que define el complejo. El crew puede pagar una fianza para levantar la penalización.

**Flujo de penalización:**

1. El tercer no-show en la ventana de 6 meses dispara la penalización
2. El sistema bloquea al jugador/crew para reservar por la app
3. La duración la define el complejo según sus sets configurados:

| Set de penalización |
|---|
| 1 mes |
| 3 meses |
| 6 meses |

4. El jugador/crew es notificado: motivo, duración, y la opción de fianza
5. Durante la penalización, los intentos de reserva son rechazados con el motivo

**Flujo de fianza:**

1. El crew/jugador penalizado elige pagar la **fianza** para volver a reservar
2. El importe de la fianza equivale al **valor de una reserva**
3. Paga vía TaloPay
4. Confirmada la fianza → la penalización se **levanta** y puede reservar de inmediato
5. Si vuelve a acumular 3 no-shows → nueva penalización y nueva fianza

**Reglas:**

- La penalización es **por complejo** — un jugador penalizado en un complejo puede seguir reservando en otros
- La fianza es un **pago único** que levanta la penalización vigente (no se paga por cada reserva)
- La penalización colectiva al crew se levanta con una sola fianza del crew
- Los sets de penalización los configura cada complejo desde el BO

**Postcondiciones:** Jugador/crew penalizado (no puede reservar) o, si pagó fianza, habilitado nuevamente.

-----

### CU67 — Recuperación de Cuenta del Complejo

**Actor:** Admin, Supervisor

**Contexto:** Un usuario del BO olvidó su contraseña. El público objetivo es no-técnico, por lo que la recuperación debe ser simple, sin apps de autenticación ni QR.

**Métodos de recuperación (en orden de prioridad):**

1. **Link mágico por mail (principal):**
   - Usuario ingresa su mail → recibe un link → clic e ingresa sin escribir contraseña
   - Al entrar, se le pide definir una nueva contraseña

2. **Código por WhatsApp (respaldo):**
   - El complejo ya tiene WhatsApp Business cargado
   - Recibe un código de 6 dígitos en el chat que usa todos los días
   - Ingresa el código y define nueva contraseña

3. **Preguntas de seguridad (último recurso):**
   - Configuradas en el onboarding (ej: nombre de la primera cancha, año de apertura del complejo, barrio)
   - Solo se ofrecen si los dos métodos anteriores fallan

**Flujo principal:**

1. Usuario toca "Olvidé mi contraseña" en el login
2. Sistema ofrece recuperación por mail (default)
3. Usuario recibe link mágico → ingresa → define nueva contraseña
4. Si no tiene acceso al mail → opción "Recuperar por WhatsApp" → código al número del complejo
5. Si ninguno funciona → preguntas de seguridad del onboarding

**Caso crítico — único admin pierde acceso total:**

- Si el único admin pierde mail Y WhatsApp, las preguntas de seguridad son el último recurso
- Si todo falla, el equipo de ReMatch puede asistir manualmente verificando identidad (CUIT, datos fiscales)

**Reglas:**

- Sin apps de autenticación, sin códigos TOTP, sin QR — UX apta para usuarios no técnicos
- Las preguntas de seguridad se configuran **obligatoriamente en el onboarding** (CU54)
- El link mágico expira en 30 minutos; el código de WhatsApp en 10 minutos

**Postcondiciones:** Usuario recupera acceso, nueva contraseña definida.

-----

### CU68 — Reembolso Fallido y Reintento

**Actor:** Sistema, Equipo ReMatch

**Contexto:** Una devolución vía TaloPay puede fallar (cuenta inválida, error de la pasarela, timeout). Hasta ahora se asumía que toda devolución se procesa con éxito. Este CU define el manejo del fallo.

**Flujo principal:**

1. Sistema solicita devolución a TaloPay (por cancelación, modificación, suspensión, lluvia)
2. TaloPay responde con error o no confirma en el tiempo esperado
3. Sistema marca la devolución en estado `failed`
4. Sistema programa reintentos automáticos (3 intentos con backoff: 1h, 6h, 24h)
5. Si los reintentos fallan → la devolución pasa a revisión manual del equipo ReMatch
6. El jugador es notificado: "Tu devolución está en proceso, puede demorar hasta 48hs"

**Estados de la devolución:**

```
pending → processing → processed (éxito)
                    └→ failed → retry (x3) → processed
                                          └→ manual_review → processed / escalated
```

**Reglas:**

- El jugador **nunca pierde su plata** por un fallo técnico — el sistema garantiza el reintento
- Mientras una devolución está en `failed` o `retry`, el jugador ve el estado real, no un falso "completado"
- Las devoluciones en revisión manual se priorizan por antigüedad y monto
- Cada intento queda auditado para trazabilidad

**Postcondiciones:** Devolución procesada (eventualmente) o escalada a revisión manual, jugador siempre informado del estado real.

-----

### CU69 — Rating del Complejo (calificado por jugadores)

**Actor:** Jugador, Sistema

**Contexto:** Los jugadores califican a los complejos donde jugaron. Esto le da al jugador información para decidir dónde reservar, y al complejo feedback sobre qué mejorar. **En esta versión el rating es unidireccional: solo se califica al complejo.** El rating del jugador (que el complejo lo califique, con consecuencias automáticas sobre beneficios) queda diferido a MVP2 por su sensibilidad legal y reputacional.

**Rating del COMPLEJO (lo califican los jugadores):**

Escala 1 a 5 por ítem:
- Canchas (estado, calidad del suelo)
- Pelotas / equipamiento
- Vestuarios
- Servicios (bar, parrilla, etc.)
- Estacionamiento
- Cordialidad / atención
- Iluminación *(clave para fútbol nocturno)*
- Relación precio-calidad

**Flujo principal:**

1. Post-reserva (o post-partido), el sistema invita al jugador a calificar el complejo
2. El jugador puntúa los ítems que quiera (todos opcionales) y puede dejar un comentario
3. Sistema registra la calificación
4. La nota global del complejo se actualiza y es visible en la búsqueda de la app

**Propósito para el complejo:** competir en valor y obtener feedback accionable sobre rubros a mejorar. La nota global es un factor de decisión del jugador en la búsqueda.

**Reglas:**

- Un complejo necesita un **mínimo de calificaciones** para mostrar nota pública (evita que una sola opinión defina la reputación)
- Las calificaciones se solicitan post-reserva, son **opcionales** para el jugador
- El complejo puede ver el detalle de sus calificaciones y comentarios desde el BO (analytics)
- **Diferido a MVP2:** rating del jugador (calificado por el complejo), nota interna por complejo, y consecuencias automáticas sobre beneficios según umbrales. Requiere diseño cuidadoso de privacidad y derecho a réplica antes de implementarse.

**Postcondiciones:** Calificación del complejo registrada, nota pública actualizada si supera el mínimo de reseñas.

-----

### CU70 — Bloqueo de Cliente por el Complejo

**Actor:** Admin

**Contexto:** Un complejo quiere vetar a un cliente del lugar por comportamiento inadecuado, independientemente de su rating.

**Flujo principal:**

1. Admin accede al perfil del cliente desde el BO (reservas, habitués o búsqueda)
2. Selecciona "Bloquear cliente"
3. Ingresa motivo (obligatorio, queda en registro interno)
4. Sistema confirma el bloqueo
5. El cliente bloqueado **no puede reservar** en ese complejo (sus turnos no aparecen disponibles para él en ese complejo)
6. El cliente no recibe una notificación explícita de "fuiste bloqueado" — simplemente no ve disponibilidad en ese complejo

**Reglas:**

- El bloqueo es **por complejo**, no global — un cliente bloqueado en un complejo puede reservar en otros
- Solo el **admin** puede bloquear/desbloquear (no el supervisor)
- El motivo del bloqueo queda registrado para auditoría
- Si el cliente tenía reservas futuras en ese complejo al momento del bloqueo, el admin decide si las respeta o las cancela con devolución
- Si tenía una suscripción de habitué activa, el bloqueo la da de baja con la devolución correspondiente
- El bloqueo es reversible: el admin puede desbloquear en cualquier momento

**Postcondiciones:** Cliente bloqueado en el complejo, sin acceso a reservar ahí, motivo registrado.

-----

### CU71 — Aceptación de Términos en el Registro

**Actor:** Jugador, Complejo

**Contexto:** Tanto jugadores como complejos deben aceptar términos y condiciones y la política de privacidad al registrarse, en cumplimiento de la Ley 25.326 de Protección de Datos Personales de Argentina.

**Flujo principal:**

1. Durante el registro (CU01 para jugador, CU54 para complejo), antes de completar el alta
2. Sistema muestra checkbox: "Acepto los Términos y Condiciones y la Política de Privacidad"
3. Links a ambos documentos accesibles en el momento
4. El alta no se completa sin la aceptación
5. Sistema registra la aceptación con timestamp y versión de los términos aceptados

**Reglas:**

- La aceptación es **obligatoria** para completar el registro
- Se guarda **qué versión** de los términos se aceptó y cuándo (para trazabilidad legal)
- Si los términos se actualizan, se solicita re-aceptación en el próximo ingreso
- El borrado de cuenta (CU01) sigue disponible por la misma ley

**Postcondiciones:** Aceptación registrada con versión y timestamp, registro completado.

-----

### CU72 — Suspensión del Complejo: Vista del Jugador

**Actor:** Jugador, Sistema

**Contexto:** Complemento de CU58 (corte por morosidad del complejo). Define qué ve el jugador que tenía una reserva en un complejo cuyo servicio se interrumpió.

**Flujo principal:**

1. El servicio del complejo se corta (morosidad — CU58)
2. El jugador con una reserva futura en ese complejo recibe una notificación
3. Mensaje: "El servicio de [Complejo] en ReMatch se interrumpió temporalmente. Tu reserva del [fecha] sigue en pie. Ante cualquier duda, contactá directamente al complejo."
4. El jugador ve la aclaración en el detalle de su reserva
5. La reserva permanece válida — el corte es entre ReMatch y el complejo, no afecta el turno ya pagado

**Reglas:**

- El jugador **mantiene su reserva** — el turno ya estaba pago y confirmado
- El mensaje es tranquilizador y deriva el contacto al complejo para gestiones puntuales
- Reservas futuras nuevas no se pueden tomar en ese complejo mientras esté suspendido (no aparece en búsqueda)
- Si el complejo regulariza, vuelve a aparecer normalmente

**Postcondiciones:** Jugador informado, reserva preservada, contacto derivado al complejo.

-----

## 14. Acciones del Complejo sobre Reservas con Jugador

> Módulo agregado en v2.3 — Cuando el complejo quiere bajar o modificar un turno, las reglas dependen de si del otro lado hay un jugador con app de ReMatch. La soberanía sobre una reserva real del marketplace es del jugador: el complejo no puede pasar por encima de su decisión, salvo causa de fuerza mayor (mantenimiento).

-----

### CU73 — Baja de Turno por el Complejo

**Actor:** Admin, Supervisor

**Contexto:** El complejo quiere dar de baja un turno. Lo que determina si puede hacerlo libremente **no es si el cliente tiene app, sino si hubo un pago real de un cliente.** Si alguien pagó, el turno está protegido — sin importar el canal.

**Flujo según tipo de turno:**

```
Complejo quiere bajar un turno
        ↓
¿Hay un cliente que pagó por este turno?
  ├── NO → turno manual/migrado sin cliente (agenda interna del complejo)
  │     → El complejo da de baja libremente, sin restricción ni aviso
  │
  └── SÍ → hubo pago (app, web o guest)
        ├── Cliente con APP
        │     → El complejo NO puede bajar. La baja la decide el jugador (CU05)
        │     → EXCEPCIÓN: baja forzada por mantenimiento (ver abajo)
        │
        └── Cliente WEB / GUEST (pagó pero sin app)
              → El complejo NO puede bajar libremente
              → Debe AVISAR al cliente por mail o WhatsApp y resolverlo manualmente
              → EXCEPCIÓN: baja forzada por mantenimiento (ver abajo)
```

**Baja forzada por mantenimiento (única baja unilateral permitida):**

1. El complejo necesita cerrar la cancha por rotura o mantenimiento real
2. Hay un turno con cliente afectado (app, web o guest)
3. Admin ejecuta "Baja forzada" e ingresa motivo (obligatorio, queda auditado)
4. Sistema da de baja la reserva
5. **Devolución 100%** al cliente (la causa es del complejo). ReMatch la ejecuta desde la cuenta recaudadora.
6. El cliente es notificado por su canal (push + WhatsApp si tiene app; mail/WhatsApp si es web/guest)
7. **El turno queda bloqueado: no se puede reservar a nadie más.** Si la cancha está rota, está rota para todos.

**Reglas:**

- Lo que protege el turno es **el pago de un cliente**, no el canal ni la app
- Solo el turno **manual/migrado sin cliente** es de libre manejo del complejo
- Para clientes web/guest, el complejo no actúa por sistema: **avisa y resuelve manual** (mail/WhatsApp)
- La baja forzada por mantenimiento **siempre devuelve el 100%**, sin importar la política de cancelación
- Tras una baja por cancha rota, el turno **no es re-reservable** (queda bloqueado)
- El motivo de la baja forzada es obligatorio y auditable; el abuso queda registrado para control de ReMatch

**Postcondiciones:** Turno liberado (si era sin cliente) o bloqueado y devuelto (si fue baja forzada). Cliente notificado por su canal.

-----

### CU74 — Modificación de Turno por el Complejo

**Actor:** Admin, Supervisor, Jugador

**Contexto:** El complejo quiere mover un turno a otra cancha u horario. Si hay un jugador con app, no puede imponerlo: lo propone y el jugador decide.

**Flujo según tipo de turno:**

```
Complejo quiere modificar un turno
        ↓
¿Hay un cliente que pagó por este turno?
  ├── NO → turno manual/migrado sin cliente
  │     → El complejo modifica libremente (cancha y/o horario)
  │
  └── SÍ → hubo pago (app, web o guest)
        ├── Cliente con APP
        │     → El complejo PROPONE (no aplica). Bloqueo provisorio del destino.
        │     → Notifica por app + WhatsApp. El jugador decide.
        │
        └── Cliente WEB / GUEST (pagó pero sin app)
              → El complejo NO puede modificar por sistema
              → Debe AVISAR al cliente por mail o WhatsApp y resolverlo manualmente
```

**Flujo de la propuesta (cliente con app):**

1. Admin/Supervisor propone nuevo horario y/o cancha para la reserva
2. Sistema **bloquea provisoriamente el horario destino** (reservado para esta propuesta)
3. Sistema notifica al jugador: "El complejo propone mover tu turno del [X] al [Y]"
4. El jugador tiene **24hs** para responder y elige entre:
   - **Aceptar** → la reserva se mueve al nuevo horario, **sin costo**. El horario original se libera.
   - **Rechazar y mantener** → se queda con su turno original. El horario provisorio se libera.
   - **Rechazar y cancelar** → cancela con **devolución 100%** (salida sin penalidad, la perturbación no la generó él)
5. Si **no responde en 24hs** → la propuesta caduca, el horario provisorio se libera, la reserva se mantiene en el original

**Reglas:**

- Lo que define el tratamiento es **si hubo pago de un cliente**, no si tiene app
- Solo el turno **manual/migrado sin cliente** se modifica libremente
- Cliente con app: el complejo **propone**, nunca impone
- Cliente web/guest: el complejo **avisa y resuelve manual** (mail/WhatsApp), no modifica por sistema
- La modificación originada por el complejo es **siempre sin costo** para el cliente (no aplica la penalización de CU04)
- El horario destino queda bloqueado provisoriamente mientras dura la propuesta (máx. 24hs)
- El jugador siempre conserva su turno original hasta que decide activamente moverlo

**Postcondiciones:** Reserva movida, mantenida o cancelada con devolución 100% (cliente app); o resuelta manualmente (cliente web/guest); o modificada libremente (turno sin cliente).

-----

## 11. Pendientes MVP2

| Feature | Descripción |
|---|---|
| Split de pagos | División del costo entre jugadores de la reserva |
| Débito automático habituè | Cobro automático vía tarjeta de crédito |
| Recargo reactivación | 10% extra por reactivar servicio post-corte |
| Asistente LLM | Búsqueda conversacional de canchas |
| Inteligencia comercial | Preferencias de consumo de clientes para el complejo |
| Pricing estacional | Precios por temporada o eventos especiales |
| Pool público jugadores extra | Abrir búsqueda de cupos más allá del crew (Fase 3) |
| Analytics comparativas | Benchmarking contra otros complejos |
| Matcheo de turnos migrados | Vincular turnos importados con cuentas ReMatch por teléfono |
| Rating del jugador | Calificación del jugador por el complejo + consecuencias automáticas sobre beneficios (requiere diseño de privacidad y derecho a réplica) |
| No-show → rating | Enganchar el no-show (CU66) como componente del rating del jugador una vez que exista |
| Administración multi-complejo | Vista consolidada para dueños con varias sucursales (hoy: una cuenta por complejo) |

---

## Resumen de prioridad por fase

| Fase | CU incluidos |
|---|---|
| **Fase 1 — Panel Club** | CU54 a CU74 |
| **Fase 1 paralelo — Balanceador público** | CU24 |
| **Fase 2 — MVP Jugador + Reservas** | CU01 a CU17, CU49 a CU53 |
| **Fase 2 — Crew + Stats** | CU18 a CU48 |

> **Nota v2.1:** CU63 (carga manual, ABM completo) y CU64-65 (migración) se incorporan a Fase 1 porque impactan directamente el onboarding y la operación diaria del complejo.

> **Nota v2.2 (rev. Opción A + v2.5):** CU66-72 agregan no-show, recuperación de cuenta, manejo de devoluciones, rating del complejo, bloqueo de clientes, aceptación de términos y vista del jugador ante suspensión. **Distinción clave:** NO hay **rating subjetivo** del jugador en el MVP (eso sigue en MVP2). PERO sí hay **strikes objetivos** por no-show (CU66/CU66b, agregados en v2.5): 3 no-shows en 6 meses → penalización de reserva (1/3/6 meses), con fianza para levantarla y penalización colectiva al crew. La diferencia: strike = hecho registrado y contable; rating = calificación subjetiva. El rating del complejo (CU69) es unidireccional. CU63b enlaza turnos manuales con cuentas al registrarse.

> **Nota v2.3 (rev. v2.5):** CU73-74 definen las acciones del complejo sobre reservas. La distinción ya **no** es "¿tiene app?" sino **"¿hubo pago de un cliente?"**. Turno manual/migrado sin cliente → libre. Cliente con app → soberanía del jugador (baja solo por mantenimiento con devolución 100%; modificación solo por propuesta). Cliente web/guest que pagó → también protegido: el complejo avisa por mail/WhatsApp y resuelve manual. Cancha rota → turno no re-reservable.

> **Nota v2.4:** ajustes de consistencia sobre la lógica existente — herencia de stats del GhostPlayer condicionada al matcheo por teléfono (CU45), transferencia automática del rol de organizador o disolución del crew si no quedan miembros (CU21), y regla de una cuenta por complejo físico (CU54).

> **Nota v2.5:** modelo de negocio y operación — precio plan único todo-incluido (hasta $30K), liquidación según riesgo de devolución, devolución como operación propia de ReMatch con reintentos, wishlist opt-in por turno (CU06), strikes objetivos por no-show con penalización y fianza (CU66/CU66b), protección de reserva por pago y no por app (CU73/CU74), cancha rota no re-reservable.

---

*ReMatch — Documento interno de Planning v2.5*  
*Confidencial — No distribuir*
