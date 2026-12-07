<div align="center">
  <img src="docs/capturas/logo-fundacion.png" alt="Fundación Textil Circular" width="460"/>
  <h1>App móvil para la Fundación Textil Circular</h1>
  <p><strong>Título del caso:</strong> comunidad, directorio de emprendimientos y economía textil circular</p>
</div>

---

## Integrantes del equipo

| Integrante       |
| ---------------- |
| Martina Molina   |
| Benjamin Quiroga |
| Nicolas Contador |
| Simón Verdejo    |

---

## 1. Explicación del caso planteado

La **Fundación Textil Circular** es una organización que promueve la **economía textil circular**: reparar, reutilizar y suprarreciclar textiles en lugar de descartarlos. Su comunidad está formada por **talleres y artesanas** (emprendimientos de reparación, confección, *upcycling* y diseño textil sostenible), **clientes** que buscan esos productos y servicios, y la propia fundación, que difunde talleres, ferias y avisos.

El problema es que esa comunidad hoy funciona de forma dispersa: los emprendimientos tienen poca visibilidad, no existe un lugar centralizado para buscar talleres por zona o servicio, el contacto entre clientes y artesanas depende de redes sociales, y la fundación no tiene un canal propio para difundir sus actividades ni para resguardar la calidad de las fichas publicadas.

**Necesidades identificadas:**

1. **Difusión comunitaria**: un canal propio para talleres, ferias, avisos y noticias sobre economía circular textil.
2. **Directorio público de emprendimientos**: buscar y filtrar talleres por región, comuna y tipo de servicio.
3. **Catálogo de productos y servicios**: una vitrina con fotos, precios referenciales, disponibilidad y contacto directo.
4. **Validación entre pares (*peer review*)**: que las propias emprendedoras validen las fichas de sus pares para resguardar la calidad y la identidad circular de la red.
5. **Comunicación directa**: mensajería integrada entre clientes y talleres, sin depender de terceros.

---

## 2. Explicación de la solución propuesta

Desarrollamos una **aplicación móvil nativa para Android** (Kotlin + Jetpack Compose) que reúne todo lo anterior en una sola app, con experiencias distintas según el rol:

| Rol | Qué puede hacer |
| --- | --- |
| **Visitante** | Explora el Inicio y el Directorio completo, ve fichas y productos, y se registra como Cliente o Emprendedora |
| **Cliente** | Además: contacta directamente a los talleres, conversa por la bandeja de mensajes y gestiona su perfil |
| **Emprendedora** | Gestiona su ficha y su catálogo de productos, revisa fichas de otras emprendedoras (*Por revisar*) y atiende mensajes de clientes |
| **Administradora** | Panel de métricas de impacto y actividad, y supervisión de usuarias y contenidos |

### Funcionalidades principales

- **Inicio**: novedades de la fundación (eventos, talleres, avisos) y contador de emprendimientos.
- **Directorio**: búsqueda y filtros por región, comuna y servicio, con ficha pública del emprendimiento y detalle de producto (galería, precio referencial en CLP, contacto).
- **Mi ficha / Mi catálogo** (emprendedora): edición del emprendimiento, alta y edición de productos con múltiples fotos, y estados de publicación.
- **Validación entre pares**: cola "Por revisar" donde las emprendedoras aprueban o rechazan fichas con comentarios.
- **Mensajería en tiempo real**: conversaciones cliente ↔ taller vía WebSocket, con notificaciones locales y cola de envío *offline*.
- **Registro guiado**: alta de emprendedora en 4 pasos (cuenta, sobre ti, emprendimiento, ubicación).
- **Modo *offline-first***: la app muestra los datos cacheados y un aviso discreto cuando no hay conexión; los mensajes pendientes se sincronizan al volver la red.

### Diagrama de arquitectura de la solución

La app sigue **MVVM + Clean Architecture** por paquetes, con una capa de datos *offline-first*:

```mermaid
flowchart TB
    subgraph UI["Capa de UI — Jetpack Compose + Material 3"]
        Screens["Pantallas: Screen + UiState"]
        DS["Design System: componentes reutilizables"]
    end
    subgraph PRESENTATION["Capa de presentación"]
        VM["ViewModels — StateFlow"]
    end
    subgraph DATA["Capa de datos"]
        REPO["Repositorios — interfaces"]
        IMPL["Implementaciones OfflineFirst / Default"]
    end
    subgraph SOURCES["Fuentes de datos"]
        API["API REST — Retrofit + OkHttp + JWT"]
        WS["WebSocket — chat en tiempo real"]
        ROOM["Room — caché offline"]
        STORE["DataStore — sesión"]
    end

    DS --> Screens
    Screens --> VM
    VM --> REPO
    REPO --> IMPL
    IMPL --> API
    IMPL --> WS
    IMPL --> ROOM
    IMPL --> STORE
```

- **UI**: Jetpack Compose con Material 3, tema institucional (cian y amarillo) y navegación con **Navigation 3** (una pila de navegación independiente por pestaña).
- **Presentación**: ViewModels con `StateFlow`; la UI nunca accede directamente a red ni base de datos.
- **Datos**: Retrofit para la API REST (autenticación **JWT** con renovación automática de tokens), Room como caché local, WebSocket para mensajería en tiempo real y DataStore para la sesión.
- **Inyección de dependencias**: Dagger Hilt. **Imágenes**: Coil 3.

