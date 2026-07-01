# ResumeIQ AI

A Next.js 14 + TypeScript prototype of the ResumeIQ AI resume analyzer — landing page, simulated upload/analysis flow, and a full interactive dashboard (scores, skills, suggestions, job match, roadmap, interview prep).

## Run it in VS Code

1. Unzip the project and open the folder in VS Code.
2. Open a terminal (``Ctrl+` `` / `` Cmd+` ``) and install dependencies:

   ```bash
   npm install
   ```

3. Start the dev server:

   ```bash
   npm run dev
   ```

4. Open **http://localhost:3000** in your browser.

Requires Node.js 18.18+ (check with `node -v`).

## What's real vs. simulated

- All UI, layout, animation, state management (view switching, accordions, tabs, the upload → analyzing → dashboard flow, dark mode, the live radar chart) is real, working React/TypeScript code.
- The resume data shown (scores, skills, job matches, suggestions) is static mock data — there's no PDF parsing or AI model call yet.

## Wiring up real analysis (next step)

To make this functional end-to-end:

1. Add a file input that accepts the dropped/selected PDF or DOCX (`<input type="file" accept=".pdf,.docx">`), replacing the `onClick` simulation in `app/page.tsx`.
2. Extract text server-side with `pdf-parse` (PDF) or `mammoth` (DOCX) in a Next.js Route Handler, e.g. `app/api/analyze/route.ts`.
3. Send the extracted text to the Claude API (`@anthropic-ai/sdk`) with a structured-output prompt asking for JSON matching the shape currently hardcoded in `page.tsx` (scores, skills, suggestions, job matches, roadmap, interview questions).
4. Replace the mock arrays in `page.tsx` with state populated from that API response.
5. Add persistence (e.g. Supabase) if you want the History tab to be real.

Happy to write the `/api/analyze` route and the Claude prompt for step 2–3 next if you want to keep going.

## Project structure

```
resumeiq-ai/
  app/
    layout.tsx     — fonts + root HTML shell
    globals.css     — full design system (colors, type, components)
    page.tsx        — all views and state (landing / upload / dashboard)
  package.json
  tsconfig.json
  next.config.mjs
```
