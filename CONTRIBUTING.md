# Contributing to mvp-kit

Thanks for your interest in contributing! This guide will help you get started.

## How to Contribute

### Reporting Bugs

Open an issue with a clear description, steps to reproduce, and expected vs actual behavior. Include your environment (OS, Node version, Claude Code version, and stack profile from `.mvp-kit/stack.json`).

### Suggesting Features

Open an issue with the "feature request" label. Describe the use case and why it would benefit mvp-kit users.

### Submitting Code

1. Fork the repository
2. Create a feature branch from `main`: `git checkout -b feature/your-feature`
3. Make your changes following the coding conventions below
4. Test your changes
5. Commit using [conventional commits](https://www.conventionalcommits.org/): `type(scope): description`
6. Push and open a Pull Request

## Coding Conventions

> **MVP LITE MODE:** git hooks chỉ chạy Biome format khi commit (xem `lefthook.yml`).
> typecheck / build / enforce conventional-commit đã được cắt để commit/push nhanh —
> chạy tay khi cần. Một vài cờ TS strict (`exactOptionalPropertyTypes`,
> `noPropertyAccessFromIndexSignature`, `noUnusedLocals/Parameters`) tạm tắt trong `tsconfig.json`.
> Bản đầy đủ ở `lefthook.full.yml`; bật lại khi codebase ổn định.

Please read `CLAUDE.md` for the full guide. The conventions (relaxed but still recommended in lite mode):

- **Biome** for linting and formatting — run `npx @biomejs/biome check --write .` before committing (enforced by hook)
- **Conventional commits** — `type(scope): description` (max 72 chars) — khuyến khích, không còn bắt buộc bởi hook
- **TypeScript strict** — `strict: true` vẫn bật; tránh `any` và unchecked casts
- **Rust Clippy pedantic** — `cargo clippy -- -D warnings` (nestjs-rust profile only)
- Functions under 50 lines, files under 300 lines
- Tránh để TODO/FIXME — ghi vào `agile/BACKLOG.md` thay vì merge vào code

## What Not to Change

- `frontend/src/components/ui/` — these are Shadcn-managed files. Create wrappers in `components/shared/` instead
- Migration files after they've been committed
- `CLAUDE.md` — propose changes via PR with explanation

## Development Setup

```bash
cp .env.example .env
docker-compose up -d

# NestJS profiles (nestjs-rust / nestjs-only):
cd frontend && npm install && npm run dev
cd api && npm install && npx prisma migrate dev && npm run start:dev
cp -r templates/jobs-rust jobs && cd jobs && cargo build && cargo run   # nestjs-rust only

# Go profile (go-only):
cd frontend && npm install && npm run dev
cd backend-go && go run ./cmd/api

# Python profile (python-only):
cd frontend && npm install && npm run dev
cd backend-python && pip install -e . && uvicorn app.main:app --reload
```

## Code of Conduct

Be respectful, constructive, and inclusive. We're all here to build something useful.

## Questions?

Open a discussion or reach out in issues. No question is too small.