### El backend: API REST

La app se conecta a una **API REST** desarrollada en **Spring Boot 4** con **PostgreSQL** (esquema versionado con Flyway), que expone el contrato documentado en **OpenAPI** bajo `/api/v1`:

```mermaid
flowchart LR
    APP["App Android<br/>Kotlin + Compose"] -->|"REST + JWT"| API["API REST<br/>Spring Boot 4"]
    APP -->|"WebSocket — chat"| API
    API --> DB[("PostgreSQL<br/>Flyway")]
    API --> MEDIA["Almacenamiento<br/>de imágenes"]
    APP -.->|"GET /media"| MEDIA
```

- **Autenticación**: JWT con token de acceso de corta duración y token de refresco; la app los renueva automáticamente y los persiste en DataStore.
- **Reglas de negocio** centralizadas en el servidor: roles (administradora, emprendedora, cliente), estados de publicación de fichas y reglas de validación entre pares.
- **Mensajería**: señales de mensajes nuevos por WebSocket; las imágenes se suben con `POST /media` y se sirven sin sesión.
- **Datos de demo**: el backend incluye un seed con cuentas y emprendimientos de prueba para poblar la app.
- **Pruebas del backend**: suite con Testcontainers contra PostgreSQL real.

Repositorio completo: [textil-circular-backend](https://github.com/benquiro/textil-circular-backend).

### Flujo de navegación

**Flujo principal (visitante y cliente):**

```mermaid
flowchart LR
    LOGIN["Login"] --> HOME["Inicio — novedades"]
    LOGIN --> CHOICE{"¿Cómo vas a usar la app?"}
    CHOICE --> REG_CLI["Registro cliente"]
    CHOICE --> REG_EMP["Registro emprendedora — 4 pasos"]
    HOME --> DETAIL["Detalle de novedad"]
    HOME --> DIR["Directorio"]
    DIR --> FICHA["Ficha del emprendimiento"]
    FICHA --> PROD["Detalle de producto"]
    FICHA --> NEWCHAT["Nuevo chat"]
    PROD --> NEWCHAT
    NEWCHAT --> CHAT["Conversación en tiempo real"]
    INBOX["Bandeja de mensajes"] --> CHAT
    ACCOUNT["Mi cuenta"] --> EDIT["Editar perfil / contraseña / privacidad"]
```

**Flujo de la emprendedora y la administradora:**

```mermaid
flowchart LR
    MYBIZ["Mi ficha"] --> EDITBIZ["Editar emprendimiento"]
    MYBIZ --> MYPROD["Mi catálogo"]
    MYPROD --> FORM["Alta / edición de producto"]
    MYBIZ --> REVIEWS["Por revisar — validación entre pares"]
    REVIEWS --> REJECT["Rechazo con motivo"]
    MYBIZ --> PUBLIC["Vista pública de su ficha"]
    METRICS["Panel de métricas — inicio de la administradora"] --> ADMIN["Usuarias / Contenidos"]
```

- Si una persona toca una acción que requiere cuenta (por ejemplo, *contactar*), la app le muestra el registro y, al autenticarse, **vuelve automáticamente** a la acción pendiente.
- La barra inferior muestra **badges** con mensajes sin leer y revisiones pendientes.

### Pruebas

El proyecto incluye pruebas unitarias (JUnit + Robolectric + MockWebServer): modelos de vista de sesión, inicio, bandeja y formulario de productos, repositorio de cuenta, condiciones de carrera de sesión y una prueba de arquitectura que verifica las reglas de dependencia entre capas.

---

## 3. Instalación y prueba de la APK

1. Descargar [`apk/TextilCircular-v1.0.apk`](apk/TextilCircular-v1.0.apk).
2. En un teléfono Android **7.0 (API 24) o superior**, abrir el archivo y permitir la instalación de orígenes desconocidos.
3. La APK está **firmada con clave de release** de la Fundación Textil Circular.

**Cuentas de demostración** (contraseña universal `Demo1234`; requieren tener disponible la API del backend — [repositorio del backend](https://github.com/benquiro/textil-circular-backend)):

| Rol | Correo |
| --- | --- |
| Administradora | `admin1@textilcircular.cl` |
| Emprendedora | `valentina.mora@example.cl` |
| Cliente | `martin.diaz@example.cl` |

---

## 4. Video demostración

> **Video de hasta 120 segundos con el funcionamiento y el resultado final:** [`docs/video/VIDEO PROYECTO (1).mp4`](docs/video/VIDEO%20PROYECTO%20%281%29.mp4)

---

## 5. Repositorios del proyecto

| Repositorio | Contenido |
| --- | --- |
| [textil-circular-android](https://github.com/benquiro/textil-circular-android) | Código fuente de la app Android |
| [textil-circular-backend](https://github.com/benquiro/textil-circular-backend) | API REST (Spring Boot + PostgreSQL) |
| Este repositorio | APK firmada y presentación del caso |
