# FlowBoard: Plataforma ágil de colaboración en tiempo real para micro-equipos
![image](https://github.com/user-attachments/assets/8a7a9087-df52-40f6-b49c-f2848f92481b)

## Autor
Sebastián Velandia

## Resumen
FlowBoard es una plataforma web de colaboración ágil en tiempo real diseñada para múltiples equipos que trabajan de manera simultánea pero en contextos independientes. La aplicación permite organizar tareas con metodologías ágiles (Scrum ), coordinar reuniones diarias (Daily Stand-Ups), editar tarjetas en tiempo real y facilitar la comunicación directa mediante chats por tarea. Su enfoque está en contextos como grupos académicos, hackatones o comunidades de práctica, donde más de 10 usuarios pueden trabajar colaborativamente, de forma organizada y sin la complejidad de plataformas corporativas

---

## Descripción

### Antecedentes
Existen plataformas como Trello, Jira y Asana que ofrecen herramientas de gestión de tareas y colaboración. Sin embargo, estas están orientadas principalmente a equipos medianos o grandes y no contemplan una experiencia sencilla y fluida para múltiples micro-equipos concurrentes que requieran coordinación ligera pero efectiva, especialmente en contextos académicos o de formación.

![image](https://github.com/user-attachments/assets/f3f653bc-5166-4c5a-a280-6244a4fabfe7)
![image](https://github.com/user-attachments/assets/79833876-3716-49f4-8737-8c25d95e2f20)

### Problema que se resuelve
En ambientes educativos o colaborativos temporales (como cursos universitarios, bootcamps, hackatones, talleres), se necesita una herramienta que:

-Permita la creación de múltiples equipos independientes dentro de una misma plataforma.

-Ofrezca colaboración en tiempo real para edición y comunicación sin fricción.

-Integre funcionalidades básicas de Scrum sin requerir configuración compleja.

-Escale fácilmente para ser usada por más de 10 usuarios simultáneamente.

### Características clave

-Múltiples equipos y tableros concurrentes.

-Colaboración en tiempo real con WebSockets (edición, chat, presencia).

-Módulo estructurado de Daily Stand-Up, síncrono o asincrónico.

-Roles: miembro, líder de equipo, observador (monitor).

-Reportes por usuario, equipo o proyecto.

-Experiencia ligera y accesible desde navegador.

### Arquitectura propuesta

Frontend (React)
│
├── WebSocket Client (STOMP/SockJS)
├── REST API Client
│
└── Backend (Spring Boot)
├── API REST (Spring MVC)
├── WebSocket Server
└── PostgreSQL (persistencia)

Autenticación: JWT



## ✅ Requisitos de calidad

### Seguridad
- **Autenticación JWT**: Todas las operaciones protegidas requieren un token válido.
- **Roles y permisos**: Acceso restringido por rol (miembro, líder, observador, admin).
- **CORS configurado**: Solo el frontend autorizado puede consumir la API.
- **Protección de datos**: Contraseñas encriptadas, datos sensibles en tránsito protegidos (HTTPS).
- **Validación de entrada**: Entradas validadas y sanitizadas en backend y frontend.

---

### Alta disponibilidad
- **Despliegue en Azure**:
  - Backend con **Azure App Service**
  - Frontend con **Azure Static Web Apps**
- **Base de datos gestionada**: Azure Cosmos DB (MongoDB API)
  - Replicación y respaldo automático
- **Balanceo de carga**: Azure App Service puede escalar horizontalmente bajo demanda.
- **Monitoreo y alertas**: Azure Application Insights para seguimiento de salud y errores.
- **Despliegue sin downtime**: Actualizaciones continuas sin afectar la disponibilidad del servicio.
## Historias de Usuario

---

### Historia 1: Registro y autenticación  
**Como** nuevo usuario  
**Quiero** poder registrarme e iniciar sesión  
**Para** acceder a los equipos y tableros de los que formo parte

**Criterios de aceptación:**
- El sistema debe permitir el registro con correo electrónico y contraseña segura.
- El inicio de sesión debe estar protegido con JWT.
- Cada usuario debe visualizar únicamente los equipos y tableros en los que está registrado.

---

### Historia 2: Crear equipo y tablero  
**Como** usuario autenticado  
**Quiero** poder crear un nuevo equipo y su tablero de tareas  
**Para** comenzar un proyecto con mis compañeros

**Criterios de aceptación:**
- Se debe permitir la creación de equipos con nombre y descripción.
- Los usuarios deben poder invitar a otros mediante correo electrónico.
- Cada equipo debe estar asociado a un tablero configurable como Scrum o Kanban.
- Los usuarios invitados deben poder visualizar el equipo en su panel personal tras aceptar la invitación.

---

### Historia 3: Visualizar tareas en tiempo real  
**Como** miembro de un equipo  
**Quiero** ver y editar tareas del tablero en tiempo real  
**Para** mantenerme sincronizado con mis compañeros

**Criterios de aceptación:**
- Los cambios en las tarjetas deben reflejarse instantáneamente mediante WebSockets.
- El movimiento de tareas entre columnas debe ser visible para todos los usuarios conectados.
- El sistema debe mostrar qué usuarios están conectados al tablero en ese momento.

---

### Historia 4: Daily Stand-Up  
**Como** miembro de equipo  
**Quiero** participar en un daily estructurado  
**Para** reportar avances y bloqueos al equipo

**Criterios de aceptación:**
- Debe haber una sección para registrar respuestas a: "¿Qué hice ayer?", "¿Qué haré hoy?" y "¿Qué me bloquea?".
- Las respuestas deben ser visibles en tiempo real para los demás miembros del equipo.
- El sistema debe permitir completar el daily de forma asincrónica.
- Debe mantenerse un historial de los dailies por fecha y usuario.

---

### Historia 5: Chat en tareas  
**Como** colaborador  
**Quiero** conversar sobre una tarea específica  
**Para** resolver dudas o compartir información de forma centralizada

**Criterios de aceptación:**
- Cada tarjeta debe contar con un chat en tiempo real.
- Los mensajes deben ser persistentes y accesibles para todos los miembros del equipo.
- El sistema debe notificar sobre nuevos mensajes mientras se está en línea.

---

### Historia 6: Observador global  
**Como** administrador del sistema  
**Quiero** ver métricas de uso por equipo, usuario y proyecto  
**Para** monitorear el desempeño general

**Criterios de aceptación:**
- Debe existir un dashboard que muestre tareas creadas, cerradas y participación en dailies.
- El administrador debe poder acceder como observador a los tableros de todos los equipos.
- Las estadísticas deben poder filtrarse por equipo, usuario y fechas específicas.

