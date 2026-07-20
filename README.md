<<<<<<< HEAD
# 🧑‍💻 UpTask — Client

<div align="center">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="TailwindCSS" />
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=react-query&logoColor=white" alt="TanStack Query" />
</div>

<br />

**UpTask Client** is the frontend application for **UpTask**, a project and task management system designed to streamline workflow collaboration. It features an interactive, drag-and-drop Kanban board, user invitation, robust project status monitoring, and authentication.

🔗 **Backend Repository:** [UpTask Server](https://github.com/CamiloVelasquezBotero/UpTask-Server)

---

## 📖 Table of Contents

- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture & Patterns](#-architecture--patterns)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Author](#-author)

---

## ✨ Key Features

### 📁 Project Administration
- Full CRUD operations to create, view, update, and delete projects.
- Role differentiation showing clear labels for **Manager** and **Collaborator**.
- Authorization restrictions so that only the project manager can edit or delete projects.

### ✅ Kanban Task Board
- **5-stage task workflow**: `Pending` → `On Hold` → `In Progress` → `Under Review` → `Completed`.
- **Drag & Drop** functionality to easily transition tasks between states (powered by `@dnd-kit/core`).
- **Optimistic UI Updates** using TanStack Query to keep the interface highly responsive.
- Historical task log showing who changed the status and when.

### 📝 Task Notes & Comments
- Leave notes or updates on any specific task.
- Clean timestamping showing the author.
- Author-only delete rights on notes to maintain integrity.

### 👥 Team Collaborators
- Easily search users by email and add them to your project team.
- Team members can update task statuses and add comments.

### 🔐 Authentication Flow
- User signup with secure **6-digit email confirmation tokens**.
- JWT-based authentication for securing pages and API calls.
- Forgot password/Reset password workflow via email.

---

## 🛠 Tech Stack

- **Framework:** React 19 (TypeScript)
- **Tooling:** Vite 7
- **Styling:** Tailwind CSS v4, Headless UI, Chakra UI (Pin Input)
- **Data Fetching & State:** TanStack Query v5 (React Query)
- **Form Management:** React Hook Form
- **Routing:** React Router DOM 7
- **Validation:** Zod
- **API Client:** Axios (with custom interceptors)
- **Drag & Drop:** `@dnd-kit/core`
- **Notifications:** React Toastify

---

## 🏗 Architecture & Patterns

- **Optimistic Updates:** Immediate state updates on the client UI during drag-and-drop actions before the server responds.
- **Centralized Schemas:** Zod is used as the single source of truth for form verification and automatically generates TypeScript types.
- **Interceptors:** Axios interceptors seamlessly attach the JWT token to outgoing HTTP requests.
- **Custom Hooks:** Reusable, clean data operations hooks separating state from components.

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- The backend API running locally or deployed.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/CamiloVelasquezBotero/UpTask-Client.git
   cd UpTask-Client
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env.local` file in the root folder:
   ```env
   VITE_API_URL=http://localhost:4000/api
   ```

4. **Run the local development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 📁 Project Structure

```text
UpTask_Client/
├── public/                  # Static assets
├── src/
│   ├── api/                 # API client routes (Auth, Projects, Tasks, Team, Notes)
│   ├── components/          # UI Components (Modals, Forms, Task/Project specific UIs)
│   ├── hooks/               # Custom React Query hooks (useAuth, etc.)
│   ├── layouts/             # Page templates (AppLayout, AuthLayout)
│   ├── lib/                 # Core library configurations (Axios config)
│   ├── locales/             # Translations/dictionary setups
│   ├── types/               # Centralized Zod schemas & TypeScript types
│   ├── utils/               # Formatting and policy helpers
│   ├── views/               # Page views (Auth, Dashboard, Project details)
│   ├── main.tsx             # Entry point
│   ├── router.tsx           # React Router endpoints
│   └── index.css            # Tailwind CSS configurations
├── vite.config.ts           # Vite settings
└── package.json             # Scripts & dependencies
```

---

## 👨‍💻 Author

**Camilo Velásquez Botero**  
Full Stack Web Developer  
- [GitHub](https://github.com/CamiloVelasquezBotero)
- [LinkedIn](https://www.linkedin.com/in/camilodeveloper)

---
*If you liked this project, please consider giving it a ⭐ on GitHub!*
=======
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
>>>>>>> c96eab62c340a08bb1da2c49960144896e3daca2
