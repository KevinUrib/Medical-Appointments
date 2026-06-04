# Medical Appointments Platform

Sistema de gestión de citas médicas desarrollado con arquitectura de microservicios. Permite a pacientes reservar citas con médicos, gestionar su historial clínico y realizar pagos en línea. Construido como proyecto de portafolio personal aplicando buenas prácticas de desarrollo backend y frontend.

---

## Tabla de contenidos

- [Descripción general](#descripción-general)
- [Arquitectura](#arquitectura)
- [Microservicios](#microservicios)
- [Stack tecnológico](#stack-tecnológico)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos previos](#requisitos-previos)
- [Levantar el entorno local](#levantar-el-entorno-local)
- [Documentación de APIs](#documentación-de-apis)
- [Historias de usuario implementadas](#historias-de-usuario-implementadas)
- [Roadmap](#roadmap)
- [Autor](#autor)

---

## Descripción general

La plataforma resuelve una necesidad real en el sector salud de LATAM: muchas clínicas y consultorios privados aún gestionan sus citas por teléfono o WhatsApp. Este sistema digitaliza el proceso completo, desde el registro del paciente hasta la confirmación del pago y el envío de recordatorios automáticos.

### Funcionalidades principales

- Registro e inicio de sesión con roles diferenciados: paciente, médico y administrador
- Visualización de disponibilidad de médicos por especialidad
- Reserva, cancelación y reprogramación de citas
- Historial clínico por paciente con notas de consulta por médico
- Notificaciones por email: confirmación de cita y recordatorio 24 horas antes
- Pago de consultas integrado con Stripe
- Panel administrativo con reportes financieros

---

## Arquitectura

El sistema está construido sobre una arquitectura de microservicios con las siguientes características:

- **API Gateway centralizado** como único punto de entrada para el frontend
- **Service Discovery con Eureka** para resolución dinámica de instancias
- **Comunicación síncrona** entre servicios mediante REST/HTTP
- **Comunicación asíncrona** mediante RabbitMQ para eventos de citas y notificaciones
- **Bases de datos independientes** por microservicio (PostgreSQL y MongoDB)
- **Contenerización completa** con Docker Compose para entorno local
- **Manifiestos Kubernetes** preparados para despliegue en cloud

```
Cliente (Angular 19)
        │
        ▼
  API Gateway :8080
  (Spring Cloud Gateway + JWT)
        │
   ┌────┴─────────────────────────────────┐
   │                                      │
auth-service    user-service    agenda-service
   │                                      │
   └──────────────────────────────────────┘
                                          │
                                    RabbitMQ
                                          │
                          notification-service   payment-service
                                          │
                              historial-service
```

---

## Microservicios

| Servicio | Puerto | Base de datos | Responsabilidad |
|---|---|---|---|
| `gateway-service` | 8080 | — | Enrutamiento, validación JWT |
| `auth-service` | 8081 | PostgreSQL | Registro, login, tokens JWT |
| `user-service` | 8082 | PostgreSQL | Perfiles de pacientes y médicos |
| `agenda-service` | 8083 | PostgreSQL | Horarios, reservas, disponibilidad |
| `historial-service` | 8084 | MongoDB | Notas clínicas, diagnósticos |
| `notification-service` | 8085 | — | Emails, recordatorios vía RabbitMQ |
| `payment-service` | 8086 | PostgreSQL | Pagos con Stripe, historial de transacciones |

---

## Stack tecnológico

### Backend
- Java 21 LTS
- Spring Boot 3.3.x
- Spring Cloud Gateway
- Spring Cloud Netflix Eureka
- Spring Security + JWT (jjwt)
- Spring Data JPA (PostgreSQL)
- Spring Data MongoDB
- Spring AMQP (RabbitMQ)
- Flyway (migraciones de base de datos)
- Quartz Scheduler (recordatorios)
- JavaMailSender + Thymeleaf (emails)
- Springdoc OpenAPI (Swagger UI)
- JUnit 5 + Mockito + Testcontainers

### Frontend
- Angular 19 (standalone components + Signals)
- Angular Material / PrimeNG
- FullCalendar Angular
- Angular HttpClient con interceptores JWT

### Infraestructura
- Docker + Docker Compose
- PostgreSQL 16
- MongoDB 7
- RabbitMQ 3.13
- Redis 7
- Prometheus + Grafana (métricas)
- Kubernetes (manifiestos para despliegue cloud)

---

## Estructura del repositorio

```
medical-appointments/
├── backend/
│   ├── gateway-service/
│   ├── auth-service/
│   ├── user-service/
│   ├── agenda-service/
│   ├── historial-service/
│   ├── notification-service/
│   └── payment-service/
├── frontend/
│   └── angular-app/
├── docker/
│   └── docker-compose.yml
├── k8s/
│   ├── auth/
│   ├── user/
│   ├── agenda/
│   ├── historial/
│   ├── notification/
│   ├── payment/
│   ├── gateway/
│   └── infra/
└── README.md
```

Cada microservicio en `backend/` es un proyecto Maven independiente con su propio `pom.xml`, ciclo de build y Dockerfile. La estructura interna de cada servicio sigue el patrón:

```
[nombre]-service/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/medicalapp/[nombre]service/
    │   │   ├── controller/
    │   │   ├── service/
    │   │   ├── repository/
    │   │   ├── model/          (o document/ en historial-service)
    │   │   ├── dto/
    │   │   ├── security/       (solo en auth-service)
    │   │   ├── messaging/      (servicios con RabbitMQ)
    │   │   ├── exception/
    │   │   └── config/
    │   └── resources/
    │       ├── application.yml
    │       └── db/migration/   (scripts Flyway)
    └── test/
```

---

## Requisitos previos

Asegúrate de tener instaladas las siguientes herramientas antes de clonar el proyecto:

| Herramienta | Versión mínima | Verificar con |
|---|---|---|
| Java (Temurin) | 21 | `java -version` |
| Maven | 3.9 | `mvn -version` |
| Node.js | 20 | `node -v` |
| Angular CLI | 19 | `ng version` |
| Docker Desktop | 4.x | `docker -v` |
| Docker Compose | 2.x | `docker compose version` |
| Git | 2.x | `git --version` |

> Para la fase de Kubernetes (opcional en local): instalar [Minikube](https://minikube.sigs.k8s.io/) y `kubectl`.

---

## Levantar el entorno local

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/medical-appointments.git
cd medical-appointments
```

### 2. Levantar la infraestructura con Docker Compose

```bash
cd docker
docker compose up -d
```

Esto levanta: PostgreSQL, MongoDB, RabbitMQ, Redis y la interfaz web de RabbitMQ.

| Servicio | URL |
|---|---|
| RabbitMQ Management UI | http://localhost:15672 (guest/guest) |
| PostgreSQL | localhost:5432 |
| MongoDB | localhost:27017 |
| Redis | localhost:6379 |

### 3. Arrancar los microservicios (en orden)

```bash
# Desde cada carpeta de servicio
cd backend/gateway-service && mvn spring-boot:run
cd backend/auth-service    && mvn spring-boot:run
cd backend/user-service    && mvn spring-boot:run
# ... resto de servicios
```

### 4. Arrancar el frontend

```bash
cd frontend/angular-app
npm install
ng serve
```

La aplicación estará disponible en `http://localhost:4200`.

---

## Documentación de APIs

Cada microservicio expone su Swagger UI de forma independiente:

| Servicio | Swagger UI |
|---|---|
| Auth service | http://localhost:8081/swagger-ui.html |
| User service | http://localhost:8082/swagger-ui.html |
| Agenda service | http://localhost:8083/swagger-ui.html |
| Historial service | http://localhost:8084/swagger-ui.html |
| Notification service | http://localhost:8085/swagger-ui.html |
| Payment service | http://localhost:8086/swagger-ui.html |

---

## Historias de usuario implementadas

### Auth service
- [x] US-001 — Registro de paciente con email y contraseña
- [x] US-002 — Inicio de sesión con detección de rol

### User service
- [x] US-003 — Completar perfil de paciente
- [x] US-004 — Registro de médicos por administrador

### Agenda service
- [x] US-005 — Reservar cita en horario disponible
- [x] US-006 — Cancelar cita con anticipación mínima
- [x] US-007 — Ver agenda del día como médico
- [x] US-008 — Bloquear franjas horarias

### Historial service
- [x] US-009 — Registrar notas de consulta como médico
- [x] US-010 — Consultar historial clínico como paciente

### Notification service
- [x] US-011 — Email de confirmación al reservar cita
- [x] US-012 — Recordatorio automático 24h antes

### Payment service
- [x] US-013 — Pago de consulta al momento de reservar
- [x] US-014 — Reporte financiero por período (admin)

> Marca cada historia como completada (`[x]`) a medida que avances en el desarrollo.

---

## Roadmap

- [ ] Fase 1 — Infraestructura base y Docker Compose
- [ ] Fase 2 — Auth service y User service
- [ ] Fase 3 — Agenda service e Historial service
- [ ] Fase 4 — Notification service y Payment service
- [ ] Fase 5 — Observabilidad, tests y manifiestos Kubernetes
- [ ] Fase 6 — Despliegue en proveedor cloud (AWS / GCP)

---

## Autor

Desarrollado por **[Tu nombre]** como proyecto de portafolio personal.

- GitHub: [@tu-usuario](https://github.com/tu-usuario)
- LinkedIn: [linkedin.com/in/tu-perfil](https://linkedin.com/in/tu-perfil)
- Email: tu-email@ejemplo.com

---

> Este proyecto está en desarrollo activo. La arquitectura y las decisiones técnicas están documentadas como parte del proceso de aprendizaje y mejora continua.