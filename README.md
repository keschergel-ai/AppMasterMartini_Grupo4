# AppMasterMartini — Gestión Móvil de Clientes y Catálogo Gastronómico

Aplicación móvil nativa desarrollada en **Kotlin** y **Jetpack Compose** bajo arquitectura **MVVM**, conectada a un backend propio de microservicios en **Spring Boot** y a la API pública **TheMealDB**. Desarrollada como Evaluación Final Transversal (EFT) para la asignatura **DSY1105 — Desarrollo de Aplicaciones Móviles** (Duoc UC).

---

## Integrantes del Equipo (Grupo 4)
* **Kevin Schergel** (`@keschergel-ai`) — Arquitectura MVVM, Backend Spring Boot, Integración Retrofit/Room, Pruebas Unitarias y Firma APK.
*  Diseño UI Material Design 3, Formularios y Validaciones, Integración de Recursos Nativos.

---

## Funcionalidades Principales
* **Gestión Integral de Clientes (CRUD Híbrido):** Creación, consulta, actualización y eliminación de fichas de clientes con sincronización entre base de datos local (**Room/SQLite**) y servidor remoto (**Spring Boot + H2**).
* **Formularios Validados:** Validación por campo desacoplada en `ViewModel` con retroalimentación visual inmediata (mensajes de error, colores e íconos Material 3).
* **Recursos Nativos del Dispositivo:** Captura de evidencia fotográfica mediante **Cámara** (`FileProvider` y permisos en tiempo de ejecución) y obtención de coordenadas de entrega vía **GPS**.
* **Catálogo Gastronómico Externo:** Búsqueda y visualización de recetas en tiempo real consumiendo **TheMealDB** mediante **Retrofit 2 + Gson**.
* **Operación Resiliente (Offline-First):** Manejo controlado de excepciones (`try-catch`) que permite seguir operando localmente sin cierres inesperados ante pérdida de red.
* **Pruebas Unitarias:** Suite de **29 pruebas unitarias** automatizadas con **JUnit 4** y **MockK** validando `ViewModel` y `Repository`.

---

## Arquitectura y Stack Tecnológico
* **Frontend Móvil:** Kotlin, Jetpack Compose, Material Design 3, Navigation Compose, StateFlow, Coroutines.
* **Persistencia Local:** Room Database (SQLite).
* **Consumo REST:** Retrofit 2 + GsonConverterFactory.
* **Backend Microservicios:** Java / Spring Boot, Spring Web, Spring Data JPA, Base de datos H2.
* **Testing:** JUnit 4, MockK, Kotlinx Coroutines Test.

---

## Endpoints Utilizados

### 1. Microservicio Propio (Spring Boot — `http://localhost:8080/api/clientes`)
*(Desde el emulador Android se consume a través de `http://10.0.2.2:8080/api/clientes/`)*

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/clientes` | Lista todos los clientes registrados en la base de datos H2. |
| `POST` | `/api/clientes` | Registra un nuevo cliente en el servidor. |
| `PUT` | `/api/clientes/{id}` | Actualiza los datos de un cliente existente. |
| `DELETE` | `/api/clientes/{id}` | Elimina un cliente por su identificador. |
| `GET` | `/api/clientes/external-meals?s={query}` | Endpoint proxy/gateway hacia TheMealDB para consulta de recetas. |

### 2. API Externa Pública (TheMealDB)
* **Base URL:** `https://www.themealdb.com/api/json/v1/1/`
* **Endpoint:** `GET search.php?s={nombre_receta}` — Obtiene recetas, categorías, regiones e instrucciones de preparación en formato JSON.

---

## Instrucciones para Ejecutar el Proyecto

### 1. Levantar el Backend (Spring Boot)
1. Abrir una terminal en la carpeta `backend-spring-boot` (o abrir `MartiniBackendApplication.java` en el IDE).
2. Ejecutar:
   ```bash
   mvn spring-boot:run
