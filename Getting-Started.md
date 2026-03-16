# Getting Started

Everything you need to clone, configure, and run This Moment in Strange History locally.

## Prerequisites

- **Node.js 18+** — runtime environment
- **pnpm** — package manager (never npm or yarn)
- **Anthropic API key** — from [console.anthropic.com](https://console.anthropic.com)
- **ElevenLabs API key** — needs `text_to_speech` permission

## Installation

```bash
git clone https://github.com/SeasonalHawk/this-moment-in-strange-history.git
cd this-moment-in-strange-history
pnpm install
```

## Environment Setup

Create `.env.local` in the project root with your API keys:

```env
ANTHROPIC_API_KEY=your-anthropic-key
ELEVENLABS_API_KEY=your-elevenlabs-key
```

Both API keys are server-side only and never exposed to the browser. The `.env.local` file is gitignored — keys never enter version control.

## Running the Dev Server

```bash
pnpm dev
```

Open [http://localhost:3001](http://localhost:3001) to use the app.

Convenience scripts are also available:

```bash
./start.sh    # Launch the dev server (pnpm dev)
./stop.sh     # Stop the dev server (kills port 3001)
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key from console.anthropic.com |
| `ELEVENLABS_API_KEY` | Yes | ElevenLabs API key (needs `text_to_speech` permission) |
| `RATE_LIMIT_MAX` | No | Max requests per IP per window (default: 10) |
| `RATE_LIMIT_WINDOW_MS` | No | Rate limit window in ms (default: 60000) |

## Testing

```bash
pnpm test          # Run all 234 tests
pnpm test:watch    # Watch mode
pnpm build         # Production build
```

The test suite covers 14 test files spanning unit tests for components, hooks, API routes, validation, cost estimation, rate limiting, and regression guards.

## Dev Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start the development server |
| `pnpm build` | Create a production build |
| `pnpm start` | Run the production server |
| `./start.sh` | Launch the dev server (convenience wrapper) |
| `./stop.sh` | Stop the dev server (kills port 3001) |
