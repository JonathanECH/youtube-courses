<div align="center">

# 📺 YouTube Courses Monorepo

**Monorepo personal con los cursos, prácticas y proyectos que estudio en YouTube.**  
*Personal monorepo for the courses, exercises, and projects I study on YouTube.*

[🇪🇸 Español](#espanol) · [🇺🇸 English](#english)

<br />

![YouTube Learning](https://img.shields.io/badge/YouTube-Courses-FF0000?style=for-the-badge&logo=youtube&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)

</div>

---

<a id="espanol"></a>
## 🇪🇸 Español

### 🎯 Sobre este repositorio

Este es un **monorepo de aprendizaje personal** donde organizo y guardo el código, los ejercicios y los apuntes de los cursos que voy estudiando en YouTube.  
Cada curso vive en su propia carpeta, agrupado por área técnica, para mantener todo centralizado, limpio y fácil de consultar.

### 📚 Catálogo de cursos

#### ⚙️ Backend

| Curso | Carpeta | Stack | Estado | Recurso |
| :--- | :--- | :--- | :---: | :---: |
| **Prisma Course** | [`backend/prisma-course`](./backend/prisma-course) | TypeScript, Prisma 7, SQLite, pnpm | ![En progreso](https://img.shields.io/badge/En_progreso-F59E0B?style=flat-square) | Por agregar |
| **Node.js Course** | [`backend/node-course`](./backend/node-course) | Node.js | ![Próximamente](https://img.shields.io/badge/Pr%C3%B3ximamente-6B7280?style=flat-square) | Por agregar |

### 🗂️ Estructura del monorepo

```text
youtube-courses/
├── backend/
│   ├── node-course/       # Próximamente
│   └── prisma-course/     # Curso de Prisma ORM (TypeScript + SQLite)
└── README.md
```

### 🚀 Guía rápida de inicio

#### Requisitos previos
- [Node.js](https://nodejs.org/) (LTS recomendado)
- [pnpm](https://pnpm.io/) (`npm install -g pnpm`)

#### 1. Clonar el repositorio

```bash
git clone https://github.com/JonathanECH/youtube-courses.git
cd youtube-courses
```

#### 2. Entrar a un curso y ejecutarlo

Cada curso gestiona sus propias dependencias y scripts. Por ejemplo, para ejecutar `prisma-course`:

```bash
cd backend/prisma-course
pnpm install
```

Si el curso utiliza variables de entorno, crea tu archivo `.env` (por ejemplo, `DATABASE_URL` para Prisma) y ejecuta:

```bash
pnpm prisma:generate
pnpm dev
```

---

<a id="english"></a>
## 🇺🇸 English

### 🎯 About this repository

This is a **personal learning monorepo** where I organize and store code, exercises, and notes from the courses I study on YouTube.  
Each course lives in its own directory, grouped by domain, keeping everything centralized, clean, and easy to revisit.

### 📚 Course Catalog

#### ⚙️ Backend

| Course | Directory | Stack | Status | Source |
| :--- | :--- | :--- | :---: | :---: |
| **Prisma Course** | [`backend/prisma-course`](./backend/prisma-course) | TypeScript, Prisma 7, SQLite, pnpm | ![In Progress](https://img.shields.io/badge/In_Progress-F59E0B?style=flat-square) | TBD |
| **Node.js Course** | [`backend/node-course`](./backend/node-course) | Node.js | ![Coming Soon](https://img.shields.io/badge/Coming_Soon-6B7280?style=flat-square) | TBD |

### 🗂️ Monorepo Structure

```text
youtube-courses/
├── backend/
│   ├── node-course/       # Coming soon
│   └── prisma-course/     # Prisma ORM course (TypeScript + SQLite)
└── README.md
```

### 🚀 Quick Start

#### Prerequisites
- [Node.js](https://nodejs.org/) (LTS recommended)
- [pnpm](https://pnpm.io/) (`npm install -g pnpm`)

#### 1. Clone the repository

```bash
git clone https://github.com/JonathanECH/youtube-courses.git
cd youtube-courses
```

#### 2. Navigate to a course and run it

Each course manages its own dependencies and scripts. For example, to run `prisma-course`:

```bash
cd backend/prisma-course
pnpm install
```

If the course requires environment variables, create your `.env` file (e.g., `DATABASE_URL` for Prisma) and run:

```bash
pnpm prisma:generate
pnpm dev
```

---

<div align="center">
  <sub>Hecho con dedicación mientras aprendo · Built while learning 🚀</sub>
</div>
