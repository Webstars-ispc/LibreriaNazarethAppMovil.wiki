# Análisis de proyecto Web

Como equipo de desarrollo evaluamos la situación actual de nuestro Backend creado para la aplicación web, teniendo en cuenta los principios de Ciberseguridad aprendidos en estas semanas. Dejamos el documento acá:
[Documento Análisis Ciberseguridad](https://docs.google.com/document/d/1pJw1gRF8hohDMWyIpVghrFl33tv-2ilD/edit?usp=sharing&ouid=100361167252536005806&rtpof=true&sd=true)

# Plan de seguridad

Nuestro Plan de Seguridad establece las políticas, controles y buenas prácticas para proteger la información del proyecto incluyendo: datos de usuarios, código fuente, bases de datos, APIs y la infraestructura asociada.

Se basa en los principios de la Tríada CIA (Confidencialidad, Integridad y Disponibilidad) y en las buenas prácticas recomendadas por el curso "Introducción a la Ciberseguridad" de Cisco Networking Academy.

El alcance incluye:
* Aplicación móvil (frontend y backend)
* Base de datos
* Repositorio de código (GitHub)
* Comunicaciones (API, red)
* Dispositivos de los desarrolladores y usuarios

[Plan de seguridad - Libreria Nazareth](https://docs.google.com/document/d/17-b_JR7D_-09cEDWjcyPYoD5K7b_Va3JWkfUSs6Qayg/edit?usp=sharing)

---

## Políticas de Seguridad - Librería Nazareth App Móvil

### Metodología

| Requerimiento Usuario | Política No Solicitada pero Esencial | Justificación (Buena Práctica) |
|----------------------|--------------------------------------|--------------------------------|
| **R01: Login con email/password** | **Política de contraseñas fuertes** (mín 8 chars, mayúscula, número, especial) | Previene credential stuffing, brute force |
| | **Rate limiting en login** (máx 5 intentos/15 min) | Mitiga ataques de fuerza bruta |
| | **Bloqueo temporal de cuenta** tras 5 fallos | Protege contra enumeración de usuarios |
| | **Hash PBKDF2/bcrypt/Argon2** (nunca texto plano) | Estándar OWASP, protege si BD filtrada |
| **R02: JWT para sesión** | **Expiración access token ≤ 1 hora** | Ventana corta si token robado |
| | **Refresh token rotativo + revocable** | Detecta uso concurrente (token theft) |
| | **Tokens solo HTTPS + Secure + HttpOnly** | Previene XSS/MITM |
| | **Blacklist/refresh token revocation en logout** | Invalida sesión real en servidor |
| **R03: CRUD Productos (Admin)** | **Validación estricta servidor** (nunca confiar en cliente) | Inyección SQL/NoSQL, XSS almacenado |
| | **Autorización por rol en cada endpoint** (no solo UI) | Broken Access Control (A01) |
| | **Sanitización inputs** (nombre, descripción, código) | Previene stored XSS |
| | **Límites de tamaño payload** (ej. 5MB) | Previene DoS por payloads grandes |
| **R04: Gestión Usuarios (Admin)** | **Mismo hash PBKDF2 para passwords** | Consistencia seguridad |
| | **No exponer password en respuestas GET** | Information leakage |
| | **Auditoría: log quién creó/editó/eliminó** | Trazabilidad, compliance |
| | **No auto-asignación de rol Admin** | Escalada de privilegios |
| **R05: Catálogo público (Invitado)** | **Rate limiting público** (ej. 100 req/min/IP) | Previene scraping/DoS |
| | **Paginación obligatoria** (máx 10 items/página) | Evita memory exhaustion |
| | **Headers de seguridad** (CSP, HSTS, X-Frame-Options) | Hardening HTTP |
| **R06: Comunicación API** | **Solo HTTPS en producción** (HSTS preload) | MITM, sniffing |
| | **Certificate pinning** (opcional móvil) | Previene certs fraudulentos |
| | **CORS restrictivo** (solo dominios permitidos) | CSRF, data exfiltration |
| **R07: Almacenamiento local** | **No guardar tokens en SharedPreferences plano** (usa EncryptedSharedPreferences) | Extracción en rooted devices |
| | **No logs sensibles** (tokens, passwords, PII) | Filtración en logcat/crashlytics |
| **R08: General** | **Headers seguridad**: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin` | Defense in depth |
| | **Dependencias actualizadas** (SCA: OWASP Dependency Check) | Vulnerabilidades conocidas (CVE) |
| | **Secrets management** (no hardcodear API keys, BD passwords) | Supply chain security |
| | **Logging de seguridad** (login fallido, acceso denegado, cambios rol) | Detección incidentes, auditoría |
| | **Plan de respuesta a incidentes** (runbook) | Reduce MTTR |

---

## Matriz de Cobertura

| Política | Implementada App | Implementada Backend | Pendiente | Responsable |
|----------|------------------|---------------------|-----------|-------------|
| Contraseñas fuertes (validación cliente) | ✅ | ✅ | | Mobile/Backend |
| Rate limiting login | ❌ | ❌ | 🔴 | Backend |
| Hash PBKDF2/bcrypt | N/A | ✅ | | Backend |
| JWT expiración ≤1 hora | N/A | ✅ | | Backend |
| Refresh token rotativo + blacklist | N/A | ✅ | | Backend |
| HTTPS only + HSTS | ✅ | ✅ | | DevOps/Backend |
| Validación servidor estricta | ✅ | ✅ | | Backend |
| Autorización por rol endpoint | ✅ (UI) | ✅ | | Backend |
| Sanitización inputs | ⚠️ Parcial | ⚠️ Parcial | 🟡 | Mobile/Backend |
| No exponer passwords en GET | ✅ | ✅ | | Backend |
| Auditoría cambios usuarios | ❌ | ❌ | 🔴 | Backend |
| Rate limiting público | ❌ | ❌ | 🔴 | Backend |
| Headers seguridad HTTP | N/A | ✅ | | Backend/DevOps |
| EncryptedSharedPreferences | ❌ (SharedPreferences normal) | N/A | 🔴 | Mobile |
| No logs sensibles | ⚠️ (revisar) | ⚠️ (revisar) | 🟡 | Mobile/Backend |
| Dependency scanning | ❌ | ❌ | 🔴 | DevOps |
| Secrets management | ✅ (local.properties) | ✅ (.env) | | DevOps |
| Logging seguridad | ❌ | ❌ | 🔴 | Backend |
| Incident response plan | ❌ | ❌ | 🔴 | Equipo |

**Leyenda**: ✅ Hecho | ⚠️ Parcial/Revisar | ❌ No implementado | 🔴 Crítico | 🟡 Importante | ⬜ Pendiente verificación

---

## Evidencia de Implementación

### HTTPS + HSTS

**Verificación con `curl`:**

```bash
curl -I https://librerianazareth.alwaysdata.net/api/productos/
```

**Respuesta:**
```
HTTP/2 401
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-frame-options: DENY
x-content-type-options: nosniff
referrer-policy: same-origin
cross-origin-opener-policy: same-origin
```

**Redirección HTTP → HTTPS:**

```bash
curl -I http://librerianazareth.alwaysdata.net/api/productos/
```

**Respuesta:**
```
HTTP/1.1 301 Moved Permanently
location: https://librerianazareth.alwaysdata.net/api/productos/
```

### Autorización por rol

| Usuario | Endpoint | Resultado |
|---------|----------|-----------|
| Empleado | GET `/api/ventas/` | **403 Forbidden** |
| Admin | GET `/api/ventas/` | **200 OK** |
| Sin token | GET `/api/productos/` | **401 Unauthorized** |

### Refresh token rotativo + blacklist

**Refresh válido:**
```bash
curl -X POST https://librerianazareth.alwaysdata.net/api/auth/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh": "TOKEN_VALIDO"}'
```
**Respuesta:** nuevo `access` + nuevo `refresh` (rota).

**Refresh viejo (blacklisted):**
```bash
curl -X POST https://librerianazareth.alwaysdata.net/api/auth/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh": "TOKEN_VIEJO"}'
```
**Respuesta:**
```json
{"detail":"El token ha sido revocado","code":"token_not_valid"}
```

### Secrets management

Todas las credenciales se leen desde variables de entorno (`.env`) usando `os.getenv()`. **Ninguna credencial está hardcodeada en el código.**

---

## Políticas de Seguridad — Reformulación

### 1. Revisión y Actualización

| Aspecto | Definición |
|---------|------------|
| **Frecuencia de revisión** | Trimestral (cada 3 meses) |
| **Responsable** | Jesica Aramayo (Ciberseguridad) |
| **Aprobación** | Claudia Farias (Scrum Master) |
| **Documentación** | Cada revisión se registra en la Wiki con fecha y cambios |
| **Triggers de revisión extraordinaria** | Nuevo CVE crítico, incidente de seguridad, cambio de infraestructura |

### 2. Monitoreo

| Aspecto | Definición |
|---------|------------|
| **Qué se monitorea** | Logs de acceso, intentos fallidos de login, accesos denegados (403), errores 500 |
| **Herramientas** | Logs de AlwaysData, `django.request` logger, revisión manual semanal |
| **Frecuencia** | Revisión semanal de logs |
| **Responsable** | Sofia Ledesma |
| **Alertas** | Si hay >10 intentos fallidos de login en 1 hora → revisar |

### 3. Auditoría

| Aspecto | Definición |
|---------|------------|
| **Qué se audita** | Acciones de admin (crear/editar/eliminar productos, usuarios, ventas) |
| **Frecuencia** | Mensual |
| **Responsable** | Claudia Farias (Scrum Master) |
| **Auditoría de backups** | Sofia Ledesma (DevOps) |
| **Registro** | Log en la Wiki con fecha, acción, usuario, resultado |
| **Retención** | Mínimo 6 meses |

### 4. Responsables

| Rol | Responsable | Tareas |
|-----|-------------|--------|
| **Ciberseguridad** | Jesica Aramayo | Implementar políticas, monitoreo, revisión trimestral |
| **Scrum Master** | Claudia Farias | Aprobar políticas, auditoría mensual |
| **Backend** | Jesica Aramayo | Mantener `settings.py`, migraciones, permisos |
| **Mobile** | Anabella Medrano | Seguridad en app (EncryptedSharedPreferences, logs) |
| **DevOps** | Sofia Ledesma | Secrets management, HTTPS, headers |

### 5. Plan de Respuesta a Incidentes

| Fase | Acción | Responsable |
|------|--------|-------------|
| **Detección** | Identificar el incidente (logs, alertas, reporte) | Sofia |
| **Contención** | Aislar el sistema afectado (bloquear IP, revocar tokens) | Ana |
| **Erradicación** | Corregir la causa (parche, cambio de credenciales) | Jesica |
| **Recuperación** | Restaurar servicio, verificar integridad | Jesica + Clau |
| **Lecciones aprendidas** | Documentar en Wiki, actualizar políticas | Equipo |

---

## Caso de Prueba de Ciberseguridad: CS-01

### Acceso a endpoints protegidos sin autenticación

**Objetivo**: Verificar que la API rechaza requests a endpoints protegidos cuando no hay token JWT válido.

**Clasificación**: Prueba de autenticación/autorización | Severidad: Crítica | OWASP A01:2021

### Pasos de Prueba

| Paso | Acción | Resultado Esperado | Estado |
|------|--------|-------------------|--------|
| 1 | Logout de la app (borrar token local) | Token limpiado de SharedPreferences | ✅ |
| 2 | Intentar GET `/api/productos/` sin header Authorization | **401 Unauthorized** | ✅ |
| 3 | Intentar POST `/api/productos/` sin token | **401 Unauthorized** | ✅ |
| 4 | Intentar GET `/api/usuarios/` sin token | **401 Unauthorized** | ✅ |
| 5 | Intentar DELETE `/api/productos/1/` sin token | **401 Unauthorized** | ✅ |
| 6 | Login válido → obtener token | Token JWT válido en respuesta | ✅ |
| 7 | Con token válido → GET `/api/productos/` | **200 OK** + lista productos | ✅ |
| 8 | Con token usuario no-admin → GET `/api/ventas/` | **403 Forbidden** | ✅ |

### Evidencia

- ✅ Request/Response 401 sin token
- ✅ Request/Response 200 con token admin
- ✅ Request/Response 403 con token empleado
- ✅ Refresh token rotativo probado
- ✅ Refresh token blacklisted probado

### Criterios de Aceptación

- [x] Sin token → 401 en todos endpoints protegidos
- [x] Token inválido/expirado → 401
- [x] Token válido → 200 en endpoints permitidos
- [x] Usuario sin rol admin → 403 en `/api/ventas/`
- [x] Token se limpia al logout

## Caso de Prueba de Ciberseguridad: TC-SEC-01

### Tokens JWT guardados cifrados en el dispositivo

**Objetivo**: Verificar que la app móvil almacena los tokens JWT en SharedPreferences cifradas (EncryptedSharedPreferences, AES256-GCM) y no en texto plano.

**Clasificación**: Prueba de almacenamiento seguro | Severidad: Crítica | OWASP A08:2021 - Software and Data Integrity Failures

### Pasos de Prueba

| Paso | Acción | Resultado Esperado | Estado |
|------|--------|--------------------|--------|
| 1 | Iniciar sesión en la app con credenciales válidas | Login OK + se guardan access y refresh token | ✅ |
| 2 | `adb exec-out run-as com.ispc.librerianazareth ls shared_prefs/` | Existe el archivo `auth_prefs.xml` | ✅ |
| 3 | `adb exec-out run-as com.ispc.librerianazareth cat shared_prefs/auth_prefs.xml` | El archivo se abre y muestra las claves | ✅ |
| 4 | Inspeccionar el valor de `access_token` en el archivo | El valor está **cifrado** (no legible en texto plano) | ✅ |

### Resultado Obtenido

La app actual (`com.ispc.librerianazareth`, con EncryptedSharedPreferences) almacena los tokens de forma cifrada:
```
<map>
    <string name="AXBDLkV+Soz+mX1smGGhoVPOjMvRSZCZWA==">AXh4aFJGPUQwMByAnDsZOVR5bMED...base64 cifrado...</string>
    <string name="__androidx_security_crypto_encrypted_prefs_key_keyset__">12a90179c1f33b36...</string>
    <string name="__androidx_security_crypto_encrypted_prefs_value_keyset__">12880179b6e674e3...</string>
</map>
```

### Evidencia

![Captura auth_prefs.xml cifrado](https://i.postimg.cc/d14D5BtC/2026-10-09-(14).png)

### Criterios de Aceptación

- [x] Los valores de los tokens no son legibles en el archivo
- [x] Los nombres de las claves están cifrados (EncryptedSharedPreferences)
- [x] El archivo solo es accesible vía `run-as` (usuarios con permiso)

---

## Conclusiones y Recomendaciones

### Implementadas ✅

1. **HTTPS obligatorio + HSTS** - Tokens viajan encriptados
2. **Autorización real en backend por rol** - Empleado no puede listar ventas
3. **Refresh token rotativo + blacklist** - Detecta token theft
4. **Secrets management** - Credenciales en `.env`
5. **Headers de seguridad HTTP** - X-Frame-Options, X-Content-Type-Options, etc.

### Pendientes (Sprint 3)

6. **Rate limiting login + endpoints públicos** - Sin esto, brute force/DoS trivial
7. **EncryptedSharedPreferences para tokens** - En Android rooted, SharedPreferences se lee fácil
8. **Auditoría de acciones admin** - Trazabilidad
9. **Dependency scanning en CI** - Detecta CVE automáticamente
10. **Logging de seguridad** - Detección de incidentes
11. **Plan de respuesta a incidentes** - Runbook documentado

### Buenas prácticas continuas

- Code review enfocado en seguridad (checklist OWASP MASVS)
- Pen test anual
- Capacitación equipo en OWASP Mobile Top 10