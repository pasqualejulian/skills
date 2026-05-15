---
name: mobbin-screens
description: Busca en Mobbin un tipo de pantalla o flujo específico, y genera un reporte HTML con screenshots reales y análisis de patterns y tendencias.
argument-hint: "<tipo de pantalla> [plataforma: ios|web]"
allowed-tools:
  - mcp__mobbin__search_screens
  - Write
  - Bash
---

<objective>
Investigar un tipo de pantalla o flujo específico en Mobbin usando búsquedas focalizadas, y producir un reporte HTML en el home directory del usuario con screenshots reales, análisis por categoría y conclusiones accionables.

El argumento del usuario define el tipo de pantalla (ej: "onboarding", "checkout", "empty states", "settings", "profile"). Si no se especifica plataforma, usar iOS por defecto.
</objective>

<constraints>
- Máximo 3 búsquedas en Mobbin para controlar el uso de contexto
- Máximo 6 imágenes por búsqueda (`limit: 6`)
- Usar `mode: "deep"` siempre para relevancia
- El HTML se guarda en `~/[slug-del-tema]-screens-analysis.html`
- No mostrar el HTML inline en la conversación, solo confirmarlo
</constraints>

<process>

## 1. Interpretar el argumento

Leer el argumento del usuario y derivar:
- **Tema principal**: qué tipo de pantalla o flujo buscar
- **Ángulos de búsqueda**: 2-3 variaciones del query para cubrir diferentes industrias o estilos
- **Plataforma**: ios (default) o web si el usuario lo especifica

Ejemplos de ángulos:
- "onboarding" → buscar: (1) "onboarding welcome first screen new user", (2) "onboarding checklist steps progress", (3) "onboarding permissions setup"
- "checkout" → buscar: (1) "checkout payment summary order review", (2) "checkout address shipping form", (3) "checkout confirmation success"
- "empty state" → buscar: (1) "empty state no results illustration CTA", (2) "empty state first time user zero state"

## 2. Ejecutar las búsquedas

Hacer las búsquedas en paralelo cuando sea posible. Para cada búsqueda:
- Usar `limit: 6`
- Usar `mode: "deep"`
- Excluir IDs duplicados con `exclude_screen_ids` en búsquedas sucesivas

## 3. Analizar los resultados

Para cada screenshot, observar:
- **Layout y estructura**: cómo está organizada la información
- **Patrones recurrentes**: qué comparten varias apps
- **Casos interesantes**: qué hace algo de forma única o sorprendente
- **App y contexto**: qué tipo de producto es y por qué tomó esa decisión

Agrupar las pantallas en 2-4 categorías temáticas según lo que emerja.

## 4. Generar el HTML

Crear un archivo HTML completo en `~/[slug]-screens-analysis.html` con:

**Estructura del documento:**
- Header con título, eyebrow "Mobbin Research · [fecha]" y descripción
- Barra de macro-tendencias (3-4 patterns dominantes encontrados)
- Secciones por categoría, cada una con:
  - Título + descripción del pattern + tags
  - Callout con el insight clave de esa categoría
  - Grid de pantallas (cada una: imagen `src` con la URL de Mobbin + app name + nota de análisis + label de pattern)
- Sección de conclusiones (4-6 puntos accionables para quien va a diseñar este tipo de pantalla)

**Estilo visual:**
- Dark mode (`#0e0e10` background)
- Cards con borde sutil, hover effect
- Imágenes con `aspect-ratio: 9/19` para iOS, `16/9` para web
- Los colores de los tags y pills deben variar por categoría (indigo, teal, green, rose, amber, purple)
- Typography: system font stack, bold headings, muted subtext

**Las imágenes de Mobbin se cargan directamente con su URL** (formato: `https://mobbin.com/api/mcp/short/XXXXX`). No usar base64.

## 5. Confirmar al usuario

Responder con:
- Cuántas pantallas se analizaron y de qué apps
- Los 2-3 patterns más importantes encontrados
- El path del archivo generado con el comando para abrirlo: `open ~/[nombre].html`

</process>
