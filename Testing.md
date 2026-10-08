# Testing - Plan y Casos de Prueba

## Plan de Pruebas

[Plan de Prueba Inicial - Documento](https://docs.google.com/document/d/1JcUbMkZmg2cPJhOaPDflXKxycdsCUPsq/edit?usp=sharing&rtpof=true&sd=true)

## Casos de Prueba (Test Cases) + Trazabilidad (RTM)

[Casos de Prueba](https://docs.google.com/spreadsheets/d/1DGtWXxexB-Unw5-6WcByApjisNjhSKI-/edit?usp=sharing&rtpof=true&sd=true)

> RTM: cada caso (CA) referencia su historia de usuario (US) y criterio de aceptación. Ideales de regresión: mínimo 2 casos por integrante.

---

## 1. Testing Exploratorio

### Objetivo
Validar los flujos principales de la app sin scripts predefinidos, explorando comportamientos esperados y edge cases.

| # | Flujo | Qué verificar | Evidencia |
|---|-------|---------------|-----------|
| 1 | Login válido | Ingreso con credenciales correctas → MainActivity | Captura |
| 2 | Login inválido | Credenciales erróneas → mensaje de error | Captura |
| 3 | Registro público | Registro exitoso → auto-login; duplicado → error | Captura |
| 4 | Modo invitado | "Entrar como invitado" → Main (sin Usuarios/Agregar/Ventas) | Captura |
| 5 | Catálogo - Lista | Carga productos desde API, paginación | Captura |
| 6 | Catálogo - Búsqueda | Filtro por nombre/código en tiempo real | Captura |
| 7 | Catálogo - Escáner | Escanear código → autocompleta búsqueda | Captura |
| 8 | Catálogo - Crear | FAB → Formulario → Guardar → aparece en lista | Captura |
| 9 | Catálogo - Editar | Click "Editar" → Formulario prellenado → Guardar | Captura |
| 10 | Catálogo - Eliminar | Click "Eliminar" → Diálogo confirmación → desaparece | Captura |
| 11 | Ventas - Carrito | Agregar/modificar/eliminar items | Captura |
| 12 | Ventas - Verificación stock | Stock insuficiente → bloqueado | Captura |
| 13 | Ventas - Registro | Confirmar → POST /api/ventas/ → descuenta stock | Captura |
| 14 | Ventas - Lista | Filtro hoy/mes + paginación + detalle modal | Captura |
| 15 | Usuarios - CRUD (Admin) | Lista, crear, editar, eliminar con validaciones | Captura |
| 16 | Configuración | Acceso + opciones + cerrar sesión / salir invitado | Captura |
| 17 | Contacto | Acceso y visualización | Captura |
| 18 | Rotación de pantalla | En cada Activity: rotar → no crashea, mantiene estado | Captura |
| 19 | Bottom nav | Cambiar tabs → Activities correctas | Captura |

### Hallazgos exploratorios
> _Completar durante testing_

---

## 2. Testing de Regresión

### Checklist post-merge

| Funcionalidad | Antes del merge | Después del merge | Estado |
|---------------|-----------------|-------------------|--------|
| Login | ✅ | | ⬜ |
| Registro público | ✅ | | ⬜ |
| Modo invitado | ✅ | | ⬜ |
| Catálogo lista | ✅ | | ⬜ |
| Catálogo búsqueda | ✅ | | ⬜ |
| Catálogo escáner | ✅ | | ⬜ |
| Catálogo CRUD | ✅ | | ⬜ |
| Ventas carrito/registro/lista | ✅ | | ⬜ |
| Usuarios lista (Admin) | ✅ | | ⬜ |
| Usuarios CRUD (Admin) | ✅ | | ⬜ |
| Configuración | ✅ | | ⬜ |
| Cerrar sesión / salir invitado | ✅ | | ⬜ |
| Bottom nav | ✅ | | ⬜ |
| Rotación | ✅ | | ⬜ |

### Criterios de Severidad y Prioridad

**Severidad** (impacto técnico del defecto):

| Nivel | Definición | Ejemplo |
|-------|------------|---------|
| **Crítica** | Bloquea el uso, pérdida/corrupción de datos, fallo de seguridad o crash total | Login no funciona; datos expuestos; la app crashea al abrir |
| **Alta** | Funcionalidad principal rota sin workaround | El CRUD de productos no guarda; el catálogo no carga |
| **Media** | Funcionalidad secundaria afectada o workaround disponible | La búsqueda filtra mal; mensaje de error incorrecto |
| **Baja** | Cosmético, texto, alineación, mejora menor | Color de un botón fuera de tema; tilde faltante |

**Prioridad** (urgencia de resolución):

| Nivel | Definición |
|-------|------------|
| **P1** | Resolver antes del release; obligatorio |
| **P2** | Resolver en el sprint actual si es posible |
| **P3** | Backlog; resolver cuando haya disponibilidad |

> Regla: un defecto **Crítico** siempre es **P1**. Un defecto **Bajo** normalmente es **P3**.

### Observaciones y Bugs

| ID | Descripción | Severidad | Prioridad | Estado |
|----|-------------|-----------|-----------|--------|
| | | | | |

---

## 3. Testing de Estrés Básico

| Prueba | Descripción | Resultado esperado | Evidencia |
|--------|-------------|-------------------|-----------|
| Scroll rápido | 50+ swipes seguidos en RecyclerView | Sin lag, sin crash | Video/Captura |
| Búsqueda rápida | Escribir/borrar 20 veces en 10s | Debounce funciona, sin ANR | Video |
| Rotación repetida | 10 rotaciones seguidas | Mantiene estado, sin leak | Captura |
| Navegación cíclica | Main → Catálogo → Formulario → Main x10 | Sin stack overflow | Captura |
| Login/logout | 5 ciclos completos | Limpieza correcta de token | Captura |

---

## 4. Ciberseguridad (CS-01)

Caso de prueba de seguridad **CS-01 - Acceso a endpoints protegidos sin autenticación** en la página [Ciberseguridad](Ciberseguridad).

Incluye: 401 sin token, 200 con token admin, 403 con token empleado, refresh rotativo + blacklist, limpieza de token al logout.

---

## 5. Análisis de Resultados

| Métrica | Valor |
|---------|-------|
| Casos exploratorios pasados | /19 |
| Casos regresión pasados | /14 |
| Casos estrés pasados | /5 |
| Bugs críticos | 0 |
| Bugs mayores | 0 |
| Bugs menores | 0 |
| **Estado general** | 🟢/🟡/🔴 |
