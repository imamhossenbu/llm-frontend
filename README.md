<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="AI ChatBot screenshots">

# AI ChatBot

**AI chatbot with chat history, user memory and web search**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq">

<a href="https://llm-frontend-ten.vercel.app"><b>Live site</b></a>

</div>

---

## Features

- Chat with saved history
- Remembers facts about the user between chats
- Optional web search through Tavily, with cached results
- Email and password sign-in

## Tech stack

Next.js, TypeScript, Groq SDK, Tavily, Prisma, MongoDB

## Run locally

```bash
git clone https://github.com/imamhossenbu/llm-frontend.git
cd llm-frontend
npm install
```

Create a `.env.local` file with your own values:

```env
DATABASE_URL=
GROQ_API_KEY=
TAVILY_API_KEY=
JWT_SECRET=
```

Then start it:

```bash
npx prisma generate
npx prisma db push
npm run dev
```
