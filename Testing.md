# Testing — Librería Nazareth (App Móvil)

## 1. Enfoque y niveles de testing

| Nivel | Qué valida | Herramienta | Cantidad | Estado |
|-------|------------|-------------|----------|--------|
| **Unidad (JVM)** | Lógica aislada: validadores, ViewModels, modelos de datos | JUnit 4 + Mockito | **24 @Test** | ✅ Hecho (≥15) |
| **Integración (red)** | Que la capa Retrofit llame bien a la API (con servidor mock) | Retrofit + MockWebServer | **5** | ✅ Hecho |
| **API** | Endpoints reales del backend: auth, CRUD, autorización, negocio | Postman + Newman | **1 colección / 71 aserciones** | ✅ Hecho |
| **Sistema (UI)** | Flujos en pantalla | Espresso + AccessibilityChecks | **5 tests** (1 login + 4 accessibility) | ✅ Hecho |
| **Sistema (permisos)** | Permiso de cámara (escáner) | UI Automator | 1 | ⬜ Pendiente |
| **E2E** | De punta a punta, multi-dispositivo | Appium | 1 | ⬜ Pendiente |
| **Cobertura** | % de código ejercitado por los tests | JaCoCo | — | ✅ Reporte generado |

---

## 2. Herramientas

| Herramienta | Tipo | Para qué | Estado |
|-------------|------|----------|--------|
| **JUnit 4** | Unit | Tests JVM (`app/src/test`) | ✅ 24 tests |
| **Mockito** | Unit | Mocks de dependencias (p. ej. ApiService en ViewModels) | ✅ |
| **MockWebServer** | Integración | Simula el backend para probar Retrofit sin BD | ✅ |
| **Postman** | API | Diseño y ejecución de pruebas contra la API real | ✅ Colección v2.1 |
| **Newman** | API (CLI)** | Corre la colección de Postman por línea de comandos (CI) | ✅ 71/71 |
| **JaCoCo** | Cobertura** | Mide qué % de código ejercitan los tests | ✅ Reporte HTML/XML |
| **Espresso** | Sistema/UI** | Flujos en pantalla (Activities) | ✅ Hecho |
| **UI Automator** | Sistema/UI** | Permisos de sistema (cámara) |⬜ Pendiente |
| **Appium** | E2E** | Multiplataforma, multi-dispositivo | ⬜ pendiente |

> **Cómo generar la cobertura:**
> ```
> ./gradlew testDebugUnitTest jacocoTestReport
> ```
> Reporte: `app/build/reports/jacoco/jacocoTestReport/html/index.html` (+ `jacocoTestReport.xml`).

---

## 3. Plan de Pruebas y Casos de Prueba (RTM)

