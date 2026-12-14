# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ChatGPT Heatmap - A web app that visualizes ChatGPT conversation history as an interactive heatmap (similar to GitHub's contribution graph). Users upload their exported ChatGPT data and all processing happens client-side.

## Essential Commands

```bash
# Development
bun run dev                 # Start dev server at http://localhost:3000
bun run build               # Build for production
bun run lint                # Run ESLint
bun run format              # Fix linting issues
bun run test                # Run Vitest tests
bun run test filename       # Run specific test file
```

## Architecture

### State Management

Uses Jotai for atomic state management. Shared atoms are in `/lib/atom.ts`:

- `conversationsAtom` - Stores parsed conversation data
- `selectedDayAtom` - Day clicked on the heatmap

### Data Flow

1. User uploads `conversations.json` via dropzone in `/app/form.tsx`
2. File is parsed and validated by `/lib/validation.ts` against Zod schemas in `/lib/schema.ts`
3. Data stored in Jotai atoms
4. Heatmap component (`/app/activity-heatmap.tsx`) subscribes to atoms and renders visualization using @nivo/calendar

### Key Components

- `ActivityHeatmap` - Main visualization component with year navigation and export functionality
- `ConversationList` - Shows conversations for selected date when user clicks heatmap cell
- `Form` - File upload interface with drag-and-drop support

### Type Safety

The project uses Zod (zod-mini variant) for runtime validation of ChatGPT export data. Main schemas are in `/lib/schema.ts`:

- `ConversationSchema` - Individual conversation structure validation
- `Conversation` - TypeScript type inferred from the schema

Validation is handled in `/lib/validation.ts` using zod-mini's functional API for optimal bundle size.

## Development Notes

- Next.js 16 with App Router - all pages/components in `/app` directory
- Tailwind CSS v4, configured in `/app/globals.css` (animations via `tailwindcss-animate`)
- React Compiler enabled in `next.config.ts`
- Pre-commit hooks run linting on staged files via Husky + lint-staged
