# Coding Practices — Alyp Studio

Repositorio central de estándares de código, skills de Claude Code y prácticas de desarrollo de Alyp Studio.

**Stack de referencia**: Turborepo · Next.js · Supabase · Vercel · GitHub
**Principio rector**: optimizar el ciclo del agente — LEER → ENTENDER → CAMBIAR → VERIFICAR

---

## ¿Qué es esto?

Este repo es el ecosistema completo que Alyp Studio usa para crear y mantener
proyectos SaaS enterprise con agentes de IA como usuario principal del código.
Está organizado en tres capas: **contratos** agnósticos de stack que definen
invariantes verificables, un **perfil** de skills que los implementa para
Turborepo·Next.js·Supabase·Vercel, y un **manifiesto** por repo cliente que
declara qué estándares adoptó y en qué versión. El repo mismo no se copia a
cada proyecto: se instala (skills) o se referencia (manifiesto), y el
`CLAUDE.md` slim de cada proyecto es lo único que el agente relee cada sesión.

---

## Las 3 capas

```
1. contracts/                         ← invariantes agnósticos, versionados
   engineering-baseline · code-standard · qa-standard · logging-standard
   orchestration · env-vars · manifest · evidencia.schema.json
   → el "qué" y el "por qué"; nunca nombran un producto concreto
   → aceptación agnóstica: condiciones verificables por cualquier perfil

        │ implementado por
        ▼

2. skills/  (perfil next·supabase·vercel)   +   agents/
   9 skills instalables + 4 agentes de Claude Code
   → el "cómo" concreto para el stack de Alyp Studio
   → se instalan en ~/.claude/skills/ (ver docs/installation.md)

        │ adoptado y declarado por
        ▼

3. standards.yaml  (en la raíz de CADA repo cliente)
   ecosistema, perfil, estandares: {code-standard: v1, ...}, excepciones: []
   → fuente de verdad de qué adoptó ESE repo y en qué versión
   → los sellos en su CLAUDE.md (agentic-standard: v1, qa-standard: v1,
     logging-standard: v1) deben coincidir con este manifiesto
```

Ver [`docs/adopcion-equipos.md`](docs/adopcion-equipos.md) para el detalle de
qué se adopta, en qué orden, y qué decisiones de marca (español, `alyp-*`) se
heredan sin negociar.

---

## Los 10 skills

| Skill | Rol | Contrato que implementa | Versión |
|---|---|---|---|
| `alyp-new-project` | Orquestador — crea un proyecto SaaS desde cero (16 fases), delega a los demás skills en orden | — (orquesta, no implementa un contrato propio) | 1.1.0 |
| `alyp-agentic-standards` | Arquitectura por features, gate `pnpm verify`, generador `new-feature` | `code-standard` | 1.1.0 |
| `architecture-standards` | Doctrina de decisión arquitectónica — monolito modular como hipótesis (no default), puertas una vía/dos vías, ADR por decisión estructural | `engineering-baseline` (§02) | 1.0.0 |
| `agentic-logging` | Logging GPS estructurado (`agenticLogger`), standalone para cualquier Node/TS | `logging-standard`, `traceid-contract` | 1.1.1 |
| `alyp-observability` | OTel agnóstico, Vercel Log Drains, reemplaza stubs de logger/error-codes | `observability` | 1.1.0 |
| `alyp-qa-standard` | Catálogo de flujos YAML, Playwright con 3 oráculos (UI+DB+logs), smoke agéntico | `qa-standard` | 1.0.0 |
| `devstral-orchestration` | Protocolo multi-modelo (6 tiers, `capacity.yaml` por entorno) — define **quién** hace cada cosa | `orchestration` | 2.10.0 |
| `alyp-exec` | Loop de ejecución Opus↔Sonnet — define **cómo fluye** el trabajo: contrato de tarea, olas, gates G1/G2/G3, ledger, modos A/B | `orchestration` (invariantes 1-7) | 1.0.0 |
| `alyp-maestro` | Curaduría de conocimiento LOCAL por proyecto (skills en `.claude/skills/` del repo cliente) | — (`provides: [curaduria]`, sin contrato propio) | 1.0.0 |
| `alyp-token-savings` | Ahorro de tokens de Claude Code — statusline de contexto, hook `context-guard`, política RTK | — (`provides: [token-savings]`, sin contrato propio) | 1.0.1 |

Los 4 agentes de Claude Code (`agents/`) — `consultor`, `explorador`,
`implementador`, `revisor` — son los subagentes que el protocolo de
`devstral-orchestration` despacha para research, implementación, revisión y
desempate.

---

## Instalación

Ver [`docs/installation.md`](docs/installation.md) — tres vías, las tres
cross-platform (macOS · Linux · Windows): plugin de Claude Code (recomendada
para equipos, especialmente en Windows), script (`node scripts/install.mjs`,
con shims `./scripts/install.sh` / `.\scripts\install.ps1` y modo `--link`
para desarrollo del ecosistema), o copia manual de skills puntuales.

---

## Desarrollo del ecosistema

Para quien edita `skills/`, `contracts/` o `agents/` en este repo (no para
equipos que solo lo consumen):

**Prerequisitos**: `node >= 20.11`. Cross-platform: macOS · Linux · Windows —
el instalador y la meta-QA están escritos en Node, sin dependencias de bash ni
Python. En Windows, la herramienta Bash de Claude Code (la que usan los skills
para `cp`/`grep`/`pnpm`, no los scripts de este repo) usa Git for Windows (Git
Bash) si está instalado — ver "Requisitos por plataforma" en
[`docs/installation.md`](docs/installation.md).