- [Plan de Prueba Inicial — Documento](https://docs.google.com/document/d/1JcUbMkZmg2cPJhOaPDflXKxycdsCUPsq/edit?usp=sharing&rtpof=true&sd=true)
- [Casos de Prueba — Planilla (Google Sheets)](https://docs.google.com/spreadsheets/d/1DGtWXxexB-Unw5-6WcByApjisNjhSKI-/edit?usp=sharing&rtpof=true&sd=true)

---

## 4. Entorno y datos de prueba

| Ítem | Valor |
|------|-------|
| Backend (producción/QA) | `https://librerianazareth.alwaysdata.net` |
| Colección Postman | `tests/api/librerianazareth.postman_collection.json` |
| Entorno Postman | `tests/api/librerianazareth.dev.postman_environment.json` |
| Reporte Newman | `tests/api/resultado-newman.json` |

**Usuarios QA (datos de prueba):**

| Rol | Email | Contraseña |
|-----|-------|------------|
| Admin | `ana@libreria.com` | `admin123` |
| Empleado (alt) | `juan@librerianazareth.com` | `empleado123` |

---

## 5. Automatización de pruebas (Sprint 2)

### 5.1 Unidad (JVM) — 24 @Test ✅

| Clase | Tests | Qué cubre |
|-------|-------|-----------|
| `PasswordValidatorTest` | 8 | Política de contraseña (≥8, letra, número, especial) |
| `LoginValidatorTest` | 7 | Validación de email/contraseña en login |
| `ProductoApiTest` | 5 | Contrato del modelo `Producto` + red (ver 5.2) |
| `LoginViewModelTest` | 4 | Lógica de login con Mockito (¿mínimo 15? ✅) |

> **Mínimo exigido: 15 tests JVM → alcanzados (24).**

### 5.2 Integración de red — 5 ✅

En `ProductoApiTest.java`, con **MockWebServer**: verifica que la capa Retrofit arme bien las peticiones a `/api/productos/` (listado, detalle, alta, edición, borrado) sin tocar el backend real.

### 5.3 API (Postman/Newman) — 71/71 ✅

| Ítem | Resultado |
|------|-----------|
| Colección | `librerianazareth.postman_collection.json` (v2.1) |
| Carpetas | Auth, Productos, Rubros, Marcas, Usuarios, Ventas, Cleanup |
| Requests | 28 |
| Aserciones | **71 / 71 OK — 0 fallos** |
| Tiempo medio | 655 ms (SLA < 5000 ms ✅) |
| Fecha corrida | 13/10/2026 |

Cómo correrlo:
```bash
newman run tests/api/librerianazareth.postman_collection.json \
  -e tests/api/librerianazareth.dev.postman_environment.json \
  --reporters "cli,json"
```
*(En PowerShell las comillas del `--reporters` son obligatorias.)*

### 5.4 UI automatizada (instrumentados) + pendientes

**Implementado (`app/src/androidTest/`, 5 tests):**
- `LoginTest` (1) — flujo crítico login (Espresso + POM `LoginScreen/MainScreen`).
- `LoginAccessibilityTest`, `MainAccessibilityTest`, `CatalogoAccessibilityTest`, `RegistroAccessibilityTest` (4) — `AccessibilityChecks`.

| Pendiente | Herramienta | Responsable | Nota |
|-----------|-------------|-------------|------|
| Permiso cámara (escáner) | UI Automator | — | **Obligatorio** |
| E2E multi-dispositivo | Appium | — | **Obligatorio** |
---

## 6. Cobertura de código — JaCoCo

**Configuración:** plugin `jacoco` (toolVersion `0.8.11`) en `app/build.gradle`, con task `jacocoTestReport`. *Se evitó `enableUnitTestCoverage` porque entra en conflicto con el plugin y deja la cobertura en 0%.*

**Reporte generado** (`app/build/reports/jacoco/jacocoTestReport/`):

| Métrica | Valor |
|---------|-------|
| Instrucciones | **4,5 %** (369 / 8.217) |
| Ramas (branches) | 8,2 % |
| Líneas | 4,3 % |
| Métodos | 6,2 % |
| Clases | 12 % (9 / 75) |

**Clases con cobertura (con tests):**

| Clase | Cobertura |
|-------|-----------|
| `PasswordValidator` | 100 % |
| `LoginViewModel` | 100 % |
| `LoginValidator` | 88,7 % |
| `ProductoResponse` | 60 % |
| `Producto` | 5,4 % |

**Clases en 0 % (sin tests):** todas las Activities (`VentaActivity`, `FormularioCatalogoActivity`, `CatalogoActivity`, `VentasActivity`, `FormularioUsuarioActivity`, `RegistroActivity`, `UsuariosActivity`, `LoginActivity`, `MainActivity`). Esto es **esperable**: la base de UI con Espresso/AccessibilityChecks ya existe (ver 5.4); faltan más flujos y cubrir permisos/E2E (UI Automator/Appium) para aumentar cobertura.

> **Lectura:** el % es bajo porque la mayor parte del código son Activities de UI aún no testeadas. La **lógica de negocio y validadores** (lo crítico para reglas y seguridad) sí está bien cubierta.

---

## 7. Testing Exploratorio

### Objetivo
Validar los flujos principales de la app sin scripts predefinidos, explorando comportamientos esperados y edge cases.

| # | Flujo | Qué verificar | 
|---|-------|---------------|
| 1 | Login válido | Ingreso con credenciales correctas → MainActivity|
| 2 | Login inválido | Credenciales erróneas → mensaje de error |
| 3 | Registro público | Registro exitoso → auto-login; duplicado → error | 
| 4 | Modo invitado | "Entrar como invitado" → Main (sin Usuarios/Agregar/Ventas) | 
| 5 | Catálogo - Lista | Carga productos desde API, paginación | 
| 6 | Catálogo - Búsqueda | Filtro por nombre/código en tiempo real | 
| 7 | Catálogo - Escáner | Escanear código → autocompleta búsqueda | 
| 8 | Catálogo - Crear | FAB → Formulario → Guardar → aparece en lista | 
| 9 | Catálogo - Editar | Click "Editar" → Formulario prellenado → Guardar | 
| 10 | Catálogo - Eliminar | Click "Eliminar" → Diálogo confirmación → desaparece | 
| 11 | Ventas - Carrito | Agregar/modificar/eliminar items | 
| 12 | Ventas - Verificación stock | Stock insuficiente → bloqueado | 
| 13 | Ventas - Registro | Confirmar → POST /api/ventas/ → descuenta stock | 
| 14 | Ventas - Lista | Filtro hoy/mes + paginación + detalle modal | 
| 15 | Usuarios - CRUD (Admin) | Lista, crear, editar, eliminar con validaciones | 
| 16 | Configuración | Acceso + opciones + cerrar sesión / salir invitado |
| 17 | Contacto | Acceso y visualización | 
| 18 | Rotación de pantalla | En cada Activity: rotar → no crashea, mantiene estado | 
| 19 | Bottom nav | Cambiar tabs → Activities correctas | 

### Hallazgos exploratorios
> _Completar durante testing_

---

## 8. Testing de Regresión

### Checklist post-merge

| Funcionalidad | Check | 
|---------------|-----------------|
| Login | ✅ | 
| Registro público | ✅ | 
| Modo invitado | ✅ | 
| Catálogo lista | ✅ | 
| Catálogo búsqueda | ✅ |
| Catálogo escáner | ✅ | 
| Catálogo CRUD | ✅ | 
| Ventas carrito/registro/lista | ✅ |
| Usuarios lista (Admin) | ✅ | 
| Usuarios CRUD (Admin) | ✅ | 
| Configuración | ✅ | 
| Cerrar sesión / salir invitado | ✅ | 
| Bottom nav | ✅ | 
| Rotación | ✅ | 

---

## 9. Testing de Estrés Básico

| Prueba | Descripción | Resultado esperado |
|--------|-------------|-------------------|
| Scroll rápido | 50+ swipes seguidos en RecyclerView | Sin lag, sin crash |
| Búsqueda rápida | Escribir/borrar 20 veces en 10s | Debounce funciona, sin ANR | 
| Rotación repetida | 10 rotaciones seguidas | Mantiene estado, sin leak | 
| Navegación cíclica | Main → Catálogo → Formulario → Main x10 | Sin stack overflow | 
| Login/logout | 5 ciclos completos | Limpieza correcta de token | 

---

## 10. Ciberseguridad (CS-01)

Caso de prueba de seguridad **CS-01 — Acceso a endpoints protegidos sin autenticación** en la página [Ciberseguridad](Ciberseguridad).

Incluye: 401 sin token, 200 con token admin, 403 con token empleado, refresh rotativo + blacklist, limpieza de token al logout.

---

## 11. Gestión de defectos

### Severidad y prioridad

**Severidad** (impacto técnico):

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

### Defectos encontrados (Sprint 2)

Registro completo en `testing/Bugs.md` (formato Kanban). Destacados por la automatización de API:

| ID | Descripción | Severidad | Prioridad | Estado |
|----|-------------|-----------|-----------|--------|
| **API-01** | `DELETE /api/productos/{id}/` devuelve **500** si el producto tiene ventas (debería 409 Conflict) | Alta | P2 | Abierto |
| **API-02** | `POST /api/auth/usuarios/create/` no devuelve `id` ni `role` (solo username/email/nombre/apellido) | Media | P3 | Abierto |
| SEC-PASS-01 | Política de contraseña débil | Crítica | P1 | Cerrado (commit `0068854`) |
| SEC-AUD-01 | Falta auditoría de accesos | Alta | P2 | En tratamiento |
| BUG02-US13 | *(ver `Bugs.md`)* | — | — | — |

---

## 12. Análisis de resultados (consolidado)

| Métrica | Resultado | Mínimo exigido |
|---------|-----------|----------------|
| Tests unitarios JVM | **24** | 15 |
| Tests integración de red | **5** | 5 |
| Colecciones API (Postman) | **1** (v2.1) | 1 |
| Aserciones API (Newman) | **71 / 71 OK** (28 requests) | — |
| Tiempo medio API | 655 ms (< 5000 ms) | < 5000 ms |
| Cobertura JaCoCo (instrucciones) | 4,5 % | — |
|Tests instrumentados (Espresso/Accessibility) | **5** | 1 |
| Appium E2E | 0 / 1 | 1 |
| Casos exploratorios | 0 / 19 | — |
| Bugs críticos abiertos | 0 | 0 |
| Bugs mayores abiertos | 2 (API-01, API-02) | — |
|🟡 API/UI base automatizada ✅ / faltan UI Automator (cámara) y Appium E2E.| -|

---

## 13. Interrelación con otras materias

| Materia | Relación con Testing |
|---------|----------------------|
| **Ciberseguridad** | Los casos de seguridad (CS-01, contraseñas, JWT) se verifican en las pruebas de API y unitarias. Ver [Ciberseguridad](Ciberseguridad). |
| **Programación** | Los tests cubren el código que produce Programación; los defects se devuelven como bugs/commits. |
| **Proyecto** | El plan de pruebas y el RTM alimentan la documentación del proyecto y las evidencias del sprint. |

---

## 14. Reparto de responsabilidades

| Integrante | Responsabilidad en Testing |
|------------|----------------------------|
| **Anabella Medrano** (Líder QA) | AUT-API (colección Postman/Newman), JaCoCo, planillas de test cases, Wiki Testing, IEEE830, evidencias, legal RGPD, guion de video |
| **Claudia Farias** | ACC (accesibilidad), dependency scanning, planilla de Contacto |
| **Jesica Aramayo** | AUT-UI (Espresso, `app/src/androidTest/`) |
| **Sofía Ledesma** | Merge a `main`, Release, CI/CD, throttling, retención de logs |

> **Bloqueantes para cerrar el testing:** dispositivo/emulador conectado para Espresso, UI Automator y Appium; y el **merge a `main`** (la app está ~118–126 commits y el backend ~30 commits por delante de `main`).
