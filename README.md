# AI ChatBot

AI chatbot with chat history, user memory and web search. Next.js, Groq, Tavily and PostgreSQL.

**Live:** https://llm-frontend-ten.vercel.app

## Features

- Chat with saved history
- Remembers facts about the user between chats
- Optional web search through Tavily, with cached results
- Email and password sign-in

## Tech stack

Next.js, TypeScript, Groq SDK, Tavily, Prisma, PostgreSQL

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
