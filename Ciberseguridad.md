# Ciberseguridad — Librería Nazareth (App Móvil)

## 1. Plan de Seguridad (Sprint 1)

Como equipo de desarrollo evaluamos la situación del Backend creado para la aplicación web, teniendo en cuenta los principios de Ciberseguridad aprendidos.

* [Documento Análisis Ciberseguridad](https://docs.google.com/document/d/1pJw1gRF8hohDMWyIpVghrFl33tv-2ilD/edit?usp=sharing&ouid=100361167252536005806&rtpof=true&sd=true)
* [Plan de seguridad - Libreria Nazareth](https://docs.google.com/document/d/17-b_JR7D_-09cEDWjcyPYoD5K7b_Va3JWkfUSs6Qayg/edit?usp=sharing)

**Alcance:** aplicación móvil (frontend y backend), base de datos, repositorio de código (GitHub), comunicaciones (API, red) y dispositivos de usuarios.

### Metodología: del requerimiento a la política

| Requerimiento de Usuario | Política No Solicitada pero Esencial | Justificación (Buena Práctica) |
|--------------------------|--------------------------------------|--------------------------------|
| **R01: Login con email/password** | **Política de contraseñas fuertes** (mín 8 chars, letra, número, especial) | Previene credential stuffing y brute force |
| | **Hash PBKDF2** (nunca texto plano) | Estándar OWASP; protege si la BD se filtra |
| | **Logging de intentos fallidos** | Detección de fuerza bruta y auditoría |
| **R02: JWT para sesión** | **Expiración access token ≤ 1 hora** | Ventana corta si el token es robado |
| | **Refresh token rotativo** | Detecta uso concurrente (token theft) |
| | **Tokens en almacenamiento cifrado** (EncryptedSharedPreferences) | Protege ante dispositivo rooted |
| **R03: CRUD Productos (Admin)** | **Validación estricta en servidor** (nunca confiar en el cliente) | Inyección / datos inválidos |
| | **Autorización por rol en cada endpoint** (no solo UI) | Broken Access Control (A01) |
| | **No exponer password en respuestas GET** | Information leakage |
| **R04: Gestión Usuarios (Admin)** | **No auto-asignación de rol Admin** | Escalada de privilegios |
| | **Auditoría: log de alta/edición/eliminación** | Trazabilidad y compliance |
| **R06: Comunicación API** | **Solo HTTPS + TLS 1.2/1.3 + certificate pinning** | MITM, sniffing, certificados fraudulentos |
| | **CORS restrictivo** | CSRF y exfiltración de datos |
| **R08: General** | **Gestión de secretos** (`.env`, nunca en el código) | Supply chain security |
| | **Logging de seguridad** (login fallido, acceso denegado) | Detección de incidentes, auditoría |
| | **No backup / cleartext bloqueado / ofuscación (minify)** | Protección de datos locales |

---

## 2. Políticas de Seguridad actualizadas: frecuencia y responsables

Cada política indica **cada cuánto se revisa** (por monitoreo, pruebas o auditoría) y **quién es responsable** de esa revisión.

| # | Política | Qué protege | Estado | Frecuencia de revisión | Responsable de revisión |
|---|----------|-------------|--------|------------------------|--------------------------|
| P1 | **Contraseñas robustas** | Cuentas de usuario | ✅ | Pruebas automáticas en cada build + revisión antes de merge a `main` | Ana (QA) |
| P2 | **Gestión de secretos** | Claves, tokens, credenciales | ✅ | Auditoría antes de cada merge a `main` | Todo el equipo, revisión final Scrum Master (Claudia) |
| P3 | **Autenticación JWT** | Sesión e identidad | ✅ | Revisión por sprint | Jesica |
| P4 | **Autorización por roles (RBAC)** | Acceso a funciones administrativas | ✅ | Revisión por sprint | Jesica |
| P5 | **Control de sesiones** | Sesiones activas y expiración | ✅ | Revisión por sprint | Jesica |
| P6 | **SSL/TLS + pinning** | Datos en tránsito | ✅ | Ante cambio de dominio/certificado (revisión trimestral) | Sofía |
| P7 | **Registro de accesos y auditoría** | Trazabilidad de eventos críticos | ✅ | Monitoreo semanal de logs | Sofía |
| P8 | **Protección de datos locales** | Tokens en el dispositivo | ✅ | Revisión por release | Ana |

### P1 — Contraseñas robustas
- **Regla:** mínimo 8 caracteres, con **letra + número + al menos un carácter especial**.
- **Implementación:** backend `usuarios/validators.py` (`RobustPasswordValidator`) registrado en `AUTH_PASSWORD_VALIDATORS`; `min_length=8` + `validate_password()` en el serializer. App: `security/PasswordValidator.java` en `RegistroActivity` y `FormularioUsuarioActivity`.
- **Revisión:** pruebas automáticas (`PasswordValidatorTest`, 8 casos) en cada build; verificación manual antes de cada merge a `main`.
- **Responsable:** Ana.

### P2 — Gestión de secretos
- **Regla:** ninguna credencial en el código; todo por variables de entorno.
- **Implementación:** `SECRET_KEY`, `DB_USER/PASSWORD`, `ALLOWED_HOSTS` y CORS se leen con `os.getenv()`; `.env` está en `.gitignore`; se versiona solo `.env_modelo`. La app usa `local.properties` (no versionado) para el `API_BASE_URL`.
- **Revisión (auditoría):** antes de cada merge a `main` se revisa que no haya secretos agregados.
- **Responsable:** todo el equipo, con revisión final del Scrum Master.

### P3 — Autenticación JWT
- **Regla:** autenticación por tokens JWT firmados con expiración acotada.
- **Implementación:** SimpleJWT — `ACCESS_TOKEN_LIFETIME = 1 h`, `REFRESH_TOKEN_LIFETIME = 1 día`, `ROTATE_REFRESH_TOKENS = True`. La app envía `Authorization: Bearer <token>` con `AuthInterceptor`.
- **Revisión:** revisión por sprint (parte del video de autenticación).
- **Responsable:** Jesica.

### P4 — Autorización por roles (RBAC)
- **Regla:** dos roles — **Administrador** y **Empleado**. El Empleado accede solo a funciones de lectura; las acciones destructivas y de gestión de usuarios son exclusivas del Administrador.
- **Implementación:** `usuarios/permissions.py` (`IsAdminUser`, `IsAdminOrReadOnly`); `permission_classes` en las vistas; el registro público fuerza rol **Empleado**. En la app, la UI oculta "Eliminar" si `!TokenManager.isAdmin()`.
- **Revisión:** revisión por sprint.
- **Responsable:** Jesica.

### P5 — Control de sesiones
- **Regla:** expiración acotada, renovación automática y cierre limpio.
- **Implementación:** access 1 h / refresh 1 día con rotación; `AuthInterceptor` renueva ante **401** y reintenta **una** vez; `SplashActivity` + `JwtUtils` validan la expiración al abrir; logout con `TokenManager.clear()`.
- **Revisión:** revisión por sprint.
- **Responsable:** Jesica.

### P6 — SSL/TLS + certificate pinning
- **Regla:** toda la comunicación con la API por HTTPS cifrado; se bloquea HTTP en claro.
- **Implementación:** `usesCleartextTraffic="false"`, `network_security_config.xml`, `TlsVersion.TLS_1_2`/`TLS_1_3` y `CertificatePinner` (SHA-256 de `librerianazareth.alwaysdata.net`). El backend agrega HSTS desde la plataforma.
- **Revisión:** ante cambio de dominio o certificado; revisión trimestral.
- **Responsable:** Sofía.

### P7 — Registro de accesos y auditoría
- **Regla:** toda acción crítica queda registrada con **fecha/hora, usuario, acción, recurso, resultado, IP y motivo**. Nunca se registran contraseñas ni tokens.
- **Implementación:** logger `seguridad` → consola + `Backend/logs/seguridad.log`; eventos: `login` (aceptado/rechazado), `registro_usuario`, `edicion_usuario`; además, el manejador global registra `401`/`403`.
- **Revisión (monitoreo):** revisión **semanal** de `logs/seguridad.log` (intentos fallidos, accesos denegados, errores 500).
- **Responsable:** Sofía.

### P8 — Protección de datos locales
- **Regla:** los tokens no se guardan en texto plano y no se permite backup.
- **Implementación:** `EncryptedSharedPreferences` (AES256-GCM / AES256-SIV); `android:allowBackup="false"`; `minifyEnabled`/`shrinkResources` en release; logging en `NONE` en release.
- **Revisión:** por release.
- **Responsable:** Ana.

---

## 3. Interrelación Ciberseguridad ↔ Proyecto

Relación entre los **requerimientos funcionales** del Proyecto Integrador II y las **políticas de seguridad implementadas**. La seguridad no fue solicitada explícitamente, pero forma parte de una práctica profesional.

| Requerimiento funcional | Política aplicada | Implementación del proyecto que demuestra la protección |
|--------------------------|-------------------|-----------------------------------------------------------|
| **RF-01** Registro de usuario con contraseña | P1 Contraseñas robustas | `RobustPasswordValidator` (backend) + `PasswordValidator` (app); `PasswordValidatorTest` |
| **RF-02** Inicio de sesión | P3 JWT + P5 Sesiones | SimpleJWT (1 h / 1 día, rotación) + `AuthInterceptor` + `JwtUtils` |
| **RF-03** Catálogo de productos (lectura) | P4 RBAC + P6 TLS | `IsAdminOrReadOnly`; HTTPS + pinning |
| **RF-04** Alta/edición/eliminación de productos | P4 RBAC | `IsAdminUser`; UI oculta acciones si no es admin |
| **RF-05** Gestión de usuarios (admin) | P4 RBAC + P7 Auditoría | Vistas con `IsAdminUser`; `_log_auditoria('edicion_usuario')` |
| **RF-06** Escaneo de código de barras | P4 RBAC + permisos de cámara | Permiso de cámara acotado; acciones de edición solo admin |
| **RF-07** Persistencia vía API REST | P6 TLS + P2 Secretos | `API_BASE_URL` en `local.properties`; `DB_*` y `SECRET_KEY` en `.env` |
| **RF-08** Acceso público (invitado) | P4 RBAC | El registro público fuerza rol **Empleado** (no auto-admin) |

Ejemplo (como pide la consigna): *"ningún requerimiento indica proteger la `SECRET_KEY` de Django, pero esta no debe quedar en el código"* → aquí se resuelve con `os.getenv('SECRET_KEY')` y `.env` en `.gitignore`.

---

## 4. Interrelación Ciberseguridad ↔ Programación

### 4.1 Autenticación (JWT) — elección y fundamentación

Se eligió **JWT (JSON Web Tokens)** mediante **djangorestframework-simplejwt** porque:

- Es **stateless**: el servidor no guarda sesión en memoria, ideal para una API consumida por una app móvil.
- Permite **access tokens de vida corta** (1 h) con **refresh rotativo** (1 día), reduciendo la ventana de exposición.
- Incluye **revocación/blacklist** del refresh y claims de rol, lo que habilita el **control de acceso por perfil**.
- Es el estándar de facto para APIs REST y ya estaba disponible en el stack Django.

**Implementación:** `SIMPLE_JWT` en `Backend/config/settings.py`; endpoints de login/refresh; la app guarda los tokens cifrados y los adjunta en cada petición con `AuthInterceptor`.

### 4.2 Autorización según perfiles y permisos

- Roles: **Administrador** y **Empleado** (grupos de Django).
- `IsAdminUser` / `IsAdminOrReadOnly` en `usuarios/permissions.py`, aplicados en las vistas.
- El **registro público** siempre crea un **Empleado**: un usuario común no puede autoasignarse Administrador.
- Un Empleado no puede eliminar productos/ventas ni listar usuarios; un Administrador sí.
- La app condiciona la UI con `TokenManager.isAdmin()` (defensa en profundidad, pero la autorización **real** está en el backend).

### 4.3 Integración segura app móvil ↔ backend

- Toda petición autenticada viaja con `Authorization: Bearer <access>`.
- La app gestiona la **renovación** ante 401 y, si el refresh falla, **redirige al login** sin mostrar datos protegidos.
- El transporte es **HTTPS con pinning**; se bloquea HTTP en claro.
- Los tokens viven cifrados en el dispositivo.

### 4.4 Registros, monitoreo y auditoría

Formato del registro (sin datos sensibles):

```
[fecha] INFO | usuario=<email> | accion=<login|registro_usuario|edicion_usuario>
         | recurso=<endpoint> | resultado=<aceptado|rechazado> | ip=<ip> | msg=<motivo>
```

- **Eventos registrados:** login aceptado, login rechazado (motivo: email inexistente / contraseña incorrecta / usuario inactivo), alta de usuario, edición de usuario, y accesos denegados 401/403.
- **No se registran** contraseñas, tokens ni datos privados innecesarios.
- **Monitoreo:** revisión **semanal** del archivo por Sofía. Alerta orientativa: >10 logins fallidos en 1 hora.
- **Auditoría:** revisión **mensual** de las acciones administrativas por Claudia (Scrum Master).
- **Retención:** mínima 6 meses.

---

## 5. Interrelación Ciberseguridad ↔ Testing

Al menos **1 caso de prueba por integrante**, basado en las políticas de seguridad, con su frecuencia y responsable.

| Caso | Verifica política | Responsable | Frecuencia | Resultado |
|------|-------------------|-------------|-----------|-----------|
| **TC-SEC-01** — Control de acceso por roles (RBAC) | P4 | Ana | Por release | NOT RUN |
| **TC-SEC-02** — Autenticación JWT (sin token / inválido / expirado) | P3, P5 | Jesica | Por release | NOT RUN |
| **TC-SEC-03** — Almacenamiento y transporte seguro (ofuscación, backup, HTTPS) | P6, P8 | Claudia | Por release | NOT RUN |
| **TC-SEC-04** — Registro: validación de contraseña y rol forzado | P1, P4 | Sofía | Cada build (auto) + por release | NOT RUN |

> Los casos completos (pasos, resultado esperado, evidencia) están en la **Planilla de Test Cases** y en la **Matriz de Trazabilidad** (ver [página Testing](Testing)).
>
> La validación de contraseña (**P1**) se automatizó en `PasswordValidatorTest` (8 casos, JVM).

---

## 6. Matriz de cobertura (estado real a Sprint 2)

Estado verificado del repositorio (no de la planificación). Leyenda: ✅ Hecho · ⚠️ Parcial · ❌ No implementado.

| Política / control | App | Backend | Responsable |
|--------------------|-----|---------|-------------|
| Contraseñas fuertes (validación cliente + servidor) | ✅ | ✅ | Ana |
| Hash PBKDF2 (nunca texto plano) | — | ✅ | Backend |
| JWT: expiración ≤ 1 h | — | ✅ | Jesica |
| Refresh token rotativo + blacklist | — | ✅ | Jesica |
| HTTPS obligatorio + TLS 1.2/1.3 | ✅ | ✅ | Sofía |
| Certificate pinning | ✅ | — | Ana |
| Bloqueo de cleartext + `network_security_config` | ✅ | — | Ana |
| `allowBackup=false` | ✅ | — | Ana |
| Ofuscación (`minify` + `shrinkResources`) | ✅ | — | Ana |
| Autorización por rol en cada endpoint | ✅ (UI) | ✅ | Jesica |
| Registro público fuerza rol Empleado | ✅ | ✅ | Ana |
| No exponer password en respuestas GET | — | ✅ | Backend |
| Tokens en `EncryptedSharedPreferences` | ✅ | — | Ana |
| Validación estricta en servidor | — | ✅ | Backend |
| CORS restrictivo | — | ✅ | Ana |
| Gestión de secretos (`.env` / `local.properties`) | ✅ | ✅ | Ana / Sofía |
| Logging de seguridad (login fallido, 401/403) | — | ✅ | Ana |
| Auditoría de altas/ediciones de usuario | — | ✅ | Ana |
| HSTS + headers de seguridad HTTP | — | ✅ | Plataforma (AlwaysData) |
| Rate limiting / throttling | ❌ | ❌ | Backend |
| Bloqueo temporal de cuenta | ❌ | ❌ | Backend |
| Dependency scanning (SCA) en CI | ❌ | ❌ | DevOps |
| Plan de respuesta a incidentes (runbook) | Documentado | — | Equipo |

---

## 7. Evidencia de implementación

### 7.1 HTTPS + HSTS

```bash
curl -I https://librerianazareth.alwaysdata.net/api/productos/
```
```
HTTP/2 401
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-frame-options: DENY
x-content-type-options: nosniff
referrer-policy: same-origin
```

**Redirección HTTP → HTTPS:**
```bash
curl -I http://librerianazareth.alwaysdata.net/api/productos/
```
```
HTTP/1.1 301 Moved Permanently
location: https://librerianazareth.alwaysdata.net/api/productos/
```

### 7.2 Autorización por rol

| Usuario | Endpoint | Resultado |
|---------|----------|-----------|
| Empleado | GET `/api/ventas/` | **403 Forbidden** |
| Admin | GET `/api/ventas/` | **200 OK** |
| Sin token | GET `/api/productos/` | **401 Unauthorized** |

### 7.3 Refresh token rotativo + blacklist

Refresh válido → devuelve **nuevo access + nuevo refresh** (rota). Refresh viejo (en blacklist) →:
```json
{"detail":"El token ha sido revocado","code":"token_not_valid"}
```

### 7.4 Contraseña robusta (P1)

`PasswordValidatorTest` — 8 casos (longitud, letra, número, carácter especial y borde de 8 caracteres) en verde en cada build de la app.

### 7.5 Registro de auditoría (P7)

`Backend/logs/seguridad.log` con entradas del tipo:
```
[2026-10-12 18:20:31] INFO | usuario=ana@librerianazareth.com | accion=login | recurso=/api/auth/login/ | resultado=aceptado | ip=190.x.x.x | msg=inicio de sesion exitoso
[2026-10-12 18:21:02] INFO | usuario=desconocido@x.com | accion=login | recurso=/api/auth/login/ | resultado=rechazado | ip=190.x.x.x | msg=email inexistente
```

### 7.6 Tokens cifrados en el dispositivo (P8)

Verificación con `adb` — los valores de `access_token`/`refresh_token` aparecen **cifrados** (EncryptedSharedPreferences, AES256), no legibles en texto plano.

---

## 8. Video explicativo (autenticación y autorización)

**Enlace:**

---

## 9. Aporte por integrante (commits y PRs)

### App móvil — [LibreriaNazarethAppMovil](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil)

| Integrante | Aporte | Commit |
|------------|--------|--------|
| **Ana** | Cifrado de tokens (EncryptedSharedPreferences) + renovación JWT + pinning TLS | [`636d98f`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/636d98f) |
| **Ana** | Protección de config Android (backup, cleartext, network config, minify) | [`a9dbefc`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/a9dbefc) |
| **Ana** | Política de contraseña robusta en registro y alta de usuarios | [`451f30c`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/451f30c) |
| **Ana** | Unitarias de `PasswordValidator` | [`0f7a421`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/0f7a421) |
| **Jesica** | `AuthInterceptor`: incluye el JWT en cada petición | [`2b5342d`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/2b5342d) |
| **Jesica** | `TokenManager` para tokens JWT | [`076a3cc`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/076a3cc) |
| **Jesica** | HTTPS, permiso de cámara, `network_security_config`, `allowBackup=false` | [`2458c8c`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/2458c8c) |
| **Jesica** | Validar expiración de token en `Splash` | [`c2926d8`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/c2926d8) |
| **Claudia** | Manejar sesión expirada (401) y sin permisos (403) | [`dff1ff1`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/dff1ff1) |
| **Sofía** | Ajustes de autenticación y gestión de usuarios | [`d119d74`](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil/commit/d119d74) |

### Backend — [LibreriaNazareth](https://github.com/Webstars-ispc/LibreriaNazareth)

| Integrante | Aporte | Commit |
|------------|--------|--------|
| **Ana** | Secretos por variables de entorno, CORS controlado y log de seguridad | [`f4333d3`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/f4333d3) |
| **Ana** | Política de contraseña robusta y auditoría de accesos | [`0068854`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/0068854) |
| **Ana** | Registro público con tokens y rol forzado | [`3cbec52`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/3cbec52) |
| **Ana** | `AbstractBaseUser` + `UsuarioManager` para seguridad | [`38d9922`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/38d9922) |
| **Jesica** | Expiración de sesión en 1 hora | [`29db62b`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/29db62b) |
| **Jesica** | Sistema de expiración de sesión con modal de extensión | [`371bcbf`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/371bcbf) |
| **Jesica** | Roles y CRUD de usuario admin | [`f3655af`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/f3655af) |
| **Claudia** | Vistas de roles | [`707f58d`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/707f58d) |
| **Franco** | `.env` agregado a `.gitignore` | [`754a84e`](https://github.com/Webstars-ispc/LibreriaNazareth/commit/754a84e) |

---

## 10. Controles pendientes (Sprint 3)

Documentados como riesgo (ver `Gestion_de_Riesgos` en la página de Testing):

- **Rate limiting / throttling** en login, refresh y registro (anti fuerza bruta / DoS).
- **Bloqueo temporal de cuenta** tras N intentos fallidos.
- **Dependency scanning (SCA)** en el pipeline (OWASP Dependency Check / Dependabot).
- **Cifrado de datos sensibles** en la base (`django-fernet-fields`).
- **Botón de arrepentimiento, RGPD y términos y condiciones**.
- **Pen test** y capacitación del equipo en OWASP Mobile Top 10.

### Plan de respuesta a incidentes

| Fase | Acción | Responsable |
|------|--------|-------------|
| Detección | Identificar el incidente (logs, alertas, reporte) | Sofía |
| Contención | Aislar el sistema afectado (bloquear IP, revocar tokens) | Ana |
| Erradicación | Corregir la causa (parche, cambio de credenciales) | Jesica |
| Recuperación | Restaurar servicio y verificar integridad | Jesica + Claudia |
| Lecciones aprendidas | Documentar en la Wiki y actualizar políticas | Equipo |
