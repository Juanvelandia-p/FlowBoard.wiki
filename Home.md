# FlowBoard: Plataforma ágil de colaboración en tiempo real para micro-equipos
![image](https://github.com/user-attachments/assets/8a7a9087-df52-40f6-b49c-f2848f92481b)

## Autor
Sebastián Velandia

## Resumen
FlowBoard es una plataforma web que permite a micro-equipos organizar sus proyectos utilizando metodologías ágiles (Scrum o Kanban), incorporando funcionalidades de colaboración en tiempo real como edición simultánea de tareas, votaciones, chats integrados y reuniones diarias (Daily Stand-ups). Su enfoque está en mejorar la productividad de equipos pequeños o freelancers que requieren agilidad sin la complejidad de herramientas empresariales.

---

## Descripción

### Antecedentes
Herramientas como Trello o Jira han permitido a los equipos colaborar en la gestión de tareas y proyectos. Sin embargo, presentan limitaciones para equipos pequeños o personas independientes que necesitan trabajar de manera más directa, ágil y en tiempo real. Estas plataformas a menudo no incluyen funciones como planificación colaborativa, presencia de usuarios activos o módulos integrados para daily stand-ups.

![image](https://github.com/user-attachments/assets/f3f653bc-5166-4c5a-a280-6244a4fabfe7)
![image](https://github.com/user-attachments/assets/79833876-3716-49f4-8737-8c25d95e2f20)

### Problema que se resuelve
Equipos pequeños (estudiantes, startups, freelancers) carecen de herramientas centradas en su escala de trabajo y que ofrezcan una experiencia de colaboración profunda. FlowBoard busca:

- Permitir la gestión ágil de proyectos sin sobrecarga.
- Habilitar la edición y visualización de tareas en tiempo real.
- Automatizar y registrar las reuniones de seguimiento diarias.
- Mejorar la transparencia y comunicación entre los miembros del equipo.

### Características clave

- Gestión de proyectos y tareas por tablero (Scrum/Kanban).
- Colaboración en tiempo real mediante WebSocket: edición en vivo, presencia activa, chat.
- Módulo de Daily Stand-Up con turnos, seguimiento y registro.
- Roles de usuario (miembro, líder).
- Notificaciones y reportes de avance.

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

## Historias de Usuario

### Historia 1: Registro y autenticación
**Como** nuevo usuario  
**Quiero** poder registrarme e iniciar sesión  
**Para** acceder a mis proyectos personales y colaborar con otros

**Criterios de aceptación:**
- Debo poder registrarme con nombre, correo y contraseña.
- Debo poder iniciar sesión con mis credenciales.
- Debo recibir un token de autenticación (JWT).
- El sistema debe impedir el acceso sin autenticación.

---

### Historia 2: Crear un proyecto y un equipo
**Como** usuario autenticado  
**Quiero** poder crear un nuevo proyecto y asignar miembros a un equipo  
**Para** empezar la gestión de tareas

**Criterios de aceptación:**
- Debo poder definir nombre, descripción y tipo de proyecto (Scrum o Kanban).
- Debo poder invitar miembros al equipo mediante correo.
- Los miembros deben ver el nuevo proyecto en su panel.

---

### Historia 3: Visualizar tablero y tareas en tiempo real
**Como** miembro del equipo  
**Quiero** poder ver y editar tareas en un tablero en tiempo real  
**Para** mantenerme sincronizado con mis compañeros

**Criterios de aceptación:**
- Los cambios en una tarjeta (descripción, estado, asignado) deben reflejarse automáticamente a los demás.
- Al mover tareas entre columnas, el cambio debe verse instantáneamente.
- Debo poder ver quién está conectado al tablero en ese momento.

---

### Historia 4: Realizar Daily Stand-Up
**Como** miembro del equipo  
**Quiero** tener un módulo de daily stand-up donde cada quien pueda responder las preguntas diarias  
**Para** mantener el seguimiento del trabajo del equipo

**Criterios de aceptación:**
- El sistema debe notificar a los usuarios cuando comienza una daily.
- Cada usuario debe responder: "¿Qué hice ayer?", "¿Qué haré hoy?", "¿Qué bloqueos tengo?".
- Las respuestas deben mostrarse a todos en tiempo real.
- Si un usuario no se conecta, debe poder responder de forma asíncrona.

---

### Historia 5: Chat por tarea
**Como** miembro del equipo  
**Quiero** poder hablar con otros sobre una tarea específica desde su vista  
**Para** mantener la conversación centralizada

**Criterios de aceptación:**
- Cada tarjeta debe tener un chat en tiempo real.
- Los mensajes deben ser persistentes.
- Debo recibir una notificación si hay mensajes nuevos mientras no estoy viendo la tarjeta.

---

### Historias futuras sugeridas
- Votaciones tipo planning poker.
- Resumen de avances por sprint.
- Dashboard de productividad personal.
