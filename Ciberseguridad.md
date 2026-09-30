# Analisis de proyecto Web
Como equipo de desarrollo evaluamos la situacion actual de nuestro Backend creado para la aplicacion web, teniendo en cuenta los principios de Ciberseguridad aprendidos en estas semanas. Dejamos el documento acá:
[Documento Analisis Ciberseguridad](https://docs.google.com/document/d/1pJw1gRF8hohDMWyIpVghrFl33tv-2ilD/edit?usp=sharing&ouid=100361167252536005806&rtpof=true&sd=true)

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

## Políticas de Seguridad - Librería Nazareth App Móvil

### Metodología

| Requerimiento Usuario | Política No Solicitada pero Esencial | Justificación (Buena Práctica) |
|----------------------|--------------------------------------|--------------------------------|
| **R01: Login con email/password** | **Política de contraseñas fuertes** (mín 8 chars, mayúscula, número, especial) | Previene credential stuffing, brute force |
| | **Rate limiting en login** (máx 5 intentos/15 min) | Mitiga ataques de fuerza bruta |
| | **Bloqueo temporal de cuenta** tras 5 fallos | Protege contra enumeración de usuarios |
| | **Hash bcrypt/Argon2** (nunca texto plano) | Estándar OWASP, protege si BD filtrada |
| **R02: JWT para sesión** | **Expiración access token ≤ 15 min** | Ventana corta si token robado |
| | **Refresh token rotativo + revocable** | Detecta uso concurrente (token theft) |
| | **Tokens solo HTTPS + Secure + HttpOnly** | Previene XSS/MITM |
| | **Blacklist/refresh token revocation en logout** | Invalida sesión real en servidor |
| **R03: CRUD Productos (Admin)** | **Validación estricta servidor** (nunca confiar en cliente) | Inyección SQL/NoSQL, XSS almacenado |
| | **Autorización por rol en cada endpoint** (no solo UI) | Broken Access Control (A01) |
| | **Sanitización inputs** (nombre, descripción, código) | Previene stored XSS |
| | **Límites de tamaño payload** (ej. 1MB) | Previene DoS por payloads grandes |
| **R04: Gestión Usuarios (Admin)** | **Mismo hash bcrypt para passwords** | Consistencia seguridad |
| | **No exponer password en respuestas GET** | Information leakage |
| | **Auditoría: log quién creó/editó/eliminó** | Trazabilidad, compliance |
| | **No auto-asignación de rol Admin** | Escalada de privilegios |
| **R05: Catálogo público (Invitado)** | **Rate limiting público** (ej. 100 req/min/IP) | Previene scraping/DoS |
| | **Paginación obligatoria** (máx 50 items/página) | Evita memory exhaustion |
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
| Hash bcrypt/Argon2 | N/A | ⬜ | 🟡 | Backend |
| JWT expiración ≤15min | N/A | ⬜ | 🟡 | Backend |
| Refresh token rotativo | N/A | ⬜ | 🟡 | Backend |
| HTTPS only + HSTS | ❌ (dev HTTP) | ❌ | 🔴 | DevOps/Backend |
| Validación servidor estricta | Parcial | ⬜ | 🟡 | Backend |
| Autorización por rol endpoint | ❌ (solo UI) | ⬜ | 🔴 | Backend |
| Sanitización inputs | Parcial | ❌ | 🟡 | Mobile/Backend |
| No exponer passwords en GET | ✅ (RegisterRequest) | ⬜ | 🟡 | Backend |
| Auditoría cambios usuarios | ❌ | ❌ | 🔴 | Backend |
| Rate limiting público | ❌ | ❌ | 🔴 | Backend |
| Headers seguridad HTTP | ❌ | ❌ | 🔴 | Backend/DevOps |
| EncryptedSharedPreferences | ❌ (SharedPreferences normal) | N/A | 🔴 | Mobile |
| No logs sensibles | ⚠️ (revisar) | ⬜ | 🟡 | Mobile/Backend |
| Dependency scanning | ❌ | ❌ | 🔴 | DevOps |
| Secrets management | ❌ (local.properties) | ❌ | 🔴 | DevOps |
| Logging seguridad | ❌ | ❌ | 🔴 | Backend |
| Incident response plan | ❌ | ❌ | 🔴 | Equipo |

**Leyenda**: ✅ Hecho | ⚠️ Parcial/Revisar | ❌ No implementado | 🔴 Crítico | 🟡 Importante | ⬜ Pendiente verificación

---

## Caso de Prueba de Ciberseguridad: CS-01

### Acceso a endpoints protegidos sin autenticación

**Objetivo**: Verificar que la API rechaza requests a endpoints protegidos cuando no hay token JWT válido.

**Clasificación**: Prueba de autenticación/autorización | Severidad: Crítica | OWASP A01:2021

### Pasos de Prueba

| Paso | Acción | Resultado Esperado |
|------|--------|-------------------|
| 1 | Logout de la app (borrar token local) | Token limpiado de SharedPreferences |
| 2 | Intentar GET `/api/productos/` sin header Authorization | **401 Unauthorized** |
| 3 | Intentar POST `/api/productos/` sin token | **401 Unauthorized** |
| 4 | Intentar GET `/api/usuarios/` sin token | **401 Unauthorized** |
| 5 | Intentar DELETE `/api/productos/1/` sin token | **401 Unauthorized** |
| 6 | Login válido → obtener token | Token JWT válido en respuesta |
| 7 | Con token válido → GET `/api/productos/` | **200 OK** + lista productos |
| 8 | Con token usuario no-admin → GET `/api/usuarios/` | **403 Forbidden** (si endpoint requiere admin) |

### Evidencia Requerida
- Request/Response 401 sin token (captura Postman/curl + logs)
- Request/Response 200 con token (captura)
- Request/Response 403 sin permisos (captura)
- Log Android Studio (TokenManager.clear())

### Criterios de Aceptación
- [ ] Sin token → 401 en todos endpoints protegidos
- [ ] Token inválido/expirado → 401
- [ ] Token válido → 200 en endpoints permitidos
- [ ] Usuario sin rol admin → 403 en `/api/usuarios/`
- [ ] Token se limpia al logout

---

## Conclusiones y Recomendaciones

### Críticas (Hacer antes de producción)
1. **HTTPS obligatorio + HSTS** - Sin esto, tokens viajan en claro
2. **Rate limiting login + endpoints públicos** - Sin esto, brute force/DoS trivial
3. **EncryptedSharedPreferences para tokens** - En Android rooted, SharedPreferences se lee fácil
4. **Autorización real en backend por rol** - UI se saltea fácil (Burp Suite, curl)
5. **Hash bcrypt en backend** - Verificar que no guardan texto plano

### Importantes (Sprint 3)
6. **Refresh token rotativo + revocación** - Mejora seguridad JWT
7. **Headers de seguridad HTTP** - Defense in depth barato
8. **Auditoría de acciones admin** - Trazabilidad
9. **Dependency scanning en CI** - Detecta CVE automáticamente
10. **Secrets en vault/environment variables** - No en repo

### Buenas prácticas continuas
- Code review enfocado en seguridad (checklist OWASP MASVS)
- Pen test anual
- Capacitación equipo en OWASP Mobile Top 10
