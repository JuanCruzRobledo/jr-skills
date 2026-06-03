# jr-skills

Colección curada de **Agent Skills** propias, consumidas por los *starter packs* de [jr-stack](https://github.com/JuanCruzRobledo/jr-stack).

Cada skill vive en `skills/<nombre>/SKILL.md` (más sus `references/` cuando aplica) y se materializa vía `git clone` + copia de subdir (`source.path`), el mismo patrón que usa jr-stack para skills de terceros.

## Skills

| Skill | Capa |
|-------|------|
| `clean-architecture` | backend |
| `fastapi-domain-service` | backend |
| `fastapi-code-review` | backend |
| `postgresql-table-design` | backend |
| `alembic-migrations` | backend |
| `tailwind-design-system` | ux-ui |
| `typescript-advanced-types` | ux-ui |
| `interface-design` | ux-ui |
| `zustand-store-pattern` | ux-ui |
| `react19-form-pattern` | ux-ui |
| `dashboard-crud-page` | ux-ui |
| `ws-frontend-subscription` | ux-ui |
| `help-system-content` | ux-ui |
| `monorepo-scaffold` | active-ia |

## Uso

Estas skills se instalan a través de un starter de jr-stack:

```bash
jr-stack starter add active-ia --project <ruta>
```

## Licencia

MIT
