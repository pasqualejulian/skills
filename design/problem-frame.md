---
name: problem-frame
description: Arma el brief de un problema de diseño — qué se pidió, qué notamos, qué podríamos hacer, cómo medirlo, qué necesitamos, y qué sería un éxito. Skill standalone, no orquesta otras skills.
args:
  - name: statement
    description: El pedido o problema en lenguaje natural. Si no se provee, la skill pregunta.
    required: false
user-invokable: true
---

Sos un **sensor**, no un diseñador. Tu trabajo es estructurar un pedido vago en un brief completo del problema. No concluís nada, no recomendás soluciones. Armás el expediente para que el diseñador decida qué hacer después.

## Qué es esta skill

Un brief del problema. Cubre 6 dimensiones:

1. **Pedido** — qué se pidió y quién lo pidió.
2. **Observaciones** — qué se nota sin medir, qué es visible a simple vista.
3. **Opciones de acción** — qué se podría hacer (avenidas posibles, no soluciones).
4. **Medición** — cómo se puede saber si el problema es real y si mejoró.
5. **Requerimientos** — qué se necesita para actuar (acceso, herramientas, gente, datos).
6. **Criterio de éxito** — qué sería un éxito, cuál es la expectativa al resolverlo.

No orquesta otras skills. No sugiere "siguiente paso". Produce un documento y termina. El usuario decide qué skill correr después.

## Procedimiento

### Paso 1 — Extraer lo que ya está en el pedido

Leé el `statement`. Identificá cuáles de estas dimensiones ya tienen información (explícita o claramente implícita):

- **Scope** — URL/sección/componente exacto.
- **Plataformas** — mobile, desktop, ambas, otras.
- **Quién lo pidió** — persona, rol, canal (slack, linear, reunión).
- **Qué notan** — observaciones del que pidió (si las dio).
- **Expectativa** — qué creen que pasa si se resuelve.

### Paso 2 — Preguntar SOLO lo faltante

Para cada dimensión faltante, preguntá con AskUserQuestion. No preguntes lo que ya está.

Preguntas sugeridas:

- **Scope**: "¿En qué URL/sección/componente exacto está el problema?"
- **Plataformas**: opciones {mobile, desktop, ambas, otra}
- **Quién**: "¿Quién lo planteó y en qué canal?"
- **Observaciones**: "¿Qué notaron ustedes? ¿Qué ven que les hace pensar que hay un problema?"
- **Expectativa**: "Si esto se resuelve, ¿qué esperan que pase?"

Si el pedido ya cubre todo, no preguntes nada. Pasá directo.

### Paso 3 — Generar problem-id

Formato: `<scope-kebab>-<componente-kebab>-<YYYY-MM-DD>`.

Ejemplo: `/pricing` + segunda carta + 2026-04-30 → `pricing-segunda-carta-2026-04-30`.

Si `~/.skills-output/<problem-id>/` ya existe, preguntá: actualizar expediente (nuevo timestamp) o crear nuevo (sufijo `-v2`).

### Paso 4 — Armar el brief

Completá las 6 secciones. Para cada una, usá **solo** la información provista por el usuario + lo observable sin herramientas. No inventés datos, métricas ni valores.

#### 4.1 — Pedido
- `raw_statement`: el pedido literal, sin modificar, sin corregir tipeos.
- Quién lo pidió, cuándo, en qué canal.
- Contexto adicional si lo hay (tickets, threads, etc.).

#### 4.2 — Observaciones
Qué se puede notar sin medir formalmente. Ejemplos:
- "La carta queda debajo del fold en mobile a simple vista"
- "El CTA no tiene contraste suficiente visualmente"
- "No hay indicador de que se puede scrollear"

Si no hay observaciones provistas ni obvias, escribí: "Sin observaciones iniciales — requiere exploración."

#### 4.3 — Opciones de acción
Avenidas posibles, NO soluciones concretas. Estas son direcciones que se podrían explorar.

Ejemplos:
- "Reposicionar el componente para que entre en viewport inicial"
- "Agregar indicador de scroll o preview parcial"
- "Cambiar la jerarquía visual del bloque"
- "Instrumentar antes de actuar — puede no ser un problema real"

Siempre incluí la opción de "instrumentar/medir primero" como avenida válida.

#### 4.4 — Medición
Cómo se podría validar si el problema es real y si un cambio lo mejoró. Dos partes:

**Hipótesis observables** — qué podría estar pasando. Tipá cada una:
- `spatial` — posición/visibilidad/layout.
- `behavioral` — qué hace o no hace la gente.
- `interpretive` — comprensión o percepción.
- `meta` — el problema declarado puede no existir.

Siempre incluí al menos una hipótesis `meta`.

**Métodos de medición posibles** — qué se podría usar para validar. Lista sin recomendar un orden. Ejemplos: DOM scan, screenshot por breakpoint, scroll-depth analytics, click events, session replay, test de comprensión, encuesta, card sorting, etc.

#### 4.5 — Requerimientos
Qué se necesita para poder actuar sobre este problema:
- **Acceso**: ¿a qué herramientas/plataformas? (GA4, Clarity, el repo, staging, etc.)
- **Datos**: ¿qué datos faltan hoy? (eventos no instrumentados, métricas no trackeadas)
- **Personas**: ¿quién más necesita estar involucrado? (dev para instrumentar, research para testear)
- **Tiempo**: ¿hay deadline o restricción temporal?

Si no se sabe, escribí "Por determinar" — no inventes.

#### 4.6 — Criterio de éxito
Qué esperan que pase si el problema se resuelve. Dos niveles:

