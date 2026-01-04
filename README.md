<h1 align="center"> ech0 real time chat </h1>

**ech0** is a cutting-edge, high-performance real-time chat application designed for ephemeral, private conversations. Built with the latest web standards, it leverages **Next.js 16** for a robust frontend and **ElysiaJS** for a lightning-fast backend, ensuring seamless communication with zero latency.

Unlike traditional chat apps, **ech0** focuses on privacy and speed, featuring self-destructing chat rooms that leave no trace behind.

## 🚀 Tech Stack

This project uses a modern, edge-ready technology stack optimized for performance and developer experience.
| Category | Technology | Description |
| --- | --- | --- |
| **Framework** | <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js 16" /> | The React Framework for the Web (App Router). |
| **Language** | <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" /> | Statically typed JavaScript for type-safe code. |
| **Backend** | <img src="https://img.shields.io/badge/ElysiaJS-FE4A59?style=flat&logo=bun&logoColor=white" alt="ElysiaJS" /> | Ergonomic, high-performance web framework for Bun. |
| **Runtime** | <img src="https://img.shields.io/badge/Bun-000000?style=flat&logo=bun&logoColor=white" alt="Bun" /> | Fast all-in-one JavaScript runtime & package manager. |
| **Database** | <img src="https://img.shields.io/badge/Upstash_Redis-00E599?style=flat&logo=redis&logoColor=white" alt="Redis" /> | Serverless Redis for real-time state and caching. |
| **Styling** | <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" /> | Utility-first CSS framework for rapid UI development. |
| **UI Components** | <img src="https://img.shields.io/badge/Shadcn_UI-000000?style=flat&logo=shadcnui&logoColor=white" alt="Shadcn UI" /> | Beautifully designed components built with Radix UI. |
| **Validation** | <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat&logo=zod&logoColor=white" alt="Zod" /> | TypeScript-first schema declaration and validation. |

## ✨ Features

* **Real-time Messaging**: Instant message delivery powered by ElysiaJS and Redis.
* **Self-Destructing Rooms**: Chat rooms and messages automatically expire after use for enhanced privacy.
* **Modern UI/UX**: Sleek, dark-mode-first interface using Shadcn UI and Tailwind CSS.
* **Type Safety**: End-to-end type safety with TypeScript and Zod.
* **High Performance**: Blazing fast server-side rendering and edge computing capabilities with Next.js 16.

## 🛠️ Getting Started

Follow these steps to set up the project locally.

### Prerequisites

* **Node.js** (v18+) or **Bun** (recommended)
* **Redis** instance (Local or [Upstash](https://upstash.com/))

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/your-username/ech0.git
cd ech0

```


2. **Install dependencies:**
```bash
bun install
# or
npm install

```


3. **Configure Environment Variables:**
Create a `.env` file in the root directory and add the following keys:
```env
# App
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Redis (Upstash)
UPSTASH_REDIS_REST_URL=your_upstash_redis_rest_url
UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_rest_token

# Backend
ELYSIA_SERVER_URL=http://localhost:8080

```


4. **Run the development server:**
```bash
bun dev
# or
npm run dev

```


Open [http://localhost:3000](https://www.google.com/search?q=http://localhost:3000) with your browser to see the result.

## 📂 Project Structure

```bash
ech0/
├── src/
│   ├── app/              # Next.js 16 App Router pages
│   ├── components/       # Reusable UI components
│   ├── lib/              # Utility functions and libraries (Redis, Zod)
│   ├── server/           # ElysiaJS backend logic
│   └── styles/           # Global styles and Tailwind config
├── public/               # Static assets
├── .env.example          # Environment variables example
├── next.config.ts        # Next.js configuration
├── package.json          # Dependencies and scripts
└── tsconfig.json         # TypeScript configuration

```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

