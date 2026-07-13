# UpTask Client

Frontend de **UpTask**, una aplicación de gestión de proyectos y tareas estilo Kanban. Permite crear proyectos, asignar colaboradores y administrar tareas mediante estados personalizables con soporte de drag & drop.

🔗 **Repositorio Backend:** [UpTask Server](https://github.com/CamiloVelasquezBotero/UpTask-Server)
🌐 **Demo:** [Ver aplicación en vivo](https://up-task-mern-type-script-react-quer.vercel.app)

> **Cuenta de prueba**
> Usuario: `correo@correo.com`
> Contraseña: `password`

> ⚠️ El backend está desplegado en un hosting gratuito, por lo que la primera petición puede tardar ~50 segundos en responder mientras el servidor se activa.

---

## Funcionalidades

- **Gestión de proyectos**: creación de proyectos con nombre de cliente, nombre del proyecto y descripción.
- **Gestión de tareas**: cada tarea pertenece a un estado (`pendiente`, `en espera`, `en progreso`, `en revisión`, `completado`).
- **Drag & Drop**: cambio de estado de tareas arrastrándolas entre columnas, o mediante selección manual.
- **Colaboradores**: los proyectos permiten agregar colaboradores, quienes pueden añadir notas y actualizar el estado de las tareas en las que trabajan.
- **Autenticación**: registro, login y confirmación de cuenta vía correo electrónico con JWT.
- **Rendimiento**: renderizado optimizado mediante componentes específicos para evitar renders innecesarios.

---

## Tecnologías

### Frontend (este repositorio)

| Tecnología | Uso |
|---|---|
| React + TypeScript | UI |
| Vite | Bundler |
| TanStack Query (React Query) | Manejo de estado del servidor |
| React Router DOM | Enrutamiento |
| Zod | Validación de esquemas |
| Tailwind CSS + Chakra UI | Estilos |
| HeadlessUI | Componentes accesibles |
| dnd-kit/core | Drag and drop |
| Axios | Cliente HTTP |
| React Toastify | Notificaciones |

### Backend

| Tecnología | Uso |
|---|---|
| Node.js + Express | Servidor y enrutamiento |
| TypeScript | Tipado estático |
| MongoDB + Mongoose | Base de datos y modelado |
| JSON Web Token | Autenticación |
| Bcrypt | Hashing de contraseñas |
| Nodemailer | Envío de correos de confirmación |
| Cors / dotenv / Morgan | Configuración y logging |

---

## Arquitectura

Este repositorio ([UpTask Client](https://github.com/CamiloVelasquezBotero/UpTask-Client)) consume la API REST expuesta por el [servidor](https://github.com/CamiloVelasquezBotero/UpTask-Server). Ambos proyectos forman parte del sistema **UpTask**.

---

## Repositorios relacionados

- 🔗 Backend: [UpTask Server](https://github.com/CamiloVelasquezBotero/UpTask-Server)

---

## Autor

**Camilo Velasquez Botero**
[GitHub](https://github.com/CamiloVelasquezBotero)
