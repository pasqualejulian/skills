# skills

Personal Claude Code skills, organized by category.

## Structure

```
research/       UX and design research using external tools
design/         Design process and DS documentation
figma/          Figma-specific setup and workflows
```

## Skills

### research/

| Skill | Description |
|-------|-------------|
| [mobbin-screens](research/mobbin-screens.md) | Busca un tipo de pantalla o flujo en Mobbin y genera un reporte HTML con screenshots y análisis de patterns |
| [mobbin-ux-patterns](research/mobbin-ux-patterns.md) | Dado un problema de UX, busca cómo lo resuelven industrias adyacentes en Mobbin y genera reporte con wireframe conceptual |

### design/

| Skill | Description |
|-------|-------------|
| [problem-frame](design/problem-frame.md) | Arma el brief de un problema de diseño — qué se pidió, qué notamos, qué podríamos hacer, cómo medirlo |
| [doc-component](design/doc-component.md) | Documenta un componente del design system en Figma usando el sistema Doc/Template |

### figma/

| Skill | Description |
|-------|-------------|
| [firstrun](figma/firstrun.md) | First-time setup para [uSpec](https://github.com/pasqualejulian/uSpec) — configura el MCP provider y linkea la template library |

## Usage

Copy a skill file to your project's `.claude/commands/` or `.claude/skills/` directory, or to `~/.claude/commands/` for global access.

```bash
# Global (all projects)
cp research/mobbin-screens.md ~/.claude/commands/

# Project-level
cp design/problem-frame.md .claude/commands/
```

Then invoke with `/skill-name` in Claude Code.
