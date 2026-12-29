# MPAZ PRO 2.0 · App móvil de apoyo didáctico

Aplicación Android en **Kotlin y Jetpack Compose** para la Escuela Escritora Marcela Paz (San Bernardo). Apoya las actividades didácticas y el seguimiento de resultados por Objetivo de Aprendizaje (OA) en Segundo Básico. La app se conecta a tres microservicios Spring Boot que guardan sus datos en MySQL (Docker).

```mermaid
flowchart LR
    A[App Android<br/>Kotlin y Compose] --> R[ms-resultados]
    A --> C[ms-contenidos]
    A --> U[ms-usuarios]
    R -->|comprueba el vínculo| U
    R --> DR[(MySQL<br/>resultados)]
    C --> DC[(MySQL<br/>contenidos)]
    U --> DU[(MySQL<br/>usuarios)]
```

La **UTP** autoriza los objetivos, el **docente** los asigna al curso, el **estudiante** resuelve las actividades y el **apoderado** sigue su progreso. Es un MVP académico con datos ficticios.

| Inicio de sesión | Objetivos del docente | Desafío del estudiante | Progreso para el apoderado |
|:-:|:-:|:-:|:-:|
| <img src="docs/capturas/app-01-inicio.png" alt="Inicio de sesión con el logo de MPAZ PRO" width="200"> | <img src="docs/capturas/app-03-docente-objetivos.png" alt="El docente asigna objetivos de aprendizaje" width="200"> | <img src="docs/capturas/app-07-estudiante-actividad.png" alt="Desafío con retroalimentación inmediata" width="200"> | <img src="docs/capturas/app-19-apoderado-progreso.png" alt="Progreso del estudiante visto por el apoderado" width="200"> |

Todas las pantallas están en [Capturas](docs/documentacion.md#capturas).

## Qué demuestra

- **App Android:** MVVM con capa de dominio, navegación según los permisos de cuatro roles y estado con StateFlow.
- **Datos en el dispositivo:** Room conserva los resultados aunque el servidor no responda; DataStore guarda la sesión.
- **Backend:** tres microservicios independientes, cada uno con su base MySQL y con permisos por rol.
- **Recursos nativos:** cámara, lectura en voz alta y exportación de informes en JSON.
- **Pruebas:** 344 unitarias en la app y 167 en el backend.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| App | Kotlin 2.2, Jetpack Compose, Material 3, Room, DataStore, Retrofit |
| Backend | Java 17, Spring Boot 3.3.5, Spring Data JPA, BCrypt |
| Bases de datos | MySQL 8.4 en Docker; H2 como alternativa |
| Pruebas | JUnit, Kotest, MockK, Mockito, JaCoCo |

La app es la versión 2.0.4 (`versionCode` 6) y requiere Android 8.0 (API 26) o superior.

## Cómo ejecutarlo

Requiere Git, JDK 17, Docker con Compose, y Android Studio con SDK 35 y un emulador.

```bash
git clone https://github.com/miguelpastenm-web/acad-mpaz-pro.git
cd acad-mpaz-pro/backend
docker compose up -d
```

Cuando las tres bases estén `healthy`, arranca cada servicio en su propia terminal, desde `backend/`:

```bash
cd ms-resultados && ./mvnw spring-boot:run
```

```bash
cd ms-contenidos && ./mvnw spring-boot:run
```

```bash
cd ms-usuarios && ./mvnw spring-boot:run
```

Desde la raíz del repositorio, carga el catálogo de ejemplo:

```bash
bash docs/seed-objetivos.sh
```

Por último, abre `android-app/` en Android Studio y presiona **Run**. El paso a paso completo, con comprobaciones, uso sin Docker y un recorrido sugerido, está en [Ejecución desde cero](docs/documentacion.md#ejecución-desde-cero).

### Usuarios de prueba

`ms-usuarios` los crea al arrancar con la base vacía. Todos usan la contraseña `Mpaz2026`.

| Correo | Rol | Nombre |
|---|---|---|
| `utp@mpaz.cl` | Jefatura UTP | Patricia Soto |
| `docente@mpaz.cl` | Docente | Carolina Muñoz |
| `estudiante@mpaz.cl` | Estudiante (id 1, el estudiante de ejemplo de la app) | Martina Rojas |
| `apoderado@mpaz.cl` | Apoderado, ya vinculado con Martina Rojas | Jorge Rojas |

## Documentación

- [Documentación del proyecto](docs/documentacion.md): roles, funcionalidades, arquitectura, almacenamiento, permisos, pruebas, firma del APK, estructura y limitaciones.
- [Backend](backend/README.md): endpoints, reglas y ejemplos.

## Equipo

Proyecto académico, Ingeniería en Informática, Duoc UC.

Hecho en equipo por **Miguel Pasten y Fabián Aguilar**.

- **Miguel Pasten:** base de la app y navegación, formulario docente, cámara y exportación de reportes, microservicios de resultados, contenidos y usuarios, cuentas, roles y permisos, y MySQL con Docker.
- **Fabián Aguilar:** guardado local con Room (entidades, consultas y repositorio), registro de resultados, recuperación de la foto de perfil guardada, arreglos en los reportes, diseño azul de las pantallas, conexión de la app con el servicio de contenidos, recurso educativo con Dog CEO, pruebas de Room, contenidos y Dog CEO, y documentación inicial del backend.

Los commits de ambos se conservan en el historial.

## Versiones

| Versión | Qué es |
|---|---|
| [v1.0.0](https://github.com/miguelpastenm-web/acad-mpaz-pro/releases/tag/v1.0.0) | Primera entrega |
| [v2.0.3](https://github.com/miguelpastenm-web/acad-mpaz-pro/releases/tag/v2.0.3) | App con microservicios |
| [v2.0.4](https://github.com/miguelpastenm-web/acad-mpaz-pro/releases/tag/v2.0.4) | Firma fuera del repositorio |
| [v2.0.5](https://github.com/miguelpastenm-web/acad-mpaz-pro/releases/tag/v2.0.5) | Equipo y origen del proyecto en el README |
| [v2.0.6](https://github.com/miguelpastenm-web/acad-mpaz-pro/releases/tag/v2.0.6) | README ordenado y detalle en un solo documento |

Las versiones 2.0.5 y 2.0.6 solo cambian la documentación.

## Próximo paso

Inicio de sesión con token (JWT), para que el backend pueda comprobar la identidad del usuario. Está planificado, todavía no implementado.

## Licencia

Todavía no está definida.
