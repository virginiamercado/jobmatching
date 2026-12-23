@AGENTS.md

# JobMatching

Web app that compares a CV with a job offer, presented like a dating app: two profiles, and an AI model that decides whether they match.

## Commands

- `npm run dev`: start the local server at http://localhost:3000
- `npm run lint`: run ESLint
- `npm run typecheck`: generate the route types and run TypeScript
- `npm test`: run the tests once. For a single file: `npm test -- src/app/page.test.tsx`
- `npm run format`: format the code with Prettier
- `npm run build`: create the production build

## Architecture

- Next.js App Router. Source code lives in `src/`, imported through the `@/*` alias.
- Tailwind CSS 4 runs as a Turbopack loader in `next.config.ts`. There is no PostCSS config.

## Code

- Keep TypeScript strict. Do not use `any` or type assertions to silence errors.
- Write code, documentation and UI text in English.
- Prefer the platform and existing packages. Explain why before adding a new dependency.

## Components

- Use Server Components by default. Add `"use client"` only where state, effects or browser APIs are needed, as low in the tree as possible.
- Build accessible UI: semantic HTML, labelled inputs, keyboard support, visible focus and WCAG AA contrast.
- Handle loading, empty and error states for any UI that depends on async data.

## Security and privacy

- Read API keys from `process.env` in server code only. Never log them, return them in a response or give them a `NEXT_PUBLIC_` name.
- Never store or log the text of a CV or a job offer, including in error reports.
- Return generic error messages to the client. Never forward raw provider errors.

## AI usage

- Call the model only from server routes, and only after a user action.
- Require a valid invite code, checked on the server, before every model call. Visitors without one get a saved example, which never calls the model.
- Before every model call, validate input length and check the per-code, per-IP and global daily limits. If the limits cannot be checked, reject the request.
- Set the model, maximum output tokens, timeout and retries on the server. Never accept them from the client.
- Cancel the model call when the user cancels or leaves.
- Treat CVs, job offers and model output as untrusted. Validate output against the schema and never render it as HTML.
- Mock the model in tests. Tests and CI must never call the real API.

## Workflow

- Do not commit to `main`. Use one branch and one pull request per task.
- Follow Conventional Commits, with one logical change per commit.
- Run typecheck, lint, tests and `npm run format:check` before every commit.
