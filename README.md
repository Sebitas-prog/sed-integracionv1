# SED - Sistema de Evaluación Docente

Plataforma completa para evaluación docente en la Universidad Nacional Agraria de la Selva (UNAS), compuesta por un **frontend React 18/Vite** y un **backend Spring Boot**. Permite a estudiantes, docentes, comisión y administradores gestionar evaluaciones de forma **anónima, segura y basada en datos**.

---

## 📋 Descripción General

- **Estudiante:** califica con estrellas (1-5) y comentarios anónimos, ve su historial y el estado de cursos (Evaluar/Ya evaluado).
- **Docente:** revisa resúmenes anónimos por curso/sección con gráficos y tablas, puede exportar reportes.
- **Comisión:** administra periodos, crea instrumentos (módulos/preguntas), asigna a secciones y consulta métricas de avance por periodo.
- **Administrador:** gestiona usuarios, criterios de evaluación, cursos y estadísticas globales.

**Objetivos:**

1. Mejorar la calidad educativa con retroalimentación continua.
2. Garantizar transparencia institucional con evaluaciones anónimas.
3. Apoyar decisiones académicas basadas en datos reales.
4. Facilitar la elección de cursos con referencias de estudiantes.

---

## 🧭 Monorepo / Componentes

- **Frontend (React 18 + Vite):** SPA organizada con arquitectura **Feature-Sliced Design (FSD)**, consumo de API, formularios dinámicos por rol y protección de rutas.
- **Backend (Spring Boot):** API REST con JWT, Flyway y métricas por rol; gestiona periodos, secciones, instrumentos, matrículas y evaluaciones.

---

## 🚀 Cómo correr

### Frontend

Requisitos: Node.js >= 18.x, npm >= 9.x.

1. Configura `.env.development` o `.env.local`:

```env
VITE_API_URL=http://localhost:8080/api
VITE_API_TIMEOUT=10000
VITE_TOKEN_KEY=sed_token
```

2. Instala y levanta:

```bash
npm install
npm run dev
# producción
npm run build
```

La app corre en `http://localhost:5173`.

### Backend

Requisitos: JDK 17, Maven, PostgreSQL.

1. Variables (ej. `application.yml`):

```env
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/sed
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=postgres
JWT_SECRET=tu_secreto
JWT_EXPIRATION=86400000
```

2. Ejecuta migraciones (Flyway se lanza al iniciar; revisa `db/migration/V10__...`, `V11__...`, `V12__...`).
3. Corre la app:

```bash
mvn spring-boot:run
# o
mvn -DskipTests compile
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

Salud: `GET http://localhost:8080/actuator/health`.

---

## 🏗️ Arquitectura

### Frontend (FSD simplificada)

Capas: App (config), Pages (rutas), Features (funcionalidades), Entities (modelos), Shared (común).

Rutas y piezas clave:

- `src/app/routes/AppRouter.jsx` – rutas por rol.
- `src/shared/api/apiClient.js` – Singleton Axios con interceptor JWT/redirecciones 401/403.
- Layouts por rol en `src/shared/ui/layouts/`.
- Features:
  - Comisión: `features/evaluacion-comision/api/instrumentosApi.js`, hooks `useComisionData`, `useSeccionesPeriodo`.
  - Estudiante: `features/evaluacion-estudiante/api/cursosEstudianteApi.js`, `api/evaluacionesApi.js`, hook `useEstudianteData`.
  - Docente: `features/evaluaciones-docente/api/resumenDocenteApi.js`, hook `useDocenteData`.
  - Cursos comunes: `features/cursos/api`.
- Pages destacadas:
  - Comisión: `pages/comision/ComisionCrearEvaluacion.jsx`, `ComisionPeriodos.jsx`, `ComisionEvaluaciones.jsx`.
  - Docente: `pages/docente/DocenteEvaluaciones.jsx`.
  - Estudiante: `pages/estudiante/EstudianteDashboard.jsx`, `EstudianteEvaluar.jsx`, `EstudiantePerfil.jsx`.

