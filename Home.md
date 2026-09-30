# Librería Nazareth - App Móvil

## Descripción del Proyecto
Aplicación móvil Android nativa para la gestión de inventario, ventas y equipo de la Librería Nazareth. Permite a los trabajadores registrar productos, buscar por nombre o código de barras, filtrar por rubro y marca, gestionar catálogo completo (CRUD) y administrar usuarios (solo Admin).

**Repositorios:**
- App Móvil Android: [GitHub - LibreriaNazarethAppMovil](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil)
- Backend App y Web: [GitHub - LibreriaNazareth-Backend](https://github.com/Webstars-ispc/LibreriaNazareth-Backend)

---

## Funcionalidades Implementadas (Sprint 1 + 2)

| Funcionalidad | Estado | Detalle |
|---------------|--------|---------|
| Splash de presentación | ✅ | 2.5s con logo |
| Login con usuario y contraseña | ✅ | Validación + JWT |
| **Modo Invitado** | ✅ | Acceso sin credenciales (solo lectura catálogo) |
| Pantalla de bienvenida (Main) | ✅ | Menú 2x3 + Bottom Nav |
| **Catálogo - Lista productos** | ✅ | RecyclerView + paginación + búsqueda temps real |
| **Catálogo - Búsqueda por nombre** | ✅ | Debounce 500ms |
| **Catálogo - Escaneo código barras** | ✅ | ZXing en lista y formulario |
| **Catálogo - Filtros rubro/marca** | ✅ | Spinners cargados desde API |
| **Catálogo - CRUD completo** | ✅ | Crear, Leer, Editar, Eliminar con API |
| **Catálogo - Validaciones formulario** | ✅ | Precio venta ≥ costo, stock ≥ 0, campos obligatorios |
| **Gestión Usuarios (Admin)** | ✅ | CRUD usuarios, roles Empleado/Admin, búsqueda |
| **Cerrar sesión en Configuración** | ✅ | Diálogo confirmación, limpia token |
| **Bottom Navigation temático** | ✅ | Dorado/oscuro coherente con app |
| Conexión a Backend (Django) | ✅ | Retrofit + Gson + AuthInterceptor |
| Autenticación JWT | ✅ | Login, Access/Refresh tokens, TokenManager |

---

## Stack Tecnológico

| Capa | Tecnología | Versión |
|------|------------|---------|
| Lenguaje | Java | 17 |
| SDK Android | Android SDK | API 34 (mínimo 24) |
| Build System | Gradle | 8.14.5 (wrapper) |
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
SplashActivity (2.5s)
       ↓
LoginActivity (credenciales / modo invitado)
       ↓
MainActivity (menú 2x3 + Bottom Nav 4 tabs)
       ↓
├── CatalogoActivity (lista + búsqueda + paginación + FAB)
│   └── FormularioCatalogoActivity (CRUD producto + escáner)
├── UsuariosActivity (solo Admin - lista + búsqueda + FAB)
│   └── FormularioUsuarioActivity (CRUD usuario + validaciones)
├── ConfiguracionActivity (ajustes + cerrar sesión)
└── ContactoActivity
```

---

## Pantallas (Activities)

| Activity | Layout | Descripción |
|----------|--------|-------------|
| SplashActivity | activity_splash.xml | Logo + subtítulo, 2.5s auto-navega |
| LoginActivity | activity_login.xml | Email/Password + "Entrar como invitado" |
| MainActivity | activity_main.xml | Bienvenida + Grid 2x3 (Catálogo, Agregar, Config, Contacto, Usuarios) + Bottom Nav |
| CatalogoActivity | activity_catalogo.xml | RecyclerView productos + búsqueda + escáner + paginación + FAB |
| FormularioCatalogoActivity | activity_formulario_catalogo.xml | 8 campos + 2 spinners (rubro/marca API) + validaciones + escáner |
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
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/librerianazareth/
│       │   ├── BaseActivity.java
│       │   ├── SplashActivity.java
│       │   ├── LoginActivity.java
│       │   ├── MainActivity.java
│       │   ├── CatalogoActivity.java
│       │   ├── FormularioCatalogoActivity.java
│       │   ├── UsuariosActivity.java
│       │   ├── FormularioUsuarioActivity.java
│       │   ├── ConfiguracionActivity.java
│       │   ├── ContactoActivity.java
│       │   ├── CaptureActivityPortrait.java
│       │   ├── adapter/
│       │   │   ├── ProductoAdapter.java
│       │   │   └── UsuarioAdapter.java
│       │   └── data/
│       │       ├── ApiService.java          # 15 endpoints REST
│       │       ├── RetrofitClient.java      # Singleton + AuthInterceptor
│       │       ├── AuthInterceptor.java     # JWT Bearer automático
│       │       ├── NetworkConstants.java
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
│       │           └── RegisterRequest.java
│       └── res/
│           ├── layout/ (11 XMLs)
│           ├── menu/bottom_nav_menu.xml
│           ├── color/bottom_nav_selector.xml
│           ├── drawable/ (8 XMLs)
│           └── values/ (strings, colors, themes)
├── build.gradle (AGP 8.1.0, JDK 17)
├── gradle.properties (JDK 17, AndroidX, suppressCompileSdk)
├── settings.gradle
├── .gitignore
└── wiki/ (documentación testing + seguridad)
```

---

## Configuración del Entorno de Desarrollo

| Requisito | Versión | Cómo verificar |
|-----------|---------|----------------|
| Android Studio | Koala / Ladybug+ | Ayuda → Acerca de |
| JDK | 17 (Eclipse Adoptium) | `java -version` |
| Android SDK | API 34 | SDK Manager |
| Gradle | 8.14.5 (wrapper) | `./gradlew --version` |

### Pasos para compilar
1. Clonar repositorio
2. Abrir en Android Studio
3. **File → Sync Project with Gradle Files**
4. **Build → Make Project** (Ctrl+F9)
5. Ejecutar en emulador/dispositivo físico

### Variables de entorno (`local.properties`)
```properties
API_BASE_URL=http://10.0.2.2:8000/  # IP host desde emulador
sdk.dir=C\:\\Users\\...\\AppData\\Local\\Android\\Sdk
```

---

## API Endpoints Implementados

### Autenticación
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/auth/login/` | Login email/password → access + refresh |

### Productos
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/productos/?page=&search=` | Lista paginada + búsqueda |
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
| GET | `/api/usuarios/?page=&search=` | Lista paginada + búsqueda |
| POST | `/api/usuarios/` | Crear usuario (RegisterRequest) |
| GET | `/api/usuarios/{id}/` | Detalle usuario |
| PUT | `/api/usuarios/{id}/` | Actualizar usuario |
| DELETE | `/api/usuarios/{id}/` | Eliminar usuario |

---

## Sprint 2 - Novedades Destacadas

### 🆕 Modo Invitado
- Acceso sin credenciales desde Login
- Ve catálogo completo (lectura)
- **No ve**: Usuarios, Agregar producto, Editar/Eliminar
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

### 🆕 Bottom Navigation Temático
- Fondo `fondo_card` (azul oscuro)
- Activo: **Dorado** `#D2A047`
- Inactivo: `texto_menu_subtitulo` gris azulado
- Coherente con tema Material Dark custom

---

## Testing y Seguridad (En progreso)

| Área | Estado | Wiki |
|------|--------|------|
| Testing Exploratorio | ⏳ Mañana | [Testing-Evidencias](Testing-Evidencias-y-Resultados) |
| Testing Regresión | ⏳ Mañana | [Checklist-Regresion](Checklist-Regresion) |
| Testing Estrés | ⏳ Mañana | - |
| Caso Ciberseguridad | 📝 Documentado | [Testing-Caso-Ciberseguridad](Testing-Caso-Ciberseguridad) |
| Políticas Seguridad | 📝 Documentado | [Politicas-de-Seguridad](Politicas-de-Seguridad) |

---

## Integrantes del Equipo

| Nombre | Rol |
|--------|-----|
| Claudia Del Pilar Farias | Scrum Master |
| **Anabella Lujan Medrano** | Desarrollador |
| Sofia Gimena Ledesma | Desarrollador |
| Jesica Analia Aramayo | Desarrollador |

---

## Próximos Pasos (Sprint 2)

- [ ] Testing completo + evidencias a Wiki
- [ ] Resolver issues de seguridad críticos (HTTPS, rate limiting, EncryptedSharedPreferences)
- [ ] Reportes / Dashboard