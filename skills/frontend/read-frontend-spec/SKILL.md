---
name: read-frontend-spec
description: Fetches the relevant frontend spec pages from Azure DevOps Wiki before starting any frontend task. Use this at the beginning of any frontend implementation task to load the applicable lineamientos.
---

Before writing any frontend code, fetch the spec pages that apply to the task. Use the `ado` MCP server with the `wiki_get_wiki_page` tool.

## Step 1 — Identify which specs apply

| If the task involves… | Fetch these wiki pages |
|----------------------|------------------------|
| Creating/modifying folder structure or routing | `/Engineering/Frontend/Arquitectura` |
| Any UI component | `/Engineering/Frontend/Patrones-de-Componentes` + `/Engineering/Frontend/Design-System-y-Estilos` |
| API calls (REST or GraphQL) | `/Engineering/Frontend/Capa-API-y-GraphQL` |
| Server data, queries, mutations | `/Engineering/Frontend/Gestión-de-Estado` |
| Forms with user input | `/Engineering/Frontend/Formularios` |
| WebSocket or SSE | `/Engineering/Frontend/Tiempo-Real` |
| Auth, tokens, CSRF, RBAC | `/Engineering/Frontend/Seguridad` |
| Writing tests | `/Engineering/Frontend/Pruebas` |
| Dependencies or config | `/Engineering/Frontend/Tech-Stack` |
| UI tokens or colors | `/Engineering/Frontend/Design-System-y-Estilos` + `/Proyecto/Diseño y Colores/Paleta Colores` |

## Step 2 — Fetch each relevant page

For each applicable page, call:

```
tool: wiki_get_wiki_page
server: ado
params:
  org: jyunior
  project: Trueques TI
  wiki: MentorIT.wiki
  path: <page path from table above>
```

## Step 3 — Read the antipatterns section

Every wiki page ends with a "Patrones Prohibidos" section. Read it before starting — it defines what NOT to do, which is as important as the positive patterns.

## Step 4 — Proceed with implementation

Only start writing code after reading the relevant specs. If the spec contradicts the task requirements, document the conflict in a comment on the issue before proceeding.
