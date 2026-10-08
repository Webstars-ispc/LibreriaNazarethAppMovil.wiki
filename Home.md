# Librería Nazareth - App Móvil

## Descripción del Proyecto
Aplicación móvil Android nativa para la gestión de inventario, ventas y equipo de la Librería Nazareth. Permite a los trabajadores registrar productos, buscar por nombre o código de barras, filtrar por rubro y marca, gestionar catálogo completo (CRUD), registrar ventas y administrar usuarios (solo Admin).

**Repositorios:**
- App Móvil Android: [GitHub - LibreriaNazarethAppMovil](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil)
- Backend App y Web: [GitHub - LibreriaNazareth-Backend](https://github.com/Webstars-ispc/LibreriaNazareth-Backend)

---

## Funcionalidades Implementadas (Sprint 1 + 2)

| Funcionalidad | Estado | Detalle |
|---------------|--------|---------|
| Splash de presentación | ✅ | 2.5s con logo + validación de token |
| Login con usuario y contraseña | ✅ | Validación + JWT |
| **Registro de usuarios (público)** | ✅  | Auto-login con tokens JWT (POST /api/auth/register/) |
| **Modo Invitado** | ✅ | Acceso sin credenciales (solo lectura catálogo) |
| Pantalla de bienvenida (Main) | ✅ | Menú 2x3 + Bottom Nav |
| **Catálogo - Lista productos** | ✅ | RecyclerView + paginación + búsqueda en tiempo real |
| **Catálogo - Búsqueda por nombre** | ✅ | Debounce 500ms |
| **Catálogo - Búsqueda por código de barras** | ✅ | Detección automática + escáner ZXing |
| **Catálogo - CRUD completo** | ✅ | Crear, Leer, Editar, Eliminar con API |
| **Catálogo - Validaciones formulario** | ✅ | Precio venta ≥ costo, stock ≥ 0, campos obligatorios |
| **Ventas - Carrito** | ✅ | Agregar productos + modificar cantidad + eliminar |
| **Ventas - Búsqueda producto** | ✅ | Por código de barras, nombre o escáner |
| **Ventas - Verificación de stock** | ✅ | Validación al agregar y antes de confirmar |
| **Ventas - Registro** | ✅ | POST /api/ventas/ + descuento automático de stock |
| **Ventas - Lista** | ✅ | Filtro hoy/mes + paginación + detalle en modal |
| **Gestión Usuarios (Admin)** | ✅ | CRUD usuarios, roles Empleado/Admin, búsqueda |
| **Cerrar sesión en Configuración** | ✅ | Diálogo confirmación, limpia token |
| **Bottom Navigation temático** | ✅ | Dorado/oscuro coherente con app |
| **Seguridad HTTPS only** | ✅ | network_security_config.xml + cleartext deshabilitado |
| Conexión a Backend (Django) | ✅ | Retrofit + Gson + AuthInterceptor |
| Autenticación JWT | ✅ | Login, Access/Refresh tokens, TokenManager |

---

## Stack Tecnológico

| Capa | Tecnología | Versión |
|------|------------|---------|
| Lenguaje | Java | 17 |
| SDK Android | Android SDK | API 34 (mínimo 24) |
| Build System | Gradle | 8.2 (wrapper) |
| UI Framework | Material Components | 1.11.0 |
| Layout | ConstraintLayout | 2.1.4 |
| Navegación | Activities + BottomNavigationView | - |
| RecyclerView | AndroidX RecyclerView | 1.3.2 |
| Red | Retrofit2 + OkHttp3 + Gson | 2.11.0 / 4.12.0 |
| Escáner | ZXing Android Embedded | 4.3.0 |
| Tema | MaterialComponents.DayNight | Dark custom |
| Control de versiones | Git / GitHub | - |

---

## Arquitectura de la App

```
SplashActivity (2.5s + validación token)
       ↓
LoginActivity (credenciales / modo invitado)
       ↓
MainActivity (menú 2x3 + Bottom Nav 4 tabs)
       ↓
├── CatalogoActivity (lista + búsqueda + paginación + FAB)
│   └── FormularioCatalogoActivity (CRUD producto + escáner)
├── VentaActivity (carrito + escáner + confirmar venta)
├── VentasActivity (lista ventas + filtro hoy/mes + detalle)
├── UsuariosActivity (solo Admin - lista + búsqueda + FAB)
│   └── FormularioUsuarioActivity (CRUD usuario + validaciones)
├── ConfiguracionActivity (ajustes + cerrar sesión)
└── ContactoActivity
```

---

## Pantallas (Activities)

| Activity | Layout | Descripción |
|----------|--------|-------------|
| SplashActivity | activity_splash.xml | Logo + subtítulo, 2.5s, valida token contra backend |
| LoginActivity | activity_login.xml | Email/Password + "Entrar como invitado" |
| MainActivity | activity_main.xml | Bienvenida + Grid 2x3 (Catálogo, Ventas, Config, Contacto, Usuarios) + Bottom Nav |
| CatalogoActivity | activity_catalogo.xml | RecyclerView productos + búsqueda (nombre/código) + escáner + paginación + FAB |
| FormularioCatalogoActivity | activity_formulario_catalogo.xml | 8 campos + 2 spinners (rubro/marca API) + validaciones + escáner |
| VentaActivity | activity_venta.xml | Carrito + escáner + búsqueda producto + verificación stock + confirmar |
| VentasActivity | activity_ventas.xml | Lista ventas + filtro hoy/mes + paginación + detalle en modal |
| UsuariosActivity | activity_usuarios.xml | RecyclerView usuarios (Admin) + búsqueda + FAB |
| FormularioUsuarioActivity | activity_formulario_usuario.xml | Usuario/Email/Pass/Rol + validaciones (pass opcional en edición) |
| ConfiguracionActivity | activity_configuracion.xml | Switches notificaciones/oscuro + Idioma + Versión + **Cerrar sesión** |
| ContactoActivity | activity_contacto.xml | Info contacto/soporte |

---

## Estructura del Proyecto

```
LibreriaNazarethAppMovil/
├── app/
│   ├── build.gradle
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/librerianazareth/
│       │   ├── BaseActivity.java
│       │   ├── SplashActivity.java
│       │   ├── LoginActivity.java
│       │   ├── MainActivity.java
│       │   ├── CatalogoActivity.java
│       │   ├── FormularioCatalogoActivity.java
│       │   ├── VentaActivity.java
│       │   ├── VentasActivity.java
│       │   ├── UsuariosActivity.java
│       │   ├── FormularioUsuarioActivity.java
│       │   ├── ConfiguracionActivity.java
│       │   ├── ContactoActivity.java
│       │   ├── CaptureActivityPortrait.java
│       │   ├── adapter/
│       │   │   ├── ProductoAdapter.java
│       │   │   ├── UsuarioAdapter.java
│       │   │   └── VentaAdapter.java
│       │   └── data/
│       │       ├── ApiService.java          # Endpoints REST
│       │       ├── RetrofitClient.java      # Singleton + AuthInterceptor
│       │       ├── AuthInterceptor.java     # JWT Bearer automático
│       │       ├── NetworkConstants.java    # Constantes (URL, PAGE_SIZE, etc.)
│       │       ├── local/
│       │       │   └── TokenManager.java    # SharedPreferences tokens
│       │       └── model/
│       │           ├── LoginRequest.java
│       │           ├── LoginResponse.java
│       │           ├── Producto.java
│       │           ├── ProductoResponse.java
│       │           ├── Rubro.java
│       │           ├── Marca.java
│       │           ├── Usuario.java
│       │           ├── UsuarioResponse.java
│       │           ├── RegisterRequest.java
│       │           ├── ItemVenta.java
│       │           ├── ItemVentaRequest.java
│       │           ├── VentaRequest.java
│       │           ├── VentaResponse.java
│       │           ├── VentaListResponse.java
│       │           ├── VentaListPageResponse.java
│       │           └── DetalleVentaResponse.java
│       └── res/
│           ├── layout/ (XMLs)
│           ├── menu/bottom_nav_menu.xml
│           ├── xml/network_security_config.xml
│           ├── color/bottom_nav_selector.xml
│           ├── drawable/ (XMLs)
│           └── values/ (strings, colors, themes)
├── build.gradle (AGP 8.1.0, JDK 17)
├── gradle.properties (JDK 17, AndroidX, suppressCompileSdk)
├── settings.gradle
├── local.properties.example
├── .gitignore
└── wiki/ (documentación testing + seguridad)
```

---

## Configuración del Entorno de Desarrollo

| Requisito | Versión | Cómo verificar |
|-----------|---------|----------------|
| Android Studio | Giraffe 2022.3.1 RC 1 | Ayuda → Acerca de |
| JDK | 17 (JetBrains Runtime, incluido en Android Studio) | File → Settings → Gradle |
| Android SDK | Compile 34 / Min 24 / Target 34 | SDK Manager |
| Gradle | 8.2 (wrapper) | `./gradlew --version` |
| AGP (Android Gradle Plugin) | 8.1.0 | Project Structure → Project |

### Pasos para compilar
1. Clonar repositorio
2. Copiar `local.properties.example` a `local.properties` y completar valores
3. Abrir en Android Studio
4. **File → Sync Project with Gradle Files**
5. **Build → Make Project** (Ctrl+F9)
6. Ejecutar en emulador/dispositivo físico

### Variables de entorno (`local.properties`)
```properties
# Producción (AlwaysData)
API_BASE_URL=https://librerianazareth.alwaysdata.net/

# Desarrollo local (emulador)
# API_BASE_URL=http://10.0.2.2:8000/

sdk.dir=C\:\\Users\\...\\AppData\\Local\\Android\\Sdk
```

---

## API Endpoints Implementados

### Autenticación
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/auth/login/` | Login email/password → access + refresh |
| GET | `/api/auth/me/` | Datos del usuario logueado (valida token) |
| POST | `/api/auth/register/` | Registro público de usuario |

### Productos
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/productos/?page=&search=` | Lista paginada + búsqueda (nombre/código) |
| GET | `/api/productos/?codigo_barras=` | Búsqueda por código de barras |
| POST | `/api/productos/` | Crear producto |
| GET | `/api/productos/{id}/` | Detalle producto |
| PUT | `/api/productos/{id}/` | Actualizar producto |
| DELETE | `/api/productos/{id}/` | Eliminar producto |

### Rubros / Marcas
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/rubros/` | Lista rubros (para spinner) |
| GET | `/api/marcas/` | Lista marcas (para spinner) |

### Usuarios (Admin)
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/auth/usuarios/` | Lista usuarios |
| POST | `/api/auth/usuarios/create/` | Crear usuario |
| PUT | `/api/auth/usuarios/{id}/` | Actualizar usuario |
| DELETE | `/api/auth/usuarios/{id}/` | Eliminar usuario |

### Ventas
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/ventas/` | Registrar venta (valida stock + descuenta) |
| GET | `/api/ventas/?filtro=&page=` | Lista ventas (filtro hoy/mes + paginación) |
| GET | `/api/ventas/{id}/` | Detalle completo de venta |
| DELETE | `/api/ventas/{id}/` | Eliminar venta (solo admin, restaura stock) |

---

## Sprint 2 - Novedades Destacadas

### 🆕 Módulo de Ventas
- Carrito con agregar/modificar/eliminar items
- Búsqueda de producto por código de barras, nombre o escáner
- **Verificación de stock** al agregar y antes de confirmar
- Registro de venta con descuento automático de stock
- Lista de ventas con filtro hoy/mes + paginación + detalle en modal

### 🆕 Modo Invitado
- Acceso sin credenciales desde Login
- Ve catálogo completo (lectura)
- **No ve**: Usuarios, Agregar producto, Editar/Eliminar, Ventas
- Sale desde Configuración → "Salir del modo invitado"

### 🆕 Gestión de Equipo (Solo Admin)
- CRUD usuarios desde "Gestión de Equipo"
- Roles: **Empleado** / **Administrador**
- Validaciones: email, pass ≥8, user ≥3
- Pass opcional en edición

### 🆕 Cerrar Sesión en Configuración
- Movido de Main a Configuración
- Diálogo confirmación diferenciado (User vs Invitado)
- Limpia token + redirige a Login (CLEAR_TASK)

### 🆕 Búsqueda de Catálogo mejorada
- Por nombre (debounce 500ms)
- Por código de barras (detección automática)
- Escáner ZXing integrado
- Un solo endpoint `getProductosPaginados(page, search)`

### 🆕 Seguridad reforzada
- HTTPS only (`network_security_config.xml`)
- `allowBackup=false`
- Permiso de cámara explícito
- Validación de token en SplashActivity
- `exported=false` en todas las Activities internas

---

## Documentación Adicional

| Documento | Descripción | Link |
|-----------|-------------|------|
| IEEE 830 | Especificación de Requisitos de Software | [Documento IEEE-830](Documento-IEEE-830) |
| Bitácora | Registro de actividades del equipo | [Bitácora de trabajo](Bitácora-de-trabajo-‐-Missy-Documentation) |
| Testing | Casos de prueba y evidencias | [Testing](Testing) |
| Ciberseguridad | Políticas y análisis de seguridad | [Ciberseguridad](Ciberseguridad) |
| Historias de Usuario | User stories del proyecto | [Historias de Usuario](Historias-de-Usuario) |
| Manual de Diseño | Guía de diseño frontend | [Manual de Diseño - Frontend](Manual-de-Diseño---Frontend) |
| Ceremonias Scrum | Registro de ceremonias | [Ceremonias Scrum](Ceremonias-Scrum) |
| Backend | Documentación del backend | [Backend](Backend) |
| Flujo de trabajo | Git y GitHub workflow | [Flujo de trabajo con Git y Github](Flujo-de-trabajo-con-Git-y-Github) |

---

## Testing y Seguridad (En progreso)

| Área | Estado | Wiki |
|------|--------|------|
| Testing Exploratorio | ⏳ Pendiente | [Testing](Testing) |
| Testing Regresión | ⏳ Pendiente | [Testing](Testing) |
| Testing Estrés | ⏳ Pendiente | - |
| Caso Ciberseguridad | 📝 Documentado | [Ciberseguridad](Ciberseguridad) |
| Políticas Seguridad | 📝 Documentado | [Ciberseguridad](Ciberseguridad) |

---

## Integrantes del Equipo

| Nombre | Rol |
|--------|-----|
| Claudia Del Pilar Farias | Scrum Master |
| Anabella Lujan Medrano | Desarrollador |
| Sofia Gimena Ledesma | Desarrollador |
| Jesica Analia Aramayo | Desarrollador |

---

## Próximos Pasos (Sprint 2)

- [ ] Testing completo + evidencias a Wiki (Exploratorio, Regresión, Estrés)
- [ ] Appium + Accesibilidad (WCAG)
- [ ] Resolver issues de seguridad (EncryptedSharedPreferences, CertificatePinner, refresh automático)
- [ ] Activar `minifyEnabled` + `shrinkResources` para release
- [ ] Reportes / Dashboard