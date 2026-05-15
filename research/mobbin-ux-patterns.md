---
name: mobbin-ux-patterns
description: Dado un problema de UX o necesidad del usuario, busca en Mobbin cómo lo resuelven industrias adyacentes y genera un reporte HTML con patterns transferibles, wireframe conceptual y conclusiones de diseño.
argument-hint: "<problema o necesidad de UX>"
allowed-tools:
  - mcp__mobbin__search_screens
  - Write
  - Bash
---

<objective>
Investigar un problema de UX específico buscando cómo lo resuelven otras industrias en Mobbin — no el producto en sí, sino el patrón subyacente. Producir un reporte HTML con screenshots reales, análisis de transferibilidad, un wireframe conceptual en HTML/CSS y conclusiones de diseño.

El argumento describe la necesidad del usuario final, no el tipo de pantalla. Ejemplos válidos:
- "acceso de empleado al edificio con QR"
- "recordarle al usuario qué dejó incompleto"
- "mostrar progreso en un proceso largo"
- "onboarding sin fricción para usuarios no técnicos"
- "checkout para compra recurrente"
</objective>

<constraints>
- Máximo 3 búsquedas Mobbin para controlar contexto
- Máximo 6 imágenes por búsqueda
- Usar `mode: "deep"` siempre
- El HTML se guarda en `~/ux-patterns-[slug].html`
- El wireframe es HTML/CSS puro (no imágenes), simple y anotado
</constraints>

<process>

## 1. Descomponer el problema

Antes de buscar, analizar el argumento del usuario:

**Identificar la necesidad core**: ¿qué tarea está tratando de cumplir el usuario? Separarla de la solución específica del dominio.

**Mapear a industrias adyacentes**: ¿qué otras industrias tienen el mismo problema?
- Acceso físico → retail (QR de member card), aerolíneas (boarding pass), eventos (entry pass)
- Progreso largo → fintech (onboarding de cuenta), salud (setup de perfil médico), fitness (first workout)
- Recordar incompleto → ecommerce (carrito abandonado), apps de productividad (draft recovery), social (perfil incompleto)

Hacer este mapeo explícito antes de buscar.

## 2. Diseñar las búsquedas

Basado en el mapeo, definir 2-3 queries orientados a los **patterns**, no al dominio:
- Query 1: el patrón más directo en la industria más cercana
- Query 2: el mismo patrón en una industria sorprendente
- Query 3: variante del patrón (ej: si el principal es "QR pass", el tercero puede ser "ticket confirmation with details")

## 3. Ejecutar las búsquedas

Hacer las búsquedas con `limit: 6`, `mode: "deep"`. Excluir duplicados entre búsquedas.

## 4. Analizar transferibilidad

Para cada screenshot, evaluar:
- ¿Qué **componente específico** de esta pantalla resuelve el problema del usuario?
- ¿Qué cambiaría para transplantarlo al dominio original?
- ¿Hay algo que **no** transferir (friction que no aplica, complejidad innecesaria)?

Clasificar cada pantalla con un nivel de transferibilidad:
- **Directo**: se puede usar casi sin cambios
- **Adaptable**: necesita ajuste de contenido/contexto
- **Inspiración**: el concepto aplica pero la ejecución sería diferente

## 5. Generar el HTML

Crear `~/ux-patterns-[slug].html` con:

**Estructura:**

1. **Header** — problema original del usuario, eyebrow "Mobbin Research · [fecha]", descripción del approach (buscar patterns adyacentes, no el dominio)

2. **Notice box** — explicar honestamente si Mobbin tiene o no apps del dominio exacto, y cuáles son las fuentes de referencia usadas

3. **Mapa de necesidades** — tabla o grid que muestra: necesidad → industria adyacente → pattern encontrado. Una fila por necesidad.

4. **Secciones por pattern** — para cada pattern encontrado:
   - Título del pattern + descripción
   - Callout: "Qué aplica al [dominio original]" — explicar la transferencia de forma concreta
   - Grid de 3-6 screenshots con: imagen + app name + nota de análisis + badge de transferibilidad
   
5. **Wireframe conceptual** — un mockup de teléfono en HTML/CSS puro que muestra cómo quedaría la pantalla aplicando los patterns encontrados. Debe tener:
   - Status bar simple
   - Secciones numeradas y anotadas
   - Colores de fondo sólidos o bordes para indicar tipos de componente
   - Panel de anotaciones al lado explicando cada decisión y qué app/pattern la inspiró

6. **Conclusiones** — 4-6 insights accionables para el diseñador

**Estilo visual:**
- Dark mode (`#0a0a0f`)
- Mismo sistema de colores que los otros skills de Mobbin (indigo para acceso, verde para confirmación, amber para warnings, etc.)
- Grid de pantallas con `aspect-ratio: 9/19`
- Wireframe del teléfono con `border-radius: 32px`, padding interno, componentes como divs estilizados

**Las imágenes usan directamente la URL de Mobbin** (formato `https://mobbin.com/api/mcp/short/XXXXX`), nunca base64.

## 6. Confirmar al usuario

Responder con:
- El mapeo problema → industrias que se usó
- Los 2-3 patterns clave encontrados y de dónde vienen
- Qué hay en el wireframe
- Path del archivo + `open ~/[nombre].html`

</process>
