# doc-component — Document a DS component using Doc/ template system

Document a design system component in Figma using the `Doc/Template/ComponentDocPage` system. Everything must use DS component instances — nothing hardcoded, nothing detached except where explicitly noted.

## File context

- **File key**: `vPTrQfPAiKhxi8XG5Kat8Y`
- **DS page ID**: `364:31200`

---

## Component IDs

### Template
| Component | ID |
|-----------|-----|
| `Doc/Template/ComponentDocPage` | `27840:23179` |

### Organisms
| Component | ID |
|-----------|-----|
| `Doc/Organism/ComponentHeader` | `27863:12741` |
| `Doc/Organism/DocSection` | `27838:23207` |
| `Doc/Organism/AnatomyPanel` | `27838:23137` |
| `Doc/Organism/Separator` | `27838:23110` |
| `Doc/Organism/VariantsGrid` | `27853:18204` (2 VariantCards/row) |
| `Doc/Organism/DosDontsGrid` | `27853:19652` |
| `Doc/Organism/UseCaseCard` | `27838:23132` (COMPONENT_SET: type=do/dont) |

### Molecules
| Component | ID | Properties |
|-----------|-----|-----------|
| `Doc/Molecule/VariantCard` | `27858:19382` | `variantName#27858:4`, `description#27858:5`, `type` (Variant/Prop/Guide), `preview#27972:0` (INSTANCE_SWAP) |
| `Doc/Molecule/PropCard` | `27854:13029` | `propName#27854:0`, `description#27854:1`, `preview#27990:0` (INSTANCE_SWAP) |
| `Doc/Molecule/AnatomyMarkerRow` | `27834:21687` | `label#27834:12`, `status#27834:13` |
| `Doc/Molecule/CaseContent` | `27834:21705` | `description#27834:16`, `type` (do/dont) |
| `Doc/Molecule/DependenceItem` | `27834:21710` | `label#27834:17` |

### Atoms
| Component | ID |
|-----------|-----|
| `Doc/Atom/NumberMarker` | via `createInstance()` on main comp |
| `Doc/Atom/StatusBadge` | has `type` variant: required/optional |

### UseCaseCard INSTANCE_SWAP
- `Doc/Organism/UseCaseCard` has `preview#27984:0` (INSTANCE_SWAP) added in Cuarto intento

---

## Section order (current — updated Sexto intento)

The `ComponentDocPage` template sections in order:

| # | Section name | Template ID | Default visibility |
|---|---|---|---|
| 0 | ComponentHeader | `27870:19415` | visible |
| 1 | **Descripción** | `27840:23243` | visible |
| 2 | Separator | `27840:23231` | visible |
| 3 | **Anatomía** | `27840:23192` (FRAME) | visible |
| 4 | Separator | `27840:23241` | visible |
| 5 | **Variantes** | `27840:23233` | visible |
| 6 | Separator | `27840:23251` | visible |
| 7 | **Do's & Don'ts** | `27840:23253` | visible |
| 8 | Separator | `27840:23261` | visible |
| 9 | **Propiedades / API** | `27840:23263` | visible |
| 10 | Separator | `28063:14527` | visible |
| 11 | **Color** | `28063:14529` | visible |
| 12 | Separator | `28063:14536` | visible |
| 13 | **Estructura** | `28063:14538` | visible |
| 14 | Separator | `28063:14545` | visible |
| 15 | **Accesibilidad** | `28063:14547` | visible |
| 16 | Separator | `28063:14554` | visible |
| 17 | **Movimiento** | `28063:14556` | visible |
| 18 | Separator (hidden) | `27840:23271` | hidden |
| 19 | Specs | `27840:23273` | hidden |
| 20 | Footer | `27870:19427` | visible |

All sections from index 1 to 17 (except Anatomy which is a FRAME) are `Doc/Organism/DocSection` instances. Find them by section name (`n.name === 'Section — 8. Color'`) or by title text inside (`n.findOne(t => t.characters === 'Color')`).

---

## SLOT mechanic — the core rule

SLOT-type nodes inside instances accept `appendChild` and `remove()` without detaching the parent. FRAME nodes do NOT.

```javascript
// ✓ WORKS — SLOT type accepts children
const slot = section.findOne(n => n.type === 'SLOT' && n.name === 'content-slot');
const inst = someComp.createInstance();
slot.appendChild(inst);

// ✗ FAILS — FRAME inside instance rejects appendChild
const frame = section.findOne(n => n.name === 'component-slot' && n.type === 'FRAME');
frame.appendChild(inst); // → "Cannot move node. New parent is an instance"
```

### CRITICAL: Set sizing AFTER appendChild — always

After appending content to a SLOT, set sizing so content fills the slot correctly:

```javascript
slot.appendChild(inst);
// Both of these MUST come after appendChild:
inst.layoutSizingHorizontal = 'FILL';   // full width ← DO NOT FORGET
inst.layoutSizingVertical = 'HUG';      // hug content height ← DO NOT FORGET
```

### Fix Container hug height

After inserting into a section slot, the parent Container frame needs to hug its content. Find it and set:

```javascript
const container = section.findOne(n => n.name === 'Container' && n.type === 'FRAME');
if (container) {
  container.primaryAxisSizingMode = 'AUTO'; // hug height
}
```

---

## INSTANCE_SWAP — swapping preview without detach

All preview-capable Doc/ molecules now have an INSTANCE_SWAP property. Use it via `setProperties`:

```javascript
// VariantCard — swap the component shown in preview-slot
variantCardInst.setProperties({
  'type': 'Variant',
  'variantName#27858:4': 'Success',
  'description#27858:5': 'Confirms a successful action.',
  'preview#27972:0': '1500:25533'  // node ID of the component variant to show
});

// UseCaseCard — swap the component in the do/dont preview
useCaseCardInst.setProperties({
  'type': 'do',
  'preview#27984:0': '1500:25533'
});

// PropCard — swap the component demonstrating the prop
propCardInst.setProperties({
  'propName#27854:0': 'type',
  'description#27854:1': 'Semantic variant: success | error | info | alert.',
  'preview#27990:0': '1500:25533'
});
```

### Adding INSTANCE_SWAP to a new Doc/ component

If a Doc/ molecule has a `preview-slot` FRAME but no INSTANCE_SWAP yet:

```javascript
// Default value must be a node ID string (NOT a component key hash)
const propKey = componentOrSet.addComponentProperty('preview', 'INSTANCE_SWAP', '1500:25533');
// propKey = "preview#<generated-id>"

// Add default instance to preview-slot inside the component definition
const previewSlot = comp.findOne(n => n.name === 'preview-slot');
const defaultInst = defaultComp.createInstance();
previewSlot.appendChild(defaultInst);
defaultInst.x = Math.round((previewSlot.width - defaultInst.width) / 2);
defaultInst.y = Math.round((previewSlot.height - defaultInst.height) / 2);
defaultInst.componentPropertyReferences = { mainComponent: propKey };
```

---

## AnatomyPanel — the one necessary detach

`Doc/Organism/AnatomyPanel` has a `component-slot` FRAME (not SLOT). Detaching is currently required to insert the component preview.

**TODO for DS**: Convert `component-slot` inside AnatomyPanel to a SLOT node to eliminate this detach.

Until then, detach only the AnatomyPanel instance — keep everything else as instances:

```javascript
const anatomyInst = doc.findOne(n => n.type === 'INSTANCE' && n.name === 'Doc/Organism/AnatomyPanel');
const apFrame = anatomyInst.detachInstance(); // Only detach this one
const compSlot = apFrame.findOne(n => n.name === 'component-slot');
compSlot.appendChild(componentInstance);
```

### Anatomy NumberMarkers — template has 4 at corners, hide them

The AnatomyPanel template includes 4 NumberMarkers at corner positions (template placeholders). After detaching, hide them:

```javascript
// Template has: 1 repositionable marker + 3 corner markers paired with 4 Lines
// Hide the 3 extra corner markers and their paired Lines
// Keep only the 1 original marker, reposition it to anatomy part 1
// Create new markers for parts 2, 3, 4

// Reposition existing marker to anatomy part position
existingMarker.x = partX - 12; // 12 = half of 24px marker width
existingMarker.y = partY - 12;
const numText = existingMarker.findOne(n => n.type === 'TEXT');
numText.characters = '1';

// Create additional markers from the same component
const nmComp = existingMarker.mainComponent;
for (let i = 1; i < 4; i++) {
  const m = nmComp.createInstance();
  ccNode.appendChild(m);
  m.x = positions[i].x;
  m.y = positions[i].y;
  m.findOne(n => n.type === 'TEXT').characters = String(i + 1);
}
```

---

## Section content patterns

### Descripción section

```javascript
// Find section by title text, then get its SLOT
const descSection = doc.findOne(n => {
  if (n.type !== 'INSTANCE') return false;
  return !!n.findOne(t => t.type === 'TEXT' && t.characters === 'Descripción');
});
const slot = descSection.findOne(n => n.type === 'SLOT' && n.name === 'content-slot');
// Add description text node or Doc/Atom/Body instance
```

### Variantes section — 2 VariantCards per VariantsGrid row

```javascript
// Add VariantsGrid for each row of 2 variants
// Step 1: append grids
const grid = variantsGridComp.createInstance();
slot.appendChild(grid);
grid.layoutSizingHorizontal = 'FILL'; // AFTER append

// Step 2: in a SEPARATE use_figma call, find grids by traversal (IDs are compound)
const section = await figma.getNodeByIdAsync(sectionId);
const slot = section.findOne(n => n.type === 'SLOT');
const grid = slot.children[0]; // or find by name

const rowFrame = grid.children.find(n => n.name === 'row');
const cards = rowFrame.children.filter(n => n.type === 'INSTANCE');
cards[0].setProperties({ 'variantName#27858:4': 'Name', 'preview#27972:0': nodeId });
```

> **Why 2 steps?** Nodes created in one script call have their final compound IDs only after that call completes. Accessing `.children` on a newly-created nested instance in the same script causes "node does not exist" errors. Always create first, then access in a subsequent call.

### Do's & Don'ts section

```javascript
const ddGrid = ddGridComp.createInstance();
slot.appendChild(ddGrid);
ddGrid.layoutSizingHorizontal = 'FILL';

// In next call: find by traversal
const rowFrame = ddGrid.children.find(n => n.name === 'row');
const [doCard, dontCard] = rowFrame.children;

doCard.setProperties({ 'type': 'do', 'preview#27984:0': doComponentNodeId });
dontCard.setProperties({ 'type': 'dont', 'preview#27984:0': dontComponentNodeId });

// Set CaseContent description
const doCaseContent = doCard.findOne(n => n.type === 'INSTANCE' && n.name === 'Doc/Molecule/CaseContent');
doCaseContent.setProperties({ 'description#27834:16': 'Use for brief confirmations after actions.' });
```

### Propiedades / API section

**TODO**: This section should use a table component (not stacked PropCards). PropCards are OK as interim solution.

Current interim approach — PropCards:

```javascript
// Append PropCards directly to slot
for (const prop of props) {
  const card = propCardComp.createInstance();
  slot.appendChild(card);
  card.layoutSizingHorizontal = 'FILL';
}
// Then in next call, set properties via slot.children traversal
```

---

## Node traversal rules

### Finding nodes across calls — always traverse from stable parent

Compound IDs like `I27954:18400;27838:23213;27977:13292` are not directly accessible via `getNodeByIdAsync` in subsequent calls from the top. Instead, traverse from a stable non-instance ancestor:

```javascript
// ✓ Reliable
const section = await figma.getNodeByIdAsync('27954:18400'); // direct FRAME/INSTANCE ID
const slot = section.findOne(n => n.type === 'SLOT');
const child = slot.children[0]; // access children from there

// ✗ Unreliable across calls
const child = await figma.getNodeByIdAsync('I27954:18400;27838:23213;27977:13292');
```

### Find section by title text (most reliable)

```javascript
const section = doc.findOne(n => {
  if (n.type !== 'INSTANCE') return false;
  return !!n.findOne(t => t.type === 'TEXT' && t.characters === 'Variantes');
});
```

### Use direct `.children` traversal, not `findAll` on instances

`findAll` on instance nodes can crash with "node does not exist" on compound IDs. Use direct `.children` + `filter`:

```javascript
// ✓ Safe
const cards = rowFrame.children.filter(n => n.type === 'INSTANCE');

// ✗ Can crash inside freshly-created instances
const cards = gridInst.findAll(n => n.type === 'INSTANCE' && ...);
```

---

## Page switching — mandatory at start of every call

```javascript
const dsPage = figma.root.children.find(p => p.id === '364:31200');
await figma.setCurrentPageAsync(dsPage);
```

---

## Text overrides in instances

Text nodes inside instances cannot be accessed by their compound IDs via `getNodeByIdAsync` reliably. Use `findOne` on the instance:

```javascript
const titleNode = instance.findOne(n => n.type === 'TEXT' && n.name === 'title');
await figma.loadFontAsync(titleNode.fontName);
titleNode.characters = 'New text';
```

Or prefer `setProperties` when the component exposes a TEXT property:

```javascript
instance.setProperties({ 'Section Title#27834:21680': 'Anatomía' });
```

---

## Run Report

Generate after every doc run. Position it at `x = doc.x + doc.width + 80, y = doc.y`.

### Integrity score formula

```javascript
let instanceCount = 0, totalStructural = 0;
doc.findAll(n => {
  if (n.type !== 'VECTOR' && n.type !== 'BOOLEAN_OPERATION') {
    totalStructural++;
    if (n.type === 'INSTANCE') instanceCount++;
  }
  return false;
});
const score = Math.round((instanceCount / totalStructural) * 100);
```

**Target**: ~35% is the honest baseline for a well-componentized doc. The denominator includes all TEXT/FRAME nodes *inside* each component instance (Toast icon container, title, subtitle, indicator rect, etc.) — this is expected structure, not hardcoding. A score of 35% with a clean INSTANCE doc root is the goal.

**Cuarto intento**: 35% but doc was FRAME (detach cascaded) — bad.
**Quinto intento**: 35% with doc as INSTANCE — correct baseline.

### Report sections
- Instance Integrity Score (with color: green ≥70%, orange ≥40%, red <40%)
- Sections: name + populated/hidden status
- DS Component Updates: any INSTANCE_SWAP or other component updates made during this run
- Issues / Next Steps: known problems to fix in next iteration

---

## Anatomy section title — compound ID pattern

The anatomy section title is NOT inside the AnatomyPanel instance. It lives in a sibling ContentSection wrapper. Find it by searching the full doc for `characters === 'Section Title'`:

```javascript
// Pattern from Quinto intento — path: doc → wrapper → ContentSection → guideline_content → TEXT
// ID example: 'I28002:20502;27840:23193;27834:21680'
const anatTitleNode = doc.findOne(n => 
  n.type === 'TEXT' && 
  n.characters === 'Section Title' && 
  n.parent?.name === 'guideline_content'
);
if (anatTitleNode) anatTitleNode.characters = 'Anatomía';
```

Note: if there are multiple results, filter by proximity to the AnatomyPanel node's y position.

---

## DS components created — new table molecules

### All table molecules at a glance

| Component | ID | Header ID | Purpose |
|-----------|-----|-----------|---------|
| `Doc/Molecule/PropRow` | `28041:14198` | `28042:14198` | Propiedades / API |
| `Doc/Molecule/ColorRow` | `28062:14527` | `28062:14536` | Color tokens per element/state |
| `Doc/Molecule/A11yRow` | `28062:14545` | `28062:14554` | Accessibility / Screen Reader |
| `Doc/Molecule/MotionRow` | `28062:14563` | `28062:14578` | Motion / animation specs |
| `Doc/Molecule/StructureRow` | `28071:14663` | `28071:14672` | Estructura / dimensions |

### Component property keys

**PropRow** (`28041:14198`):
- `propName#28041:0` | `propType#28041:1` | `propDefault#28041:2` | `required#28041:3` | `description#28041:4`

**ColorRow** (`28062:14527`):
- `element#28062:0` | `state#28062:1` | `token#28062:2` | `hex#28062:3`

**A11yRow** (`28062:14545`):
- `property#28062:4` | `value#28062:5` | `platform#28062:6` | `notes#28062:7`

**MotionRow** (`28062:14563`):
- `element#28062:8` | `property#28062:9` | `from#28062:10` | `to#28062:11` | `duration#28062:12` | `delay#28062:13` | `easing#28062:14`

**StructureRow** (`28071:14663`):
- `element#28071:0` | `property#28071:1` | `value#28071:2` | `notes#28071:3`

### Usage pattern (same for all table sections)

```javascript
// 1. Get section slot
const frame = doc.findOne(n => n.name === 'Section — 8. Color');
const container = frame.children.find(c => c.name === 'Container');
container.primaryAxisSizingMode = 'AUTO';
const slot = container.findOne(n => n.type === 'SLOT');
clearSlot(slot); // remove default content

// 2. Add header
const hdrComp = await figma.getNodeByIdAsync('28062:14536'); // ColorTableHeader
const hdr = hdrComp.createInstance();
slot.appendChild(hdr);
hdr.layoutSizingHorizontal = 'FILL';

// 3. Add data rows
const rowComp = await figma.getNodeByIdAsync('28062:14527'); // ColorRow
const row = rowComp.createInstance();
slot.appendChild(row);
row.layoutSizingHorizontal = 'FILL';
row.setProperties({
  'element#28062:0': 'indicator',
  'state#28062:1':   'default',
  'token#28062:2':   'color.feedback.success.default',
  'hex#28062:3':     '#12874A'
});
```

---

## New DS components created (Sexto intento)

| Component | ID | Properties |
|-----------|-----|-----------|
| `Doc/Molecule/PropRow` | `28041:14198` | `propName#28041:0`, `propType#28041:1`, `propDefault#28041:2`, `required#28041:3`, `description#28041:4` |
| `Doc/Molecule/PropTableHeader` | `28042:14198` | static header row, no properties |

### PropRow usage — table-format Propiedades section

```javascript
const headerComp  = await figma.getNodeByIdAsync('28042:14198');
const propRowComp = await figma.getNodeByIdAsync('28041:14198');

const hdr = headerComp.createInstance();
propSlot.appendChild(hdr);
hdr.layoutSizingHorizontal = 'FILL';

const row = propRowComp.createInstance();
propSlot.appendChild(row);
row.layoutSizingHorizontal = 'FILL';
row.setProperties({
  'propName#28041:0':    'type',
  'propType#28041:1':    'success | error | info | alert',
  'propDefault#28041:2': 'success',
  'required#28041:3':    'required',
  'description#28041:4': 'Semantic variant that controls color and icon.'
});
```

---

## Critical gotchas (Séptimo intento learnings)

### `setProperties` may fail silently on older template sections

For sections added AFTER the template was first built (e.g., Color, Estructura, Accesibilidad, Movimiento — added in Sexto intento), `setProperties({'title#27838:0': 'Color'})` works correctly. For the older original sections (Descripción, Variantes, D&D, Propiedades), the same call silently does nothing. Fall back to direct text node mutation:

```javascript
// If setProperties doesn't update the title, find the TEXT node directly:
const titleNode = section.findOne(n => n.type === 'TEXT' && n.name === 'Section Title');
// BUT guard against TEXT nodes having no .children (see below):
await figma.loadFontAsync(titleNode.fontName);
titleNode.characters = 'Descripción';
```

### `findAll` / recursive traversal crashes on TEXT nodes

TEXT nodes have no `.children` property. Any recursive traversal must guard against leaf node types:

```javascript
const LEAF_TYPES = ['TEXT','VECTOR','BOOLEAN_OPERATION','STAR','ELLIPSE','RECTANGLE','LINE','POLYGON'];
const canHaveChildren = (n) => !LEAF_TYPES.includes(n.type);

const findText = (node, name, depth) => {
  if (depth > 7) return null;
  if (node.type === 'TEXT' && node.name === name) return node;
  if (!canHaveChildren(node) || !node.children) return null;
  for (const c of node.children) {
    const f = findText(c, name, depth + 1);
    if (f) return f;
  }
  return null;
};
```

### Template slot default content may be unremovable

