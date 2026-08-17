# ⚡ NEXT.JS COMPLETE MASTER GUIDE  
## 🚀 Beginner → Advanced → Production Ready React Framework

---

# 📖 What is Next.js?

### 🇺🇸 English
Next.js is a React-based full-stack framework that supports SSR (Server Side Rendering), SSG (Static Site Generation), API routes, and production-grade web applications.

### 🇧🇩 বাংলা
Next.js হলো React-based framework, যা দিয়ে fast, SEO-friendly এবং full-stack web application তৈরি করা যায়।

---

# 🌟 Why Next.js?

- ⚡ Fast Performance
- 🔍 SEO Friendly (SSR)
- 🧠 Full Stack Support
- 📦 Built-in Routing
- 🚀 API Routes Included
- 🌐 Production Ready
- ☁️ Easy Deployment (Vercel)

---

# 🛠️ INSTALLATION

## Create Next App

```bash
npx create-next-app@latest my-app
```

---

## Run Project

```bash
cd my-app
npm run dev
```

👉 Open:
```
http://localhost:3000
```

---

# 📁 PROJECT STRUCTURE

```
my-app/
 ├── app/ (App Router)
 ├── pages/ (Pages Router old)
 ├── components/
 ├── public/
 ├── styles/
 ├── next.config.js
 ├── package.json
```

---

# 🚀 BASIC PAGE

## app/page.js

```js
export default function Home() {
  return (
    <h1>Hello Next.js 🚀</h1>
  );
}
```

---

# 🌐 ROUTING SYSTEM

## File-based Routing

```
/about → app/about/page.js
/contact → app/contact/page.js
```

---

## Example About Page

```js
export default function About() {
  return <h1>About Page</h1>;
}
```

---

# ⚡ LINK NAVIGATION

```js
import Link from "next/link";

<Link href="/about">Go About</Link>
```

---

# 🧠 SERVER vs CLIENT COMPONENT

## Server Component (Default)

```js
export default function Page() {
  return <h1>Server Component</h1>;
}
```

---

## Client Component

```js
"use client";

import { useState } from "react";

export default function Page() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

---

# 📦 API ROUTES (FULL STACK)

## app/api/hello/route.js

```js
export async function GET() {
  return Response.json({ message: "Hello API" });
}
```

---

## Test API

```
http://localhost:3000/api/hello
```

---

# 🌐 FETCH DATA

## Server Side Fetch

```js
async function getData() {
  const res = await fetch("https://api.example.com");
  return res.json();
}

export default async function Page() {
  const data = await getData();
  return <pre>{JSON.stringify(data)}</pre>;
}
```

---

# ⚙️ ENV VARIABLES

## .env.local

```
NEXT_PUBLIC_API_URL=https://api.example.com
```

---

## Use in code

```js
process.env.NEXT_PUBLIC_API_URL
```

---

# 🎨 STYLING OPTIONS

## Tailwind CSS (Recommended)

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

---

## CSS Module

```js
import styles from "./page.module.css";
```

---

## Inline CSS

```js
<h1 style={{ color: "red" }}>Hello</h1>
```

---

# 📦 IMPORTANT COMMANDS

## Run Dev Server

```bash
npm run dev
```

---

## Build Project

```bash
npm run build
```

---

## Start Production

```bash
npm start
```

---

## Lint Check

```bash
npm run lint
```

---

# 🧰 BEST TOOLS

## 💻 IDE
- VS Code
- WebStorm

---

## 🔌 EXTENSIONS
- ES7 React Snippets
- Tailwind CSS IntelliSense
- Prettier
- ESLint

---

## 🌐 TOOLS
- Vercel (Deployment)
- Postman (API testing)
- Git & GitHub
- Chrome DevTools

---

# 🚀 PROJECT IDEAS

- Portfolio Website
- SaaS Dashboard
- Blog Platform
- E-commerce Store
- AI Chat App
- Admin Panel
- ERP System

---

# 🟡 ADVANCED NEXT.JS

## Middleware

```js
export function middleware(request) {
  return Response.next();
}
```

---

## Authentication Concept

- JWT Login
- NextAuth.js
- OAuth (Google, GitHub)

---

## Image Optimization

```js
import Image from "next/image";

<Image src="/image.jpg" width={500} height={500} />
```

---

# 🔴 PRODUCTION DEPLOYMENT

## Deploy on Vercel

```text
Push GitHub Repo → Import in Vercel → Deploy
```

---

## Docker (Optional)

```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
CMD ["npm","start"]
```

---

# ☁️ ARCHITECTURE FLOW

```
Frontend (Next.js)
        ↓
API Routes / Backend (Node / FastAPI / Laravel)
        ↓
Database (MongoDB / PostgreSQL)
        ↓
Cloud (Vercel / AWS)
```

---

# 💡 PRO TIPS

✔ Use App Router (Next 13+)  
✔ Use Server Components by default  
✔ Optimize images with next/image  
✔ Use environment variables properly  
✔ Prefer API routes for small backend  
✔ Use Vercel for fastest deployment  

---

# 👨‍💻 DEVELOPER

Md. Moklasur Rahman Rahat  
🚀 Full Stack Developer  
⚡ Next.js & React Specialist  
💻 SaaS & Web Application Builder  

GitHub: codexvisual  

---

# ⭐ FINAL NOTE

Next.js হলো modern React ecosystem-এর সবচেয়ে powerful framework — SEO, speed, full-stack সব একসাথে পাওয়া যায়।

---

⭐ If this Next.js guide helps you, give it a star on GitHub Next-JS

---

## Installation

### Prerequisites
- [Git](https://git-scm.com/)
- The appropriate runtime/toolchain for this project

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/codexvisual/Next-JS.git
   cd Next-JS
   ```
2. Follow the project-specific setup (dependencies, environment variables, database, etc.).
3. Build and run the project using its standard commands.
