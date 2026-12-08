# AI Vision Assistant

An early-stage web application prototype exploring AI-assisted image and text interactions. The repository uses Next.js, TypeScript, and Genkit with the Google GenAI integration. Feature completeness and model behavior have not been independently verified; treat this as a learning project rather than a production service.

## Technology

- Next.js 15 and React 18
- TypeScript
- Genkit and the Google GenAI plugin
- Tailwind CSS and Radix UI components

## Run locally

Requirements: Node.js and npm.

```bash
git clone https://github.com/Kashish-coder06/AI-VISION-ASSISTENT.git
cd AI-VISION-ASSISTENT
npm ci
npm run dev
```

The development server is configured to use port `9002`; open [http://localhost:9002](http://localhost:9002).

The repository also defines a Genkit development command. In a separate terminal, run:

```bash
npm run genkit:dev
```

AI features may require provider credentials and environment configuration. Check the relevant application and Genkit code for the exact variable names before creating a local `.env` file. Never copy credentials into documentation, issues, or screenshots. Do not use real private images or confidential information when testing.

## Available checks

```bash
npm run typecheck
npx next build
```

The package's `build` script uses Unix-style environment-variable assignment; `npx next build` avoids that shell-specific syntax on Windows.

## Repository notes

- `src/ai/dev.ts` — Genkit development entry point referenced by the package scripts.
- `package.json` and `package-lock.json` — scripts and pinned dependency resolution.
- `next.config.ts` — Next.js configuration.
- `apphosting.yaml` — deployment configuration.

## Security

Do not commit `.env` files or real API credentials. If a credential was committed, revoke it with its provider and issue a replacement. Adding an ignore rule prevents future untracked files from being added but does not remove a file already tracked by Git or erase it from history.

## Status and future improvements

This repository is a prototype. Add verified feature descriptions, screenshots, setup details for required environment variables, and tests as those are confirmed. No screenshot or demo URL is currently documented here.

## Author

[Kashish Kumari](https://github.com/Kashish-coder06)
# AI-VISION-ASSISTENT
A smart web-based AI application that detects objects, understands user input, and provides intelligent responses using a pre-trained AI model. Built with Next.js, TypeScript, and cloud technologies, this project delivers fast, accurate, and real-time AI results — all inside a simple and user-friendly interface.