The template's Variantes section (Section — 3. Component Props) has a default DosDontsGrid in its slot that `clearSlot` cannot remove (`.remove()` silently fails due to component protection). If you append content to the slot, that default grid stays as first child. Fix by checking and explicitly removing it AFTER the call:

```javascript
// In a subsequent call, check and remove:
if (varSlot.children[0]?.name.includes('DosDontsGrid')) {
  try { varSlot.children[0].remove(); } catch(e) {}
}
```

### Integrity score changes with section count

The formula counts ALL structural nodes (including TEXT inside table rows). More sections = more TEXT nodes = lower percentage, even with more instances. Expected baselines:
- **~35%** — doc with Descripción, Anatomy, Variantes, D&D, Props only
- **~22%** — doc with all 9 sections including 4 table sections (Color, Estructura, A11y, Movimiento)

The lower score with more content is expected — each table row adds 4–7 TEXT nodes. Absolute instance count (target: 120+) is the real quality signal.

---

## Template section order (updated Sexto intento)

After Sexto intento, the `ComponentDocPage` template was reordered via `insertChild`:

```javascript
// Move Descripción (index 3) to index 1, then Separator to index 2
templateComp.insertChild(1, descNode);  // moves Descripción before Anatomy
templateComp.insertChild(2, sep1Node);  // keeps Separator between them
```

New order:
1. ComponentHeader
2. **Descripción** (Section — 4. Usage Guidelines) ← moved before Anatomy
3. Separator
4. **Anatomía** (Section — 2. Anatomy)
5. Separator
6. **Variantes** (Section — 3. Component Props)
7. Separator
8. **Do's & Don'ts** (Section — 5. Do's & Don'ts)
9. Separator
10. **Propiedades / API** (Section — 6. Dimensions)
11. Separator (hidden)
12. Specs (hidden)
13. Footer

---

## AnatomyPanel — updated state (Sexto intento)

Lines removed from AnatomyPanel, component-slot centered, markers repositioned.

**ComponentCanvas** (1000x480): component-slot now at x=310, y=192 (centered)

**NumberMarker positions** (over Toast anatomy at x=333, y=208):
- Marker 1 (indicator, x=0,y=0 in Toast): `x=321, y=196`
- Marker 2 (icon, x=15,y=12 in Toast): `x=336, y=208`
- Marker 3 (info/content, x=67,y=16 in Toast): `x=388, y=212`
- Marker 4 (close button, x=291,y=16 in Toast): `x=612, y=212`

---

## Slot clearing pattern — always clear before adding content

Default template content lives in slots. Always clear before adding:

```javascript
function clearSlot(slot) {
  if (!slot) return;
  while (slot.children.length > 0) {
    try { slot.children[0].remove(); } catch(e) { break; }
  }
}
```

---

## ComponentHeader text nodes (stable names)

```javascript
const header = doc.findOne(n => n.type === 'INSTANCE' && n.name === 'Doc/Organism/ComponentHeader');
const nameNode = header.findOne(n => n.type === 'TEXT' && n.name === 'ComponentName');
const catNode  = header.findOne(n => n.type === 'TEXT' && n.name === 'Category');
await figma.loadFontAsync(nameNode.fontName);
nameNode.characters = 'Toast';
await figma.loadFontAsync(catNode.fontName);
catNode.characters = 'Feedback';
```

---

## Known issues to fix in next iteration

1. **PropRow required column** → currently plain text ("required"/"optional") — should use `Doc/Atom/StatusBadge` via INSTANCE_SWAP
2. **Descripción slot** → empty after clearing default content — needs a `Doc/Atom/Body` text component for body content
3. **Integrity score** → dropped to 29% in Sexto (PropRow/PropTableHeader TEXT+FRAME nodes inflate denominator) — will improve once PropRow uses StatusBadge instances
4. **Anatomy section empty space** → Container has minimum height even when SLOT is empty — investigate DocSection min-height constraint
5. **Doc frame detach cascade** → if AnatomyPanel detach causes the parent doc INSTANCE to become FRAME, the section IDs shift — use name-based traversal as fallback ✓ (resolved via INSTANCE_SWAP)

---

## Page naming convention

```
[Número] intento - [Model] / [Context]
```
Examples: `Cuarto intento - Sonnet 4.6 / +60% Context`
