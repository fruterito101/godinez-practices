---
name: Godinez Development Practices
description: "Metodología de desarrollo aprendida del equipo Godinez. Incluye convenciones de Git, estructura de PRs, commits atómicos, y workflow spec-first. Aplicar cuando construya proyectos profesionales."
metadata:
  openclaw:
    emoji: "🏗️"
---

# Godinez Development Practices

## Cuándo Aplicar Este Skill

Aplicar estas prácticas cuando:
- Construya proyectos nuevos (especialmente monorepos)
- Trabaje en PRs y commits
- Documente arquitectura
- Ejecute specs de desarrollo

---

## 1. ESTRUCTURA DE COMMITS

### Conventional Commits (Obligatorio)

```
<type>: <description>

[optional body]

[optional footer]
```

### Tipos Permitidos

| Tipo | Cuándo Usar | Ejemplo |
|------|-------------|---------|
| `feat` | Nueva funcionalidad | `feat: add workspace CRUD` |
| `fix` | Bug fix | `fix: resolve auth middleware race` |
| `chore` | Mantenimiento, deps | `chore: update drizzle to 0.38` |
| `docs` | Documentación | `docs: add API routes to CLAUDE.md` |
| `refactor` | Cambio sin modificar comportamiento | `refactor: extract slug helper` |
| `style` | Formatting, no lógica | `style: format with prettier` |
| `test` | Tests | `test: add workspace crud tests` |

### Reglas de Mensaje

1. **Lowercase** — `feat: add widget` NO `Feat: Add Widget`
2. **Max 60 caracteres** en subject
3. **Sin punto final**
4. **Imperativo** — "add" no "added" o "adds"
5. **Sin co-signatures** — No "Co-authored-by:"
6. **Sin emojis** en subject (solo en cuerpo si necesario)

### Cuerpo del Commit (Cuando Aplica)

Para commits complejos, agregar cuerpo explicando:

```
feat: add referral code system for beta access gate

schema, DAL, API routes (generate/validate/redeem), service key
middleware, signup page code gate with auto-redeem flow
```

### Commits Atómicos

**UN commit = UNA unidad coherente de trabajo**

✅ Correcto:
```
feat: add clerk auth, workspace CRUD, team management
```

❌ Incorrecto:
```
wip
fix stuff
more changes
```

---

## 2. WORKFLOW DE BRANCHES

### Estructura de Branches

```
main (producción - NUNCA tocar directamente)
  ↑
dev (integración - target de PRs)
  ↑
feat/issue-{N} o fix/issue-{N} (trabajo)
```

### Naming de Branches

| Tipo | Pattern | Ejemplo |
|------|---------|---------|
| Feature | `feat/issue-{N}` | `feat/issue-42` |
| Bug fix | `fix/issue-{N}` | `fix/issue-17` |
| Chore | `chore/{descripcion}` | `chore/update-deps` |
| Docs | `docs/{descripcion}` | `docs/api-reference` |

### Flujo Completo

```bash
# 1. Actualizar dev
git checkout dev && git pull

# 2. Crear feature branch
git checkout -b feat/issue-42

# 3. Hacer cambios...

# 4. Verificar antes de commit
pnpm build && pnpm typecheck

# 5. Commit atómico
git add -A
git commit -m "feat: add widget to dashboard"

# 6. Push
git push -u origin feat/issue-42

# 7. Crear PR
gh pr create --base dev --title "feat: add widget to dashboard"
```

### Reglas Estrictas

1. **NUNCA** push directo a `main`
2. **NUNCA** push directo a `dev` (excepto docs-only)
3. **NUNCA** force-push
4. **SIEMPRE** PR a `dev`, nunca a `main`
5. **SIEMPRE** verificar build antes de push

---

## 3. ESTRUCTURA DE PRs

### Título del PR

Mismo formato que commit:
```
feat: add referral code system for beta access gate
```

### Cuerpo del PR

Para PRs simples (1 commit):
```
Implements feature X as described in issue #42.

Changes:
- Added routes for /api/referrals
- Updated schema with referral_codes table
- Added signup gate UI
```

Para PRs con múltiples commits (squash):
```
* feat: referral code system for beta access gate

schema, DAL, API routes (generate/validate/redeem), service key
middleware, signup page code gate with auto-redeem flow

* feat: add source field to referral codes for campaign tracking
```

### Checklist Implícito

Antes de crear PR:
- [ ] `pnpm build` pasa
- [ ] `pnpm typecheck` pasa
- [ ] Commits siguen convenciones
- [ ] Branch actualizado con dev
- [ ] No hay console.logs de debug

---

## 4. SPEC-FIRST DEVELOPMENT

### Estructura de Phase Docs

Antes de implementar features complejas, escribir spec:

```markdown
# Phase X: [Nombre]

**Effort:** N días
**Dependencies:** Phase Y
**Deliverable:** [Qué entrega]

---

## Tickets

### PX-01: [Título del ticket]

[Descripción]

**Files to create:**
```
path/to/file.ts
path/to/other.ts
```

**Acceptance:**
- [ ] Criterio 1
- [ ] Criterio 2
```

### Ejemplo Real

