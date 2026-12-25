# public-skills

Marketplace de skills públicas para Claude. Este repo no copia las skills: solo enlaza a su repo original.

> **Este repo es público.** No subas nada interno, de clientes ni contraseñas.

## Skills

| Skill | Qué hace | Autor |
|---|---|---|
| `find-skills` | Busca skills en [skills.sh](https://skills.sh) | [Vercel Labs](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) |

## Instalar

**Claude en escritorio o web**

1. **Explore → Plugins → Add → Add marketplace**
2. Pega `piternet-ai/public-skills`
3. Instala las skills que quieras y activa **Sync automatically**

**Claude Code**

```
/plugin marketplace add piternet-ai/public-skills
/plugin install find-skills@piternet-public-skills
```

## Agregar una skill

Agrega una entrada en `plugins`, dentro de `.claude-plugin/marketplace.json`, copiando la de `find-skills` y cambiando `name`, `description`, `homepage`, `url` y `path`. Después súmala a la tabla de arriba.

Las skills enlazadas se actualizan desde su repo original sin revisión previa. Agrega solo autores de confianza.
