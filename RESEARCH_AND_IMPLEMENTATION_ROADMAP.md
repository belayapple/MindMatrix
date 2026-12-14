# Mind Map — Research findings and implementation roadmap

Date: 13 December 2026

## Scope and product constraints

This is an incremental improvement plan for the existing Mind Map PWA. Preserve the app's identity, current map data, templates, drawing tools, layouts, and workflows. Keep the experience simple and canvas-first; advanced controls should appear only when relevant.

## Evidence reviewed

1. **Schroeder et al. (2018), “Studying and Constructing Concept Maps: A Meta-Analysis,” Educational Psychology Review.**
   - Synthesized 142 effect sizes involving 11,814 participants.
   - Reported a moderate positive learning effect for concept/knowledge maps (g = 0.58).
   - Constructing maps showed a larger effect (g = 0.72) than studying completed maps (g = 0.43).
   - Product implication: prioritize low-friction creation, editing, rearranging, and reflection—not just attractive viewing.
   - https://eric.ed.gov/?id=EJ1179084

2. **Krieglstein et al. (2022), “How the design and complexity of concept maps influence cognitive learning processes,” Educational Technology Research and Development.**
   - Studied spatial structure salience and map complexity.
   - Low-salience structure increased perceived disorientation; clear relationships and visible hierarchy help people understand where they are and how concepts connect.
   - Product implication: strengthen branch hierarchy, focus, folding/unfolding, readable spacing, and navigation for large maps. Avoid visual clutter.
   - https://link.springer.com/article/10.1007/s11423-022-10083-2

3. **MDN, Progressive Web Apps best practices.**
   - Recommends adapting to screen sizes, supporting keyboard/mouse/touch/stylus, providing an offline experience, and using semantic controls.
   - Product implication: protect the mobile canvas, maintain reliable touch/stylus interactions, and test offline/update behavior.
   - https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Best_practices

4. **MDN, Using Pointer Events.**
   - Pointer Events provide a unified interaction model for mouse, pen, and touch; pointer capture and correct gesture handling matter for drawing applications.
   - Product implication: validate drag, brush, eraser, lasso, and spline handles across pointer types, including multi-touch and cancellation.
   - https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events/Using_Pointer_Events

5. **Microsoft Edge PWA local storage guidance.**
   - IndexedDB is suited to larger structured data and binary assets; local storage is better for small key/value data.
   - Product implication: inspect current save architecture and avoid a risky migration unless measured map size or reliability requires it. Preserve export/backup.
   - https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/how-to/offline

## Research-to-product decisions

### Priority 1 — Clarity and navigation
- Keep the central idea and branch hierarchy visually obvious.
- Improve spacing and branch readability for dense maps.
- Make fold/unfold state easy to understand and reversible.
- Add or improve find/jump-to-idea navigation for large maps.
- Ensure focus/selection is visible without obscuring the canvas.

### Priority 2 — Reliable creation and editing
- Preserve the editable node/branch model; do not flatten maps into images.
- Keep manual branch shaping additive to automatic layout.
- Make undo/redo, save state, and backup/export dependable.
- Improve touch hit areas for spline handles and drawing controls.
- Test rich text round-tripping, line breaks, and old-map compatibility.

### Priority 3 — Creative expression without clutter
- Keep paint, doodles, pictures, stamps, and WordArt as independent editable objects.
- Make insertion, selection, movement, resizing, recolouring, rotation, and deletion discoverable.
- Keep advanced styling contextual instead of permanently filling the screen with controls.
- Avoid automatic decoration that competes with the content.

### Priority 4 — PWA quality
- Test installability, offline launch, service-worker update behavior, and local persistence.
- Verify layouts and hit targets on narrow Android screens and landscape.
- Check keyboard access and accessible names for controls.
- Confirm that browser zoom remains available.

## Current implementation status (based on source inspection and existing implementation notes)

Already present in the current working build:
- Multiple mind-map, tree, radial, concept-map, and other layout styles.
- Fold/unfold support for branches.
- Paint tools, eraser, lasso, shapes, stamps/picture assets, and editable drawing marks.
- WordArt and a reusable vector doodle library.
- Rich-text node editing and optional per-run formatting.
- Independent Bézier control handles for shaping branch curves.
- PWA manifest and service-worker offline caching.
- Existing local save and explicit file backup workflow.

Not yet verified end-to-end:
- Android touch and stylus behavior for every tool.
- Large-map performance and navigation.
- Save/reload compatibility with a representative collection of older maps.
- Offline install/update behavior across browsers.
- SVG/PNG export fidelity for all new rich-text and creative objects.

## Next implementation sequence

1. Run a focused source audit and browser/device test plan before changing core data structures.
2. Improve large-map navigation and visual hierarchy using existing fold/layout primitives.
3. Improve touch target sizing and interaction feedback for spline and drawing tools.
4. Test persistence, export, offline behavior, and legacy map compatibility.
5. Only then consider larger changes such as storage migration or more advanced brush simulation.

## Important limitations

This is a focused evidence review, not a claim that every possible mind-mapping study or commercial app has been exhaustively benchmarked. Research findings support design priorities; they do not prove that any one interface feature will improve every user's learning. No Android device test has been performed in this environment.