**Modo `--link`**: instalar con `node scripts/install.mjs --link` symlinkea
(junction en Windows) `~/.claude/skills/*` y `~/.claude/agents/*` a este repo —
cero drift, cualquier edición se refleja al instante sin re-instalar. Los
shims `./scripts/install.sh` (Unix) y `.\scripts\install.ps1` (Windows) invocan
lo mismo. `node scripts/check-drift.mjs` detecta si una instalación en modo
`--copy` quedó desactualizada respecto al repo (o si falta instalar algún
skill).

**Lint estructural**: `node scripts/lint-skills.mjs` valida que cada skill
tenga frontmatter completo (`name`, `description`, `version`), que el grafo
`requires:`/`provides:` cierre (nadie requiere una capacidad que ningún skill
provee), y que las referencias a `assets/`/`references/`/`templates/`
mencionadas en el `SKILL.md` existan en disco. Correrlo antes de todo PR que
toque `skills/`.

**Canario funcional**: `node scripts/canary.mjs` es meta-QA — prueba que los
assets de los skills sigan instalables y funcionales (compilan bajo TS
estricto, el lint agentic dispara donde debe). Corre local antes de un PR
grande y automático en CI (workflow `canario-ecosistema`, matriz `ubuntu-latest`
+ `windows-latest`) ante cambios en `skills/`, `contracts/`, `scripts/` o
`canary/` — el mismo workflow también corre un smoke de instalación (`--copy`)
+ `check-drift` en ambos sistemas operativos.

**Cómo versionar un cambio a un skill**:
1. Editar el skill correspondiente en `skills/<nombre>/`.
2. Incrementar `version:` en el frontmatter del `SKILL.md` (semver).
3. Documentar el cambio en `CHANGELOG.md`.
4. Abrir PR a `develop` (nunca commit directo a `main`).

Si el cambio afecta un contrato (`contracts/*.md`), el mismo PR debe actualizar
el sello de versión del contrato y, si corresponde, `contracts/standards.example.yaml`.

---

## Estructura del repo

```
coding_practices_alyp/
├── contracts/                      # invariantes agnósticos (capa 1)
│   ├── engineering-baseline.md     # línea base MUST/SHOULD; §12 diseño de código y datos
│   ├── code-standard.md
│   ├── qa-standard.md
│   ├── logging-standard.md
│   ├── orchestration.md
│   ├── env-vars.md
│   ├── manifest.md
│   ├── standards.example.yaml      # plantilla de standards.yaml para repos cliente
│   └── evidencia.schema.json       # sobre único de evidencia (tests/comandos/e2e)
├── skills/                         # perfil next·supabase·vercel (capa 2)
│   ├── alyp-new-project/
│   ├── alyp-agentic-standards/
│   ├── architecture-standards/
│   ├── agentic-logging/
│   ├── alyp-observability/
│   ├── alyp-qa-standard/
│   ├── devstral-orchestration/
│   ├── alyp-exec/
│   ├── alyp-maestro/
│   └── alyp-token-savings/
├── agents/                         # subagentes de Claude Code
│   ├── consultor.md
│   ├── explorador.md
│   ├── implementador.md
│   └── revisor.md
├── .claude-plugin/                 # empaquetado como plugin instalable
│   ├── plugin.json                 # alyp-dev-standards
│   └── marketplace.json            # marketplace alyp-studio
├── scripts/                        # cross-platform (Node) + shims .sh/.ps1
│   ├── install.mjs                 # --copy | --link | --target
│   ├── install.sh / install.ps1    # shims que invocan install.mjs
│   ├── check-drift.mjs             # detecta drift repo vs. instalado
│   ├── check-drift.sh / check-drift.ps1
│   ├── canary.mjs                  # meta-QA funcional (canario)
│   ├── canary.sh                   # shim que invoca canary.mjs
│   └── lint-skills.mjs             # meta-QA estructural de skills/
├── guides/
│   └── guia-codigo-agentic-ready.md
├── docs/
│   ├── installation.md
│   ├── adopcion-equipos.md
│   ├── skill-ecosystem.md
│   └── environment-strategy.md
└── CHANGELOG.md
```

---

## Principios de diseño

**Contrato antes que perfil**
Toda regla que nombra un producto concreto pertenece al perfil (`skills/`), no
al contrato (`contracts/`). Esto es lo que permite que un equipo con otro stack
adopte el mismo estándar sin heredar Next.js/Supabase/Vercel.

**Agnóstico por defecto**
Toda integración de plataforma vía env var estándar o protocolo abierto
(OTel/OTLP). Cambiar de Axiom a Datadog = cambiar credenciales, no código.

**RLS deny-by-default**
Toda tabla tiene RLS habilitado. Las políticas se declaran explícitamente.

**El agente como usuario principal**
El código está estructurado para que un agente de IA pueda leer menos,
entender más, cambiar con confianza y verificar en un comando.

**Done = gate + evidencia**
Una tarea está terminada solo con el gate verde y evidencia reproducible del
happy path — "parece correcto" no es evaluable.

---

## Ver también

- [`docs/installation.md`](docs/installation.md) — cómo instalar
- [`docs/adopcion-equipos.md`](docs/adopcion-equipos.md) — qué adopta un equipo y en qué orden
- [`docs/skill-ecosystem.md`](docs/skill-ecosystem.md) — cadena de delegación entre los 9 skills y ciclo operativo
- [`docs/environment-strategy.md`](docs/environment-strategy.md) — estrategia de ambientes dev/staging/prod
- [`guides/guia-codigo-agentic-ready.md`](guides/guia-codigo-agentic-ready.md) — guía de referencia completa del estándar de código
