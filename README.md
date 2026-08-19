# Resume Editor

An AI-powered LaTeX resume editor. You write and preview your resume in the browser; when the LaTeX fails to compile, Gemini reads the compiler log, patches the broken lines, and recompiles — automatically, without you touching the error output.

**The precision of LaTeX, the ease of AI.**

## How it works

1. **Edit** your resume as structured sections (personal info, experience, education, skills) or raw LaTeX, with a live split-pane preview.
2. **Compile** — the app queues a compile job in Redis; a separate worker service runs `pdflatex` in an isolated temp directory and returns the rendered PDF.
3. **Self-healing compilation** — if `pdflatex` fails, the compiler log is sent to Gemini (`gemini-2.5-flash`), which returns surgical line-based patches (not a full rewrite) to fix the broken LaTeX. The patched file is recompiled automatically.
4. **AI chat editing** — ask the assistant to rewrite a section ("tighten my experience bullets", "add a projects section") and it edits the underlying LaTeX directly.
5. **Syntax checking** — `chktex` runs against your source to catch LaTeX style/syntax issues before you even hit compile.

## Architecture

This is a two-service system:

- **`/` (this app)** — Next.js 16 (App Router) frontend + API routes. Handles auth, project storage, the editor UI, and the Gemini integration (`/api/chat`, `/api/fix-latex`, `/api/check-syntax`). Deployed to Vercel.
- **`/worker`** — a standalone Node worker that polls a Redis queue (Upstash) for compile/syntax jobs, runs `pdflatex`/`chktex` in a sandboxed temp dir, and writes results back to Redis. Deployed separately (Render/Fly, see `render.yaml` / `worker/fly.toml`) since it needs a full TeX Live installation that serverless functions can't provide.

```
Browser ──▶ Next.js app ──▶ Redis queue (Upstash) ──▶ Worker (pdflatex/chktex)
              │                                              │
              └──────────────── polls for result ◀───────────┘
```

**Stack:** Next.js, React 19, TypeScript, Tailwind CSS, shadcn/ui (Radix), Supabase (auth, Postgres, storage), Upstash Redis, Google Gemini API.

## Getting Started

### Prerequisites

- Node.js 20+
- A [Supabase](https://supabase.com) project (auth + Postgres + storage)
- An [Upstash Redis](https://upstash.com) instance
- A Google Gemini API key
- `pdflatex` and `chktex` installed locally if you want to run the worker (TeX Live / MiKTeX)

### 1. Frontend app

```bash
npm install
cp .env.example .env.local   # if present, otherwise create manually — see below
npm run dev
```

Required environment variables:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
GEMINI_API_KEY=
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

Open [http://localhost:3000](http://localhost:3000).

Database schema lives in `supabase/migrations` — apply them with the Supabase CLI (`supabase db push`) against your project.

### 2. Compiler worker

```bash
cd worker
npm install
npm run dev
```

See [`worker/README.md`](worker/README.md) for its environment variables (Redis connection).

## Project layout

```
src/app/                 Next.js routes (dashboard, editor, auth, API routes)
src/app/api/chat         AI chat → LaTeX edits
src/app/api/fix-latex    Self-correction: compiler log → Gemini → patch
src/app/api/compile      Queues a compile job, polls for the PDF
src/app/api/check-syntax Queues a chktex syntax check
src/components/editor    Section editors + resume preview
src/components/preview   AI chat panel, file tree, PDF viewer
src/lib/latex-parser.ts  LaTeX ⇄ structured section parsing
worker/                  Standalone compile/syntax-check worker (pdflatex, chktex)
supabase/migrations/     Database schema
```

## Deployment

- **App**: Vercel (or any Next.js host).
- **Worker**: Docker container on Render (`render.yaml`) or Fly.io (`worker/fly.toml`) — needs a TeX Live image, see `worker/Dockerfile`.