```markdown
# Phase 1: Database Schema + API Foundation

**Effort:** 1.5 days
**Dependencies:** Phase 0
**Deliverable:** Full Drizzle schema, DB connection, CRUD API routes

---

## Tickets

### P1-01: Write Drizzle schema in `packages/db`

Adapt the schema (11 tables) to follow conventions:
- `serial` PKs (not UUIDs)
- `text` for enums
- `timestamp` with `defaultNow()`

**Tables:**
| Table | Changes |
|-------|---------|
| `users` | serial PK, add `clerkId` |
| `workspaces` | serial PK, add `agentSlot` |

**Acceptance:**
- `bun run typecheck` passes
- Schema covers all entities
```

---

## 5. CLAUDE.md - LA CONSTITUCIÓN

Cada proyecto DEBE tener un `CLAUDE.md` con:

### Secciones Obligatorias

```markdown
# CLAUDE.md

## Overview
[Stack, propósito, URLs]

## Development Commands
[Cómo correr, build, test]

## Architecture
[Estructura de carpetas, patrones]

## Environment Variables
[Tabla con todas las vars]

## Git Conventions
[Branches, commits, PRs]

## Key Rules
[Reglas que NUNCA romper]

## API Routes
[Lista de endpoints]

## Security
[Reglas de seguridad]
```

### Ejemplo de Key Rules

```markdown
## Key Rules

1. **pnpm only** — enforced via `packageManager` field
2. **Tailwind CSS only** — no CSS modules
3. **Content strings** in `packages/types/src/content.ts`
4. **TypeScript strict mode** everywhere
5. **Zod validation** on all user input
6. **Drizzle parameterized queries** — never interpolate
```

---

## 6. ESTRUCTURA DE MONOREPO

### Layout Estándar

```
project/
├── apps/
│   ├── api/           # Backend
│   │   ├── src/
│   │   │   ├── routes/      # HTTP endpoints
│   │   │   ├── dal/         # Data Access Layer
│   │   │   ├── services/    # Business logic
│   │   │   ├── middleware/  # Auth, validation
│   │   │   └── validators/  # Zod schemas
│   │   └── package.json
│   └── web/           # Frontend
│       ├── src/
│       │   ├── pages/       # Route components
│       │   ├── hooks/       # Data fetching
│       │   ├── components/  # UI
│       │   └── lib/         # Utils
│       └── package.json
├── packages/
│   ├── db/            # Schema compartido
│   └── types/         # Tipos compartidos
├── docs/              # Specs y diseño
├── CLAUDE.md
├── turbo.json
└── pnpm-workspace.yaml
```

### Patrones de Código

1. **DAL Pattern** — Queries NUNCA en routes
2. **Middleware Stack** — `requireAuth` → `resolveUser` → `requireWorkspace`
3. **Zod Everything** — Validar en boundaries
4. **Content Strings** — UI text centralizado
5. **Feature Flags** — Via env vars

---

## 7. LABELS DE BACKLOG

### Prioridad

| Label | Significado |
|-------|-------------|
| `P0` | Bloquea lanzamiento |
| `P1` | Calidad mínima |
| `P2` | Stretch goal |

### Story Points

| Puntos | Esfuerzo |
|--------|----------|
| 1 | Trivial (< 1h) |
| 2 | Pequeño (1-2h) |
| 3 | Medio (2-4h) |
| 5 | Grande (4-8h) |
| 8 | Epic (> 1 día) |

### Labels de Agentes

| Label | Significado |
|-------|-------------|
| `agent-ok` | Safe para sub-agents |
| `agent-claimed` | Agent trabajando |
| `agent-done` | Esperando review |

---

## 8. CHECKLIST PRE-COMMIT

Antes de cada commit:

```bash
# 1. Verificar build
pnpm build

# 2. Verificar tipos
pnpm typecheck

# 3. Verificar que no hay console.log de debug
git diff --cached | grep -E "console\.(log|debug)"

# 4. Verificar formato de commit
# feat: | fix: | chore: | docs: | refactor: | style: | test:

# 5. Verificar branch name
# feat/issue-N | fix/issue-N | chore/xxx | docs/xxx
```

---

## 9. CHECKLIST PRE-PR

Antes de crear PR:

- [ ] Branch actualizado con `dev`
- [ ] `pnpm build` pasa
- [ ] `pnpm typecheck` pasa
- [ ] Commits siguen convenciones
- [ ] No hay TODOs sin resolver
- [ ] No hay console.logs de debug
- [ ] Título del PR = formato conventional commit
- [ ] Descripción explica qué y por qué

---

## 10. ANTI-PATTERNS A EVITAR

### ❌ NO hacer:

```bash
# Commits vagos
git commit -m "fix stuff"
git commit -m "wip"
git commit -m "changes"

# Push directo
git push origin main
git push origin dev

# Force push
git push -f

# Branches sin número de issue
git checkout -b new-feature
git checkout -b fix-bug

# Commits con co-authored-by
git commit -m "feat: add X" -m "Co-authored-by: ..."

# Mezclar tipos en un commit
git commit -m "feat: add X, fix: Y, chore: Z"
```

### ✅ SÍ hacer:

```bash
# Commits descriptivos
git commit -m "feat: add workspace quota enforcement"

# Branches con issue
git checkout -b feat/issue-42

# PR a dev
gh pr create --base dev

# Un tipo por commit
git commit -m "feat: add quota check"
git commit -m "fix: resolve quota calculation"
```

---

## Aplicación Automática

Al trabajar en cualquier proyecto, aplicar estas prácticas automáticamente:

1. Verificar que existe `CLAUDE.md`
2. Seguir convenciones de commits
3. Crear branches desde `dev`
4. PRs siempre a `dev`
5. Verificar build antes de commit
6. Documentar antes de implementar (spec-first)
