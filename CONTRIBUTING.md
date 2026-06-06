# Contributing to Cogent

## Development Setup

```bash
npm install
npm run build
npm test
```

## Code Style

This project uses [Biome](https://biomejs.dev/) for formatting and linting.

```bash
npm run lint        # check
npm run lint:fix    # auto-fix
```

## Commit Messages

Use conventional commit format:

- `feat:` new feature
- `fix:` bug fix
- `refactor:` code change that is not a fix or feature
- `test:` adding or updating tests
- `docs:` documentation only changes

## Adding a New Provider

1. Create `src/providers/<name>.ts` implementing the `Provider` interface
2. Export a `create<Name>Provider(apiKey: string): Provider` factory
3. Register it in `src/providers/index.ts`
4. Add the API key env var to `.env.example` and `README.md`

## Project Structure

```
src/
  agent/      # core loop, compaction, types
  cli/        # argument parsing, help text
  config/     # settings loading, system prompt
  modes/      # interactive and print modes
  providers/  # Gemini, Groq adapters
  session/    # JSONL session persistence
  tools/      # bash, read, write, edit, grep, find, ls
```
