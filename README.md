# ai-comics

> **A comic book is a single document, not a collection of panels.**

## The Problem with Panel-by-Panel Generation

Current AI illustration workflows treat a comic as a set of independent images -- one generation call per panel. Each call has no persistent knowledge of the characters, world, or style established in previous panels. The result is the same failure mode seen in AI video: the hero on page 1 is a different visual object from the hero on page 50. Hair color shifts, proportions drift, costume details change. Consistency is treated as a manual correction problem, not a structural property of the system.

This is the wrong abstraction.

## The Magazine-as-Artifact Model

A comic book -- or any illustrated publication -- is better understood as a single document, an *artifact*, with global state that governs every panel. The artifact holds:

- **Characters** -- defined once as global entities with fixed visual identity: proportions, facial structure, palette, costume. Every panel references the same definition.
- **World** -- environments, locations, and props defined globally and rendered consistently across pages.
- **Style** -- a unified visual grammar applied as a global parameter, not assembled panel by panel.
- **Narrative structure** -- the sequence of pages and panels, with each panel mapped to a specific state of the world.

Consistency is then a document property, not a lucky accident.

## Comic as a Function

Formally, a comic is a function:

```
F(page, panel) → image
```

where the function `F` has access to the full global artifact -- characters, world, style -- and generates the image for a given panel position. No panel re-invents the characters. No panel re-derives the style. Both are inherited from the document.

## Style as a Render Parameter

Style is not baked into the document. It is a render parameter -- a global skin applied at output time. The same comic, rendered with Miyazaki's visual vocabulary, looks like a Studio Ghibli film. Rendered with the grammar of 1950s American comics, it becomes ink lines and halftone dots. The story is the same. The characters are the same objects. Only the rendering function changes.

This is fundamentally different from current workflows, where style and content are entangled in every panel. Separating structure from style means the same document can be re-rendered in any visual language without rebuilding the narrative.

## Global Entities: Characters, World, Style

The core principle is the separation of *what exists* from *how it is drawn*.

Characters are persistent objects with stable visual identity -- not prompts that are regenerated each time. A character's appearance is defined in the artifact as a named entity (embedding, reference images, descriptors). Every panel that contains that character references the entity; the generation model draws from it, not from a fresh prompt.

The same applies to world elements: a specific street, a specific room, a specific vehicle. These are defined once and referenced everywhere they appear.

## Tiled Rendering and Global Normalization

Generating a full comic requires decomposing the artifact into local tiles (individual panels), generating each independently, then applying a **global normalization pass** to unify visual properties across the publication: line weight, color palette, tone, contrast.

This is the same architecture as tiled rendering in large-scale image generation -- local synthesis with global coherence imposed in a second pass. The normalization step is not aesthetic finishing; it is structurally required. Without it, local variance accumulates into visible inconsistency across pages.

## Comparison to ai-film

The principle is identical to the artifact model proposed in [ai-film](https://github.com/foxtrot42mac/ai-film). The difference is dimensionality:

- **ai-film** operates on a temporal axis: `F(t) → frame`, where consistency must be maintained across time.
- **ai-comics** operates on a spatial axis: `F(page, panel) → image`, where consistency must be maintained across a 2D grid of panels.

Comics are a simpler proof-of-concept than video: there is no temporal interpolation, no motion, no audio sync. The consistency problem is purely visual and spatial. This makes comics the natural starting point for demonstrating the artifact model in practice.

## What Is Possible Today

A minimal pipeline for a short-form comic:

1. **Document** -- define characters, world, and panel sequence in a structured format.
2. **Style parameter** -- select or train a LoRA for the target visual style.
3. **Panel generation** -- generate each panel using the character definitions and world state as anchors.
4. **Global normalization** -- apply a unifying pass over all panels for color, line, and tone consistency.
5. **Assembly** -- compose panels into pages.

This pipeline does not require new model architectures. It requires treating the comic as a document, not a list of images.

## What This Is Not

This is a **conceptual framework**, not a working implementation. No code is provided. The purpose of this repository is to establish the artifact model for illustrated publications as a named, dated concept and to make the structural argument clear.

---

**Priority date:** 2026-06-19
**No patent claims are asserted.**
**Commercial use requires permission.** See [LICENSE](LICENSE).