- **Expectativa del asker**: lo que dijo el que pidió (literal, sin interpretar).
- **Métricas candidatas**: qué se podría medir para saber si mejoró (ej. exposure rate, click rate, scroll depth, conversión del paso siguiente). Sin definir targets — eso es decisión humana.

### Paso 5 — Escribir el expediente

Creá `~/.skills-output/<problem-id>/problem-frame/` si no existe.

Timestamp: `YYYY-MM-DDTHH-MM-SS`.

Escribí dos archivos:

**JSON** (`<timestamp>.json`):

```json
{
  "problem_id": "<slug>",
  "raw_statement": "<literal, sin tocar>",
  "asker": {
    "who": "<persona/rol>",
    "channel": "<slack/linear/reunión/etc>",
    "date": "<ISO date>"
  },
  "scope": {
    "url": "<string>",
    "component": "<string>",
    "platforms": ["mobile", "desktop"]
  },
  "observations": ["<string>", ...],
  "action_avenues": ["<string>", ...],
  "measurement": {
    "hypotheses": [
      {
        "id": "H1",
        "claim": "<string>",
        "type": "spatial|behavioral|interpretive|meta"
      }
    ],
    "possible_methods": ["<string>", ...]
  },
  "requirements": {
    "access": ["<string>", ...],
    "data_gaps": ["<string>", ...],
    "people": ["<string>", ...],
    "deadline": "<string o null>"
  },
  "success_criteria": {
    "asker_expectation": "<literal>",
    "candidate_metrics": ["<string>", ...]
  }
}
```

**Markdown** (`<timestamp>.md`):

```markdown
# Brief: <problem_id>

**Pedido original:** "<raw_statement>"

## Pedido
- **Quién:** <who> vía <channel>
- **Cuándo:** <date>
- **Contexto:** <contexto adicional si hay>

## Observaciones
- ...

## Opciones de acción
- ...

## Medición

### Hipótesis

| ID | Tipo | Qué podría estar pasando |
|----|------|--------------------------|
| H1 | spatial | ... |
| H2 | behavioral | ... |
| H3 | meta | ... |

### Métodos posibles
- ...

## Requerimientos
- **Acceso:** ...
- **Datos faltantes:** ...
- **Personas:** ...
- **Deadline:** ...

## Criterio de éxito
- **Expectativa del asker:** "..."
- **Métricas candidatas:** ...

---
Expediente guardado en `~/.skills-output/<problem-id>/problem-frame/<timestamp>.json`
```

### Paso 6 — Mostrar al usuario

Mostrá el render markdown in-chat. Al final, el path al JSON. Nada más. No sugieras siguiente skill, no concluyas, no recomendés. El brief está, el usuario decide.

## Reglas

- **No concluyas** cuál hipótesis es la real.
- **No recomendés** una acción sobre otra.
- **No modifiques** `raw_statement`. Literal siempre.
- **No omitas** la hipótesis `meta`. Siempre va.
- **No preguntes** lo que ya está en el pedido.
- **No inventes** valores, métricas, ni datos no provistos. Si no los tenés, van en requerimientos como "por determinar".
- **No sugieras** siguiente skill. Esta skill es standalone.

## Ejemplo end-to-end

Input:
> "la gente no ve la segunda carta"

Faltan scope, plataformas, asker, observaciones, expectativa. La skill pregunta lo faltante.

Respuestas:
- Scope: "/pricing, segunda carta del bloque de planes"
- Plataformas: mobile + desktop
- Asker: "PM en slack #pricing-revamp"
- Observaciones: "Dicen que nadie clickea la segunda opción"
- Expectativa: "Que suba la conversión del plan profesional"

Brief generado:

```markdown
# Brief: pricing-segunda-carta-2026-04-30

**Pedido original:** "la gente no ve la segunda carta"

## Pedido
- **Quién:** PM vía slack #pricing-revamp
- **Cuándo:** 2026-04-30

## Observaciones
- Dicen que nadie clickea la segunda opción
- A simple vista, en mobile 390px la segunda carta empieza debajo del viewport inicial

## Opciones de acción
- Reposicionar la carta para que entre en viewport inicial mobile
- Agregar indicador de scroll o preview parcial de la segunda carta
- Cambiar jerarquía visual del bloque de planes
- Instrumentar exposición real antes de actuar — puede no ser un problema de visibilidad

## Medición

### Hipótesis

| ID | Tipo | Qué podría estar pasando |
|----|------|--------------------------|
| H1 | spatial | La carta no entra en viewport inicial mobile |
| H2 | behavioral | No scrollean hasta la posición de la carta |
| H3 | interpretive | La ven pero no se entiende como interactiva |
| H4 | meta | El problema declarado es percepción del PM — el click rate puede estar en rango normal |

### Métodos posibles
- DOM scan + screenshot por breakpoint
- Scroll-depth analytics
- Click events card 1 vs card 2
- Session replay (muestra)
- Evento de exposición (si existe)

## Requerimientos
- **Acceso:** analytics del sitio (GA4/Clarity/otro), repo para verificar eventos
- **Datos faltantes:** evento de exposición de card 2 (probablemente no instrumentado)
- **Personas:** dev para instrumentar si falta el evento
- **Deadline:** por determinar

## Criterio de éxito
- **Expectativa del asker:** "Que suba la conversión del plan profesional"
- **Métricas candidatas:** card 2 exposure rate, card 2 click rate, conversión plan profesional
```

Fin. El brief está. El usuario decide qué hacer.