### Backend (paquetes principales)

- `config/` – Seguridad (JWT), CORS.
- `domain/entities/` – JPA: Periodo, Seccion, Instrumento, Modulo, Pregunta, Matricula, Evaluacion, EvaluacionPendiente, Usuario, Docente, Estudiante.
- `domain/enums/` – catálogos (Modalidad, EstadoEvaluacionPendienteEnum, etc.).
- `application/dto/request|response/` – DTOs de entrada/salida.
- `application/usecases/` – casos de uso, p.ej.:
  - `evaluacion/AsignarInstrumentoASeccionUseCase.java` (crea pendientes al asignar).
  - `evaluacion/CreateEvaluacionUseCase.java` (registra respuestas y completa pendiente).
  - `evaluacion/GetResumenEvaluacionDocenteUseCase.java` (promedios y detalle anónimo).
  - `evaluacion/GetMetricasPeriodoUseCase.java` (tasa de respuesta/progreso).
  - `curso/GetCursosEstudianteUseCase.java`, `curso/GetCursosDocenteUseCase.java`.
- `infrastructure/implementations/` – servicios concretos (MatriculaServiceImpl, SeccionServiceImpl, InstrumentoServiceImpl, etc.).
- `infrastructure/persistence/repositories/` – repos JPA (EvaluacionRepository, EvaluacionPendienteRepository, SeccionRepository…).
- `presentation/controllers/` – controladores por rol/módulo.
- `resources/db/migration/` – migraciones Flyway (V10–V12 instrumentos/asignación/pendientes, seeds académicos V5–V8, etc.).

---

## 🔗 Endpoints Relevantes

- **Auth:** `/api/auth/**`.
- **Periodos/Secciones (comisión):** `/api/periodos/**`, `/api/comision/periodos/{id}/secciones`.
- **Instrumentos (comisión):** `GET/POST/PUT /api/instrumentos`, `POST /api/instrumentos/asignar`.
- **Cursos por rol:** `/api/estudiante/cursos?estudianteId&periodoId`, `/api/docente/cursos?docenteId&periodoId`.
- **Evaluaciones:** `POST /api/evaluaciones` (matriculaId, instrumentoId, respuestas[preguntaId, valor, comentario]); `GET /api/docente/evaluaciones/resumen?seccionId=...`.
- **Métricas comisión:** `/api/comision/periodos/{periodoId}/metricas`.

---

## 🔐 Seguridad

- Autenticación con **JWT** y protección de rutas por rol (frontend y backend).
- Validación de permisos en cada request, redirecciones 401/403 y anonimato garantizado en evaluaciones.
- CORS configurado en el backend.

---

## 🧪 Testing

- Frontend:

```bash
npm run test
npm run test:coverage
npm run test:watch
```

- Backend:

```bash
mvn test
mvn clean
mvn -DskipTests compile
```

---

## 🗺️ Roadmap (Frontend)

- MVP completo: autenticación, evaluación básica, dashboards y reportes.
- Próximo: notificaciones en tiempo real, reportes avanzados, integración académica, app móvil.
- Futuro: IA para análisis de comentarios, recomendaciones, badges, API pública.

---

## 👥 Equipo

Team Zentry – Universidad Nacional Agraria de la Selva.

- Tarazona Benancio, Paul Marco — Project Manager / Developer
- Ramirez Pezo, Sebasthian Piero — Backend / Developer
- Ordoñez Silva, Yonel Junior — Backend / Developer
- Henriquez Moya, Sergio Andres — Frontend / Documentation
- Oriundo Tafur, Josue Sebastian — Frontend / Documentation

---

## 📝 Licencia y Contacto

Proyecto académico (MIT) para la **Universidad Nacional Agraria de la Selva (UNAS)**.

- 📧 informes@unas.edu.pe
- 🌐 https://www.unas.edu.pe

<div align="center">

**Hecho con ❤️ por Zentry Corp**

</div>
