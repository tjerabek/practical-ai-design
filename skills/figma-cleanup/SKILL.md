---
name: figma-cleanup
description: "Audit and clean up a Figma frame — rename generic layers, fix spacing violations, remove hidden layers, unwrap passthrough wrappers, tokenize spacing with library variables, assign text styles, and bind hardcoded colors to library tokens. Use this skill whenever the user wants to clean up, audit, lint, or organize a Figma file or frame, even if they just say 'tidy up my design', 'fix my layer names', 'tokenize my design', or 'make my layers consistent'."
---

# Figma Layer Audit & Cleanup

## Setup

If the user hasn't provided a Figma URL, ask for one. Then extract:
- `fileKey` — the segment between `/file/` and the next `/`
- `nodeId` — the `node-id` query param value, with any `-` replaced by `:`

**Example:** `https://www.figma.com/file/ABC123/Title?node-id=5-12` → `fileKey = "ABC123"`, `nodeId = "5:12"`

Ask the user for their **spacing scale** if they haven't specified one. Default to a 4px-base Tailwind-style scale: `[0, 1, 2, 4, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 56, 64, 80, 96]`. An 8pt grid would be `[0, 8, 16, 24, 32, 40, 48, 64]`. Store the confirmed array as `ALLOWED_SPACING`.

### How code blocks work in this skill

Each `use_figma` call runs in an isolated context. Before executing any code block, **substitute two constants at the top** with the actual values for this session:

```js
const ROOT_ID = "REPLACE_WITH_NODEID";      // e.g. "5:12"
const ALLOWED = new Set(REPLACE_WITH_SCALE); // e.g. new Set([0,4,8,16,24,32,48,64])
```

Phase 1 returns a result object — store it. Subsequent phases reference fields from it (e.g. `scanResult.unlinkedTexts`). Skip a phase entirely if its relevant count is 0.

---

## Phase 1 — Scan (parallel)

Run **simultaneously**:
- `get_metadata(fileKey, nodeId)` — structural overview
- `use_figma` — single scan collecting everything needed for Phases 2–7:

```js
const ROOT_ID = "REPLACE_WITH_NODEID";
const ALLOWED = new Set(REPLACE_WITH_SCALE);

// Navigate to the page containing ROOT_ID and record its name
let targetPageName = null;
for (const page of figma.root.children) {
  await figma.setCurrentPageAsync(page);
  if (await figma.getNodeByIdAsync(ROOT_ID)) { targetPageName = page.name; break; }
}
if (!targetPageName) return { error: "Node not found on any page" };

const root = await figma.getNodeByIdAsync(ROOT_ID);
const all = [root, ...root.findAll(() => true)];

const nearest = v => [...ALLOWED].reduce((p, c) => Math.abs(c - v) < Math.abs(p - v) ? c : p);
const isOwn = n => !n.id.includes(";");

// 1. Generic layer names
const generics = all.filter(n =>
  isOwn(n) && /^(Frame|Group|Rectangle|Ellipse|Vector|Line|Polygon|Star|Boolean)\s+\d+$/.test(n.name)
).map(n => ({ id: n.id, name: n.name, type: n.type }));

// 2. Instances — text + mainComponent for semantic renaming
const instances = await Promise.all(
  all.filter(n => isOwn(n) && n.type === "INSTANCE").map(async n => {
    const main = await n.getMainComponentAsync();
    const texts = n.findAll(t => t.type === "TEXT").map(t => t.characters).filter(Boolean).slice(0, 2);
    return { id: n.id, name: n.name, width: Math.round(n.width), visible: n.visible, mainComponent: main?.name ?? null, texts };
  })
);

// 3. Spacing violations (own nodes, outside scale, range 1–200)
const spacingViolations = [];
for (const n of all) {
  if (!["FRAME", "COMPONENT", "INSTANCE", "COMPONENT_SET"].includes(n.type)) continue;
  for (const prop of ["paddingTop", "paddingBottom", "paddingLeft", "paddingRight", "itemSpacing"]) {
    const v = Math.round(n[prop] ?? 0);
    if (v > 0 && v <= 200 && !ALLOWED.has(v))
      spacingViolations.push({ id: n.id, name: n.name, isOwn: isOwn(n), prop, value: v, suggested: nearest(v) });
  }
}

// 4. Hidden own nodes
const hiddenOwn = all.filter(n => isOwn(n) && n.visible === false)
  .map(n => ({ id: n.id, name: n.name, type: n.type }));

// 5. Passthrough wrappers (own FRAME, 1 visible child, no fill/stroke/effect/padding)
const wrappers = all.filter(n => n.type === "FRAME" && isOwn(n)).filter(n => {
  const vis = (n.children || []).filter(c => c.visible !== false);
  return vis.length === 1
    && !n.fills?.some(f => f.visible !== false && f.opacity > 0)
    && !n.strokes?.length
    && !n.effects?.some(e => e.visible !== false)
    && !(n.paddingTop || n.paddingBottom || n.paddingLeft || n.paddingRight);
}).map(n => {
  const child = n.children.find(c => c.visible !== false);
  return { id: n.id, name: n.name, childId: child.id, childName: child.name };
});

// 6. Spacing snapshot (for tokenization in Phase 5)
const spacingSnapshot = all.filter(n => isOwn(n) && ["FRAME", "COMPONENT"].includes(n.type)).map(n => ({
  id: n.id, name: n.name,
  paddingTop: n.paddingTop, paddingBottom: n.paddingBottom,
  paddingLeft: n.paddingLeft, paddingRight: n.paddingRight,
  itemSpacing: n.itemSpacing,
})).filter(n => Object.values(n).slice(2).some(v => v > 0));

// 7. Text nodes without a style
const unlinkedTexts = all.filter(n => isOwn(n) && n.type === "TEXT" && !n.textStyleId)
  .map(n => ({
    id: n.id, name: n.name,
    chars: n.characters.slice(0, 40),
    fontSize: typeof n.fontSize === "number" ? n.fontSize : null,
    fontWeight: typeof n.fontWeight === "number" ? n.fontWeight : null,
    fontFamily: n.fontName?.family ?? null,
  }));

// 8. Hardcoded colors (SOLID fill/stroke without a bound variable)
const unlinkedColors = [];
for (const n of all.filter(isOwn)) {
  for (const target of ["fills", "strokes"]) {
    if (!Array.isArray(n[target])) continue;
    n[target].forEach((paint, i) => {
      if (paint.type !== "SOLID" || paint.visible === false) return;
      if (paint.boundVariables?.color) return;
      unlinkedColors.push({
        id: n.id, name: n.name, type: n.type, target, index: i,
        r: Math.round(paint.color.r * 255),
        g: Math.round(paint.color.g * 255),
        b: Math.round(paint.color.b * 255),
        opacity: paint.opacity ?? 1,
      });
    });
  }
}

return { targetPageName, generics, instances, spacingViolations, hiddenOwn, wrappers,
         spacingSnapshot, unlinkedTexts, unlinkedColors, screenWidth: root.width };
```

Present a quick count summary (generics, instances, violations, hidden, wrappers, unlinkedTexts, unlinkedColors) before proceeding.

---

## Phase 2 — Rename + spacing fix (parallel)

Run **two `use_figma` calls simultaneously**. Both must navigate to the correct page first using `targetPageName` from Phase 1:

```js
// Page navigation — use at top of BOTH Phase 2 calls:
const targetPage = figma.root.children.find(p => p.name === "REPLACE_WITH_TARGET_PAGE_NAME");
if (targetPage) await figma.setCurrentPageAsync(targetPage);
```

**A) Renaming** — give each node a semantic name based on its content, hierarchy, and purpose. Good rename heuristics:
- A frame containing a heading + nav links → `"Header"` or `"Navbar"`
- A frame containing a product image + title + price → `"Product Card"`
- An instance of `Button/Primary` with text "Submit" → `"Button / Submit"`
- An icon with suffix `Icon 1` → `"Icon"` (drop the suffix unless variants are semantically distinct)
- Avoid renaming master components (ID contains `;`).

**B) Spacing fix** — correct own nodes whose values fall outside the allowed scale:

```js
const violations = REPLACE_WITH_VIOLATIONS_ARRAY; // from Phase 1 result

for (const { id, prop, suggested, isOwn: own } of violations) {
  if (!own) continue; // skip library components — log as recommendations
  const node = await figma.getNodeByIdAsync(id);
  if (!node) continue;
  node[prop] = suggested;
}
```

