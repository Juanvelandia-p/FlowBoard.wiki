Para el correcto diseño de esta aplicación web, se presentan los respectivos diagramas

# Diagrama de Componentes
## 1. Visión General

El sistema está dividido en tres subsistemas principales:

- **Frontend**
- **Backend**
- **Base de datos**

Estos subsistemas se comunican mediante protocolos estándar como HTTPS, WebSocket (WSS) y TCP.

---

## 2. Frontend

El frontend está compuesto por un conjunto de componentes de interfaz de usuario (UI) que interactúan con el backend para presentar datos y recibir instrucciones del usuario.

### Componentes UI

- **Board**: Módulo principal para la visualización del flujo de trabajo o tareas.
- **MainMenu**: Componente de navegación general de la aplicación.
- **Logo**: Representa el identificador visual o institucional del sistema.
- **TeamPanel**: Muestra información del equipo o los usuarios que participan en el sistema.
- **Notifications**: Componente encargado de mostrar notificaciones en tiempo real al usuario.

### Comunicación

- **HTTPS (puerto 443)**: Utilizado para enviar solicitudes HTTP al backend mediante una API REST.
- **WSS (puerto 443)**: Canal de comunicación en tiempo real mediante WebSocket, utilizado para actualizaciones dinámicas como cambios en el tablero, mensajes o notificaciones.

---

## 3. Backend

El backend implementa una arquitectura en capas con responsabilidades claramente separadas.

### JWT Auth Filter

- **Descripción**: Filtro que intercepta las solicitudes HTTP entrantes para validar tokens JWT.
- **Propósito**: Garantizar la autenticación del usuario antes de permitir el acceso a los controladores.

### Controllers

- **Función**: Manejan las solicitudes HTTP una vez autenticadas.
- **Tareas**: Interpretan peticiones, validan datos y delegan la lógica de negocio a los servicios.

### Services

- **Responsabilidad**: Contiene la lógica de negocio central.
- **Relaciones**:
  - Interactúa con los controladores.
  - Llama a los repositorios para persistencia de datos.

### Repository

- **Propósito**: Abstracción para el acceso a la base de datos.
- **Tecnología probable**: Spring Data u otro framework ORM.
- **Comunicación**: Utiliza TCP para interactuar con el servidor de base de datos.

### WebSocketServer

- **Rol**: Componente encargado de manejar las conexiones WebSocket.
- **Funcionalidad**: Permite comunicación bidireccional en tiempo real entre frontend y backend.

---

## 4. Base de Datos

- **Componente**: `Database Flowchart` (representación lógica del modelo de datos).
- **Puerto TCP: 27017** (comúnmente asociado a MongoDB).
- **Conexión**: Exclusiva desde la capa de servicios a través de los repositorios.


<img width="2501" height="1701" alt="Components (2)" src="https://github.com/user-attachments/assets/bdbaf24b-dac4-4e44-bb5b-db9b31037dd1" />

# Diagrama de Infraestructura
## Infraestructura del Sistema

El sistema se encuentra desplegado en un entorno completamente en la nube, aprovechando servicios gestionados tanto de **Microsoft Azure** como de **MongoDB Atlas**. A continuación se describen los principales elementos de la arquitectura y su función dentro del ecosistema:

- **Cliente Web**: Los usuarios acceden al sistema mediante un navegador, estableciendo conexiones seguras por medio de los protocolos HTTPS (para el frontend) y WSS (para comunicaciones en tiempo real si es requerido).

- **Azure Front Door**: Actúa como punto de entrada global para el tráfico de la aplicación. Proporciona balanceo de carga, enrutamiento inteligente y terminación SSL. Su objetivo es optimizar la disponibilidad y el rendimiento del acceso al sistema.

- **Frontend (Azure Static Web Apps)**: La interfaz de usuario está construida con React y alojada en el servicio de Static Web Apps de Azure, lo cual permite una entrega rápida del contenido estático mediante una CDN integrada.

- **Backend (Azure App Service)**: La lógica de negocio y los servicios del sistema están implementados en Spring Boot. Este backend se ejecuta como una aplicación web en Azure App Service, lo que facilita el despliegue continuo, escalabilidad automática y monitoreo integrado.

- **Base de Datos (MongoDB Atlas)**: La persistencia de datos está garantizada mediante una base de datos NoSQL en la nube. MongoDB Atlas proporciona alta disponibilidad, escalabilidad horizontal, copias de seguridad automáticas y herramientas de monitoreo avanzadas.

Esta infraestructura modular y basada en servicios gestionados permite al sistema escalar de forma eficiente, reducir la carga operativa y garantizar altos niveles de disponibilidad, seguridad y rendimiento.

<img width="2413" height="989" alt="Infraestructure (1)" src="https://github.com/user-attachments/assets/d0075924-e89d-4b79-a490-8088c8b526a3" />

# Diagrama de clases
![1](https://github.com/user-attachments/assets/df99eda3-5c9c-4072-894b-966cf0e0c8ba)

