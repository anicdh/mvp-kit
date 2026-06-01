---
name: upgrade
description: >
  Use when pulling latest mvp-kit boilerplate updates into an
  existing project. Merges convention files without overwriting
  project-specific code.
invocation: manual
---

# /upgrade — Pull mvp-kit boilerplate updates into existing project

> **MVP LITE MODE:** mot so file da bi go khoi luong (VELOCITY.md, DEFINITION-OF-DONE.md, retro template). Khi upgrade, ĐUNG tu dong restore chung tru khi nguoi dung muon quay lai full mvp-kit. lefthook.yml lite + ban full o lefthook.full.yml.


> Fetches the latest mvp-kit boilerplate files and merges them into the current project
> without overwriting project-specific code (features, modules, configs with real data).

## When to use

Run `/upgrade` when:
- mvp-kit has released updates to boilerplate files (CLAUDE.md, agent files, DoD, skills, etc.)
- You want to pull in new conventions, fixes, or skills from mvp-kit

## Instructions

### Step 1: Clone latest mvp-kit to temp directory

```bash
git clone --depth 1 https://github.com/anicdh/mvp-kit.git /tmp/mvp-kit-upgrade
```

If clone fails (private repo, no access), tell the user:
> "Can't access mvp-kit repo. Download the latest release and place it at /tmp/mvp-kit-upgrade, then run /upgrade again."

### Step 2: Identify files to upgrade

**ALWAYS upgrade (boilerplate files):**
These files contain conventions, rules, and templates — safe to overwrite:

```
CLAUDE.md
.npmrc
biome.json
lefthook.yml
.claude/agents/_template.md
.claude/agents/agent-api.md
.claude/agents/agent-frontend.md
.claude/agents/agent-jobs.md
.claude/agents/agent-api-go.md
.claude/agents/agent-api-python.md
.claude/agents/agent-product-design.md
.claude/agents/CLAIMS.md (create if missing — team mode file claims)
.claude/agents/TEAM-RULES.md (create if missing — team mode workflow rules)
agile/DEFINITION-OF-DONE.md (MVP LITE: da xoa co chu y — KHONG restore tru khi quay lai full mvp-kit)
agile/VELOCITY.md (MVP LITE: da xoa co chu y — KHONG restore tru khi quay lai full mvp-kit)
agile/BACKLOG.md (merge — keep existing epics/tasks, update estimation guide header)
agile/templates/*
docs/decisions/* (merge — keep project-specific ADR content, update boilerplate sections)
docs/ui-specs/_TEMPLATE.md
```

**ALWAYS upgrade (rules):**
```
.claude/rules/anti-hallucination.md
.claude/rules/discipline.md
.claude/rules/security.md
.claude/rules/git-workflow.md
.claude/rules/gitnexus.md
```

**ALWAYS upgrade (skills):**
```
.claude/skills/setup/SKILL.md
.claude/skills/plan-sprint/SKILL.md
.claude/skills/upgrade/SKILL.md
.claude/skills/product-owner-review/SKILL.md
.claude/skills/tech-stack-consult/SKILL.md
.claude/skills/gitnexus/SKILL.md (optional — code navigation)
.claude/skills/rust/ (all files)
.claude/skills/typescript/ (all files)
.claude/skills/postgres/SKILL.md
.claude/skills/frontend-ui/SKILL.md
.claude/skills/go/ (all files — go-only profile)
.claude/skills/python/ (all files — python-only profile)
```

**ALWAYS upgrade (templates):**
```
templates/jobs-rust/ (nestjs-rust profile template)
templates/ (all template folders)
```

**NEVER overwrite (project-specific):**
```
package.json (project has real deps — only check for ^ or ~ and fix)
.mvp-kit/stack.json (project's chosen profile)
api/prisma/schema.prisma (project has real models)
.env / .env.example (project has real values — /setup manages per-profile)
docker-compose.yml (project may have custom services)
frontend/src/features/* (project code)
api/src/modules/* (project code)
jobs/src/jobs/* (project code — nestjs-rust profile)
backend-go/internal/* (project code — go-only profile)
backend-python/app/* (project code — python-only profile)
shared/types/* (project types)
shared/constants/* (project constants)
agile/sprints/* (project sprint history)
agile/VELOCITY.md velocity chart rows (project data)
docs/PRD.md (project docs)
docs/ui-specs/*.md except _TEMPLATE.md (project specs)
```

### Step 3: Merge strategy

For each file in the "ALWAYS upgrade" list:

1. **If file exists in project:**
   - Read both versions (project + mvp-kit)
   - If they are identical → skip
   - If different → replace with mvp-kit version, BUT:
     - For CLAUDE.md: preserve the `## Project Structure`, `## Environment Variables`, `## Key Decisions`, and `## Dev Setup` sections (project-specific content). Replace everything else.
     - For VELOCITY.md: keep the velocity chart data rows and agent velocity data. Replace the template/header sections.
     - For BACKLOG.md: keep all epics and tasks. Replace the estimation guide header.
     - For agent files: keep `## Current State`, `## Session Log`, `## My TODOs`, `## Notes` sections. Replace everything else.

2. **If file doesn't exist in project:**
   - Copy from mvp-kit

3. **New skills from mvp-kit:**
   - If mvp-kit has new skill folders not in project → copy them in
   - If existing skill updated → replace SKILL.md

### Step 4: Fix dependency versions

Scan all `package.json` files for `^` or `~` prefix:

```bash
grep -rn '"\^' package.json frontend/package.json api/package.json 2>/dev/null
grep -rn '"~' package.json frontend/package.json api/package.json 2>/dev/null
```

If found, strip the prefix:
```bash
sed -i 's/"\^/"/g' <file>
sed -i 's/"~/"/g' <file>
```

Verify `.npmrc` exists with `save-exact=true`. Create if missing.

### Step 5: Verify and report

After merging, run:
```bash
npx @biomejs/biome check . 2>&1 | head -20
cd api && npx tsc --noEmit 2>&1 | head -20
cd frontend && npx tsc --noEmit 2>&1 | head -20
```

Report to user:
```
Upgrade complete:
- Updated: [list of files changed]
- Skipped (identical): [list]
- New: [list of new files added]
- Fixed: [N] dependency versions stripped of ^ or ~
- Lint: [pass/fail]
- TypeCheck: [pass/fail]

Review the changes and commit when ready.
```

### Step 6: Cleanup

```bash
rm -rf /tmp/mvp-kit-upgrade
```

## Rules

1. **NEVER overwrite project-specific code** — features, modules, migrations, sprint data
2. **ALWAYS preserve project sections** in merged files (CLAUDE.md, VELOCITY.md, agent files)
3. **ALWAYS fix `^` and `~`** in package.json — this is a security requirement
4. **Show diff summary** before applying changes if more than 5 files affected
5. Communicate in the user's preferred language