---

## Phase 3 — Hidden layers

Show the `hiddenOwn` list and ask for confirmation. **Warn the user this is permanent** (reversible only via Figma's in-session undo). After approval:

```js
const hiddenOwn = REPLACE_WITH_HIDDEN_OWN_ARRAY; // from Phase 1

for (const { id } of hiddenOwn) {
  const n = await figma.getNodeByIdAsync(id);
  if (n) n.remove();
}
```

---

## Phase 4 — Passthrough wrappers

Show the `wrappers` list and ask for confirmation. **Warn the user this is permanent.** After approval, use an **iterative dynamic algorithm** — a static list fails for nested wrappers (unwrapping the outer one can expose a new inner wrapper).

```js
const ROOT_ID = "REPLACE_WITH_NODEID";
const targetPage = figma.root.children.find(p => p.name === "REPLACE_WITH_TARGET_PAGE_NAME");
if (targetPage) await figma.setCurrentPageAsync(targetPage);

const isWrapper = (n) => {
  if (n.type !== "FRAME" || n.id?.includes(";")) return false;
  const vis = (n.children || []).filter(c => c.visible !== false);
  return vis.length === 1
    && !n.fills?.some(f => f.visible !== false && (f.opacity ?? 1) > 0)
    && !n.strokes?.length
    && !n.effects?.some(e => e.visible !== false)
    && !(n.paddingTop || n.paddingBottom || n.paddingLeft || n.paddingRight);
};

const unwrap = (wrapper) => {
  const child = wrapper.children.find(c => c.visible !== false);
  const parent = wrapper.parent;
  if (!child || !parent) return false;
  const idx = parent.children.indexOf(wrapper);
  const cAbs = { x: child.absoluteTransform[0][2], y: child.absoluteTransform[1][2] };
  const pAbs = { x: parent.absoluteTransform[0][2], y: parent.absoluteTransform[1][2] };
  parent.insertChild(idx, child);
  child.x = cAbs.x - pAbs.x;
  child.y = cAbs.y - pAbs.y;
  wrapper.remove();
  return true;
};

let totalUnwrapped = 0, iterations = 0;
while (iterations < 10) {
  const root = await figma.getNodeByIdAsync(ROOT_ID);
  if (!root) break;
  const all = root.findAll(() => true);
  const wrappers = all.filter(isWrapper);
  if (wrappers.length === 0) break;
  const innermost = wrappers.filter(w => !w.children.some(c => isWrapper(c)));
  const toProcess = innermost.length > 0 ? innermost : wrappers;
  let unwrappedThisRound = 0;
  for (const w of toProcess) if (unwrap(w)) { totalUnwrapped++; unwrappedThisRound++; }
  if (unwrappedThisRound === 0) break;
  iterations++;
}
return { totalUnwrapped, iterations };
```

If the 10-iteration limit is reached and wrappers remain, report this to the user.

---

## Phase 5 — Spacing tokenization

Re-collect the snapshot after Phases 3/4 — the tree may have changed. The strategy is **linked libraries first, local file variables as fallback** — library tokens are the canonical source of truth for a design system, but if the chosen library collection doesn't cover all the spacing values in the frame, local file variables can fill the gaps.

**Collection detection:** Score each library collection by whether its name contains spacing-related keywords. If the top candidates are tied, **pause and ask the user to pick before continuing** — never silently auto-select when ambiguous.

**Token preference:** When multiple FLOAT variables share the same value, prefer: (1) library variables over local ones, and (2) names suggesting spacing (`space`, `gap`, `pad`, `spacing`) over collision-risk names (`round`, `radius`, `corner`, `shadow`, `blur`, `stroke`).

```js
const ROOT_ID = "REPLACE_WITH_NODEID";
const ALLOWED = new Set(REPLACE_WITH_SCALE);
const targetPage = figma.root.children.find(p => p.name === "REPLACE_WITH_TARGET_PAGE_NAME");
if (targetPage) await figma.setCurrentPageAsync(targetPage);

// ── Step 1: Find the best library collection ──
const colls = await figma.teamLibrary.getAvailableLibraryVariableCollectionsAsync();
const candidates = [];
for (const c of colls) {
  const vars = await figma.teamLibrary.getVariablesInLibraryCollectionAsync(c.key);
  const floats = vars.filter(v => v.resolvedType === "FLOAT");
  if (floats.length === 0) continue;
  const score = c.name.toLowerCase().match(/spacing|space|gap|padding|token/) ? 2 : 0;
  candidates.push({ collection: c, score, floatCount: floats.length });
}
candidates.sort((a, b) => b.score - a.score || b.floatCount - a.floatCount);

// If top candidates are tied in score, surface them for user selection
const topScore = candidates[0]?.score ?? -1;
const tied = candidates.filter(c => c.score === topScore && topScore > 0);
if (tied.length > 1) {
  return { ambiguous: true, candidates: tied.map(c => c.collection.name) };
  // Ask user: "Multiple spacing collections found: [list]. Which one should I use?"
  // Then re-run with the user's choice hardcoded as spacingColl
}

const spacingColl = candidates[0]?.collection ?? null;

// ── Step 2: Re-collect spacing snapshot ──
const root = await figma.getNodeByIdAsync(ROOT_ID);
const all = [root, ...root.findAll(() => true)];
const isOwn = n => !n.id.includes(";");
const spacingSnapshot = all
  .filter(n => isOwn(n) && ["FRAME", "COMPONENT"].includes(n.type))
  .map(n => ({
    id: n.id, name: n.name,
    paddingTop: n.paddingTop, paddingBottom: n.paddingBottom,
    paddingLeft: n.paddingLeft, paddingRight: n.paddingRight,
    itemSpacing: n.itemSpacing,
  }))
  .filter(n => Object.values(n).slice(2).some(v => v > 0));

const neededValues = new Set(
  spacingSnapshot.flatMap(n =>
    ["paddingTop", "paddingBottom", "paddingLeft", "paddingRight", "itemSpacing"]
      .map(p => n[p]).filter(v => v > 0 && ALLOWED.has(v))
  )
);

const SPACING_PATTERN = /space|gap|pad|spacing|^p-\d|^s-\d|^sp-\d/i;
const COLLISION_PATTERN = /round|radius|corner|border|shadow|blur|stroke/i;

// ── Step 3: Build valueMap from library variables (preferred source) ──
const valueMap = {};
let libSource = "none";
if (spacingColl) {
  libSource = spacingColl.name;
  const libVars = await figma.teamLibrary.getVariablesInLibraryCollectionAsync(spacingColl.key);
  for (const v of libVars.filter(v => v.resolvedType === "FLOAT")) {
    const imported = await figma.variables.importVariableByKeyAsync(v.key);
    const val = Object.values(imported.valuesByMode)[0];
    if (typeof val !== "number" || !neededValues.has(val)) continue;
    const isSpacing = SPACING_PATTERN.test(imported.name);
    const isCollision = COLLISION_PATTERN.test(imported.name);
    if (!valueMap[val] || (isSpacing && !isCollision)) valueMap[val] = imported;
  }
}

// ── Step 4: Fallback — fill gaps from local file variable collections ──
// Only values not already covered by a library token are considered here.
const coveredByLib = new Set(Object.keys(valueMap).map(Number));
const uncovered = [...neededValues].filter(v => !coveredByLib.has(v));
let localFallbackCount = 0;

if (uncovered.length > 0) {
  const localColls = figma.variables.getLocalVariableCollections();
  for (const lc of localColls) {
    for (const varId of lc.variableIds) {
      const variable = figma.variables.getVariableById(varId);
      if (!variable || variable.resolvedType !== "FLOAT") continue;
      const val = Object.values(variable.valuesByMode)[0];
      if (typeof val !== "number" || !neededValues.has(val)) continue;
      if (valueMap[val]) continue; // library already covers this value
      const isSpacing = SPACING_PATTERN.test(variable.name);
      const isCollision = COLLISION_PATTERN.test(variable.name);
      if (!isCollision || isSpacing) {
        valueMap[val] = variable;
        localFallbackCount++;
      }
    }
  }
}

if (Object.keys(valueMap).length === 0) {
  return { error: "No matching FLOAT variables found in library or local collections — skipping spacing tokenization" };
}

// ── Step 5: Bind variables to spacing properties ──
const props = ["paddingTop", "paddingBottom", "paddingLeft", "paddingRight", "itemSpacing"];
let count = 0;
const applied = [];
for (const snap of spacingSnapshot) {
  const node = await figma.getNodeByIdAsync(snap.id);
  if (!node) continue;
  for (const prop of props) {
    const val = snap[prop];
    if (val > 0 && valueMap[val]) {
      node.setBoundVariable(prop, valueMap[val]);
      count++;
      applied.push({ node: node.name, prop, value: val, var: valueMap[val].name });
    }
  }
}

// Correction pass: if any collision-risk variable (radius, rounding) ended up on a spacing
// property, replace it with the proper spacing token
let corrected = 0;
for (const n of all.filter(isOwn)) {
  if (!["FRAME", "COMPONENT", "INSTANCE"].includes(n.type)) continue;
  for (const prop of props) {
    const bound = n.boundVariables?.[prop];
    if (!bound) continue;
    const variable = figma.variables.getVariableById(bound.id);
    if (!variable || !COLLISION_PATTERN.test(variable.name)) continue;
    const val = Object.values(variable.valuesByMode)[0];
    if (valueMap[val] && SPACING_PATTERN.test(valueMap[val].name)) {
      n.setBoundVariable(prop, valueMap[val]);
      corrected++;
    }
  }
}

return { boundCount: count, corrected, libSource, localFallbackCount,
         valueMap: Object.fromEntries(Object.entries(valueMap).map(([v, r]) => [v, r.name])), applied };
```

---

## Phase 6 — Typography

Single `use_figma` call. `unlinkedTexts` and `screenWidth` come from the Phase 1 result. Nodes deleted in Phases 3/4 return `null` from `getNodeByIdAsync` and are skipped safely.

The strategy mirrors Phase 5: **linked library text styles first, local file text styles as fallback.** Library styles represent the design system's canonical typography; local styles fill any gaps (e.g. one-off styles defined only in this file).

**Screen type** (from `screenWidth`):
- `≤ 430` → **mobile**, hint = `"mobile"`
- `431–768` → **tablet**, hint = `"mobile"` (prefer mobile-style variants)
- `> 768` → **desktop**, hint = `"desktop"`

```js
const unlinkedTexts = REPLACE_WITH_UNLINKED_TEXTS;  // from Phase 1 result
const screenWidth = REPLACE_WITH_SCREEN_WIDTH;       // from Phase 1 result

const targetPage = figma.root.children.find(p => p.name === "REPLACE_WITH_TARGET_PAGE_NAME");
if (targetPage) await figma.setCurrentPageAsync(targetPage);

const isMobile = screenWidth <= 768;
const screenHint = isMobile ? "mobile" : "desktop";
const oppositeHint = isMobile ? "desktop" : "mobile";

// ── Step 1: Collect library text styles (preferred source) ──
const allStyles = [];
const libStyles = await figma.teamLibrary.getAvailableLibraryTextStylesAsync();
for (const s of libStyles) {
  const style = await figma.importStyleByKeyAsync(s.key);
  allStyles.push({
    key: s.key, name: s.name, style,
    fontSize: style.fontSize, fontWeight: style.fontWeight,
    source: "library" // library styles get priority in scoring
  });
}

// ── Step 2: Collect local file text styles as fallback ──
const localStyles = figma.getLocalTextStyles();
for (const style of localStyles) {
  allStyles.push({
    key: style.key, name: style.name, style,
    fontSize: style.fontSize, fontWeight: style.fontWeight,
    source: "local"
  });
}

// ── Step 3: Find best match — library styles get a scoring bonus ──
const findBest = (fontSize, fontWeight) => {
  let best = null, bestScore = Infinity;
  for (const s of allStyles) {
    const sizeDiff = Math.abs((s.fontSize ?? 0) - (fontSize ?? 0));
    const weightDiff = Math.abs((s.fontWeight ?? 400) - (fontWeight ?? 400)) / 100;
    const screenBonus = s.name.toLowerCase().includes(screenHint) ? -2 : 0;
    const screenMalus = s.name.toLowerCase().includes(oppositeHint) ? 5 : 0;
    // Prefer library styles over local ones (small tie-breaker penalty for local)
    const sourcePenalty = s.source === "local" ? 1 : 0;
    const score = sizeDiff + weightDiff * 0.5 + screenBonus + screenMalus + sourcePenalty;
    if (score < bestScore) { bestScore = score; best = s; }
  }
  return { best, score: bestScore };
};

let count = 0, libCount = 0, localCount = 0;
const applied = [];
for (const { id, fontSize, fontWeight, chars } of unlinkedTexts) {
  const node = await figma.getNodeByIdAsync(id);
  if (!node || node.type !== "TEXT") continue;
  if (typeof node.fontSize !== "number") continue; // skip mixed-font nodes
  const { best, score } = findBest(node.fontSize, node.fontWeight);
  if (!best || score > 20) continue; // too distant — skip
  node.textStyleId = best.style.id;
  count++;
  if (best.source === "library") libCount++; else localCount++;
  applied.push({ id, chars, fontSize: node.fontSize, assignedStyle: best.name, source: best.source, score });
}

return { appliedCount: count, libCount, localCount,
         totalStylesAvailable: { library: libStyles.length, local: localStyles.length }, applied };
```

---

## Phase 7 — Colors

Single `use_figma` call. `unlinkedColors` comes from the Phase 1 result — nodes no longer present return `null` and are skipped.

RGB Euclidean distance: `< 15` → auto-bind; `≥ 15` → skip. After the phase, show the user any skipped colors so they can assign them manually.

```js
const unlinkedColors = REPLACE_WITH_UNLINKED_COLORS; // from Phase 1 result

const targetPage = figma.root.children.find(p => p.name === "REPLACE_WITH_TARGET_PAGE_NAME");
if (targetPage) await figma.setCurrentPageAsync(targetPage);

const colls = await figma.teamLibrary.getAvailableLibraryVariableCollectionsAsync();
const colorVars = [];
for (const coll of colls) {
  const vars = await figma.teamLibrary.getVariablesInLibraryCollectionAsync(coll.key);
  for (const v of vars.filter(v => v.resolvedType === "COLOR")) {
    const imported = await figma.variables.importVariableByKeyAsync(v.key);
    const val = Object.values(imported.valuesByMode)[0];
    if (val && typeof val.r === "number") {
      colorVars.push({ variable: imported, name: imported.name,
        r: Math.round(val.r * 255), g: Math.round(val.g * 255), b: Math.round(val.b * 255) });
    }
  }
}

const findNearest = (r, g, b) => {
  let best = null, bestDist = Infinity;
  for (const cv of colorVars) {
    const dist = Math.sqrt((cv.r - r) ** 2 + (cv.g - g) ** 2 + (cv.b - b) ** 2);
    if (dist < bestDist) { bestDist = dist; best = cv; }
  }
  return { best, dist: bestDist };
};

let count = 0;
const applied = [], skipped = [];
const THRESHOLD = 15;

for (const { id, target, index, r, g, b, name } of unlinkedColors) {
  const node = await figma.getNodeByIdAsync(id);
  if (!node) continue;
  const { best, dist } = findNearest(r, g, b);
  const hex = `#${r.toString(16).padStart(2,'0')}${g.toString(16).padStart(2,'0')}${b.toString(16).padStart(2,'0')}`;
  if (!best || dist >= THRESHOLD) { skipped.push({ name, hex, dist: Math.round(dist ?? 999) }); continue; }
  const paints = [...node[target]];
  const newPaint = figma.variables.setBoundVariableForPaint(paints[index], 'color', best.variable);
  paints[index] = newPaint;
  node[target] = paints;
  count++;
  applied.push({ name: node.name, target, hex, varName: best.name, dist: Math.round(dist) });
}

return { boundCount: count, applied, skipped };
```

---

## Phase 8 — Summary

Run `get_metadata` to verify the final structure. Present results:

```
## Audit Results

| Step                    | Action               | Count |
|-------------------------|----------------------|-------|
| Rename (generic)        | layers renamed       | N     |
| Rename (semantic)       | instances renamed    | N     |
| Spacing fix             | values corrected     | N     |
| Hidden layers           | nodes removed        | N     |
| Passthrough wrappers    | wrappers unwrapped   | N     |
| Spacing variables       | properties bound     | N     |
| Typography              | text styles assigned | N     |
| Colors                  | fills/strokes bound  | N     |
| **Total changes**       |                      | **N** |

Estimated data savings: (hidden + wrappers) × 200 B ≈ ~X kB
```

If any colors were skipped in Phase 7, list them below the table.
