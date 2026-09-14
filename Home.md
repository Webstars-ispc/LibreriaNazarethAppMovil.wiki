# Librería Nazareth - App Móvil

## Descripción del Proyecto

Aplicación móvil Android nativa para la gestión de inventario y ventas de la Librería Nazareth. Permite a los trabajadores registrar productos, buscar por nombre o código de barras, filtrar por rubro y marca, y gestionar el catálogo de productos.

### Repositorios:
**App Movil Android** [GitHub - LibreriaNazarethAppMovil](https://github.com/Webstars-ispc/LibreriaNazarethAppMovil.git)  
**Backend App y Web** [Github - LibreriaNazareth-Backend](https://github.com/Webstars-ispc/LibreriaNazareth-Backend)  

---

## Funcionalidades Implementadas

| Funcionalidad | Estado |
|---------------|--------|
| Splash de presentación | ✅ Implementado |
| Login con usuario y contraseña | ✅ Implementado |
| Pantalla de bienvenida | ✅ Implementado |
| Formulario de catálogo de productos | ✅ Implementado |
| Lista de productos | ✅ Implementado  |
| Búsqueda de producto | ✅ Implementado |
| Escaneo de código de barras | ❌ Pendiente |
| Conexión a backend | ❌ Pendiente |

---

## Stack Tecnológico

| Capa | Tecnología | Versión |
|------|-----------|---------|
| Lenguaje | Java | 17 |
| SDK Android | Android SDK | API 34 (mínimo 24) |
| Build System | Gradle | 8.1.0 |
| UI Framework | Material Components | 1.11.0 |
| Layout | ConstraintLayout | 2.1.4 |
| Tema | MaterialComponents.DayNight | Dark |
| Control de versiones | Git / GitHub | - |

---

## Arquitectura de la App

```
SplashActivity (2.5 segundos)
       ↓
LoginActivity (usuario + contraseña)
       ↓
MainActivity (bienvenida)
       ↓
FormularioCatalogoActivity (registro de producto)
```

---

## Pantallas (Activities)

| Activity | Layout | Descripción |
|----------|--------|-------------|
| SplashActivity | activity_splash.xml | Pantalla de inicio con logo, nombre y subtítulo. Espera 2.5 segundos antes de continuar. |
| LoginActivity | activity_login.xml | Formulario de inicio de sesión con campos de usuario y contraseña, y botón "INGRESAR". |
| MainActivity | activity_main.xml | Pantalla de bienvenida que muestra el nombre del usuario. |
| FormularioCatalogoActivity | activity_formulario_catalogo.xml | Formulario completo para agregar productos con 8 campos: nombre, descripción, código de barras, rubro, marca, precio costo, precio venta y stock. |

---

## Estructura del Proyecto

```
lnazareth/
├── app/
│   ├── build.gradle
│   ├── src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/example/librerianazareth/
│   │   │   ├── SplashActivity.java
│   │   │   ├── LoginActivity.java
│   │   │   ├── MainActivity.java
│   │   │   └── FormularioCatalogoActivity.java
│   │   └── res/
│   │       ├── layout/
│   │       │   ├── activity_splash.xml
│   │       │   ├── activity_login.xml
│   │       │   ├── activity_main.xml
│   │       │   └── activity_formulario_catalogo.xml
│   │       ├── drawable/
│   │       │   ├── boton_redondeado.xml
│   │       │   ├── input_fondo.xml
│   │       │   └── logo_splash.xml
│   │       └── values/
│   │           ├── colors.xml
│   │           ├── strings.xml
│   │           └── themes.xml
├── build.gradle
├── settings.gradle
└── .gitignore
```

---

## Configuración del Entorno de Desarrollo

| Requisito | Versión | Cómo verificar |
|-----------|---------|----------------|
| Android Studio | Coralina o superior | Ayuda → Acerca de |
| JDK | 17 | `java -version` |
| Android SDK | API 34 | SDK Manager |
| Gradle | 8.1.0 | `gradle --version` |

### Pasos para compilar
1. Clonar el repositorio
2. Abrir en Android Studio
3. Sincronizar Gradle
4. Ejecutar en emulador o dispositivo físico

---

## Estado Actual y Pendientes

### Completado
- Splash de presentación
- Login básico (validación vacío/no vacío)
- Menú principal con bienvenida
- Formulario de catálogo con spinners

### Pendiente (según README)
- Lista de productos (ListaCatalogoActivity)
- Detalle de producto (DetalleProductoActivity)
- Conexión a backend Django
- Autenticación JWT
- Escaneo de código de barras
- Búsqueda por nombre y código
- Filtros por rubro y marca

---

## Integrantes del Equipo

| Nombre | Rol |
|--------|-----|
| Claudia Del Pilar Farias | Scrum Master |
| Anabella Lujan Medrano | Desarrollador |
| Sofia Gimena Ledesma | Desarrollador |
| Franco Agustin Trivini De Ejalde | Desarrollador |
| Jesica Analia Aramayo | Desarrollador |

---

*Proyecto desarrollado con fines académicos.*
