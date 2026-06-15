# AI Lifestyle Image Generation and Prompt Iteration (Production Workflow)

A production-style AI image generation workflow for e-commerce lifestyle imagery, focused on fast prompt iteration, quality evaluation, and consistency. Images are refined through multiple prompt versions to meet defined realism, composition, and catalog-ready standards.

## Tool Used

- **Google Gemini — Nano Banana Pro Model**

## Workflow Overview

Each scenario follows a consistent two-pass iteration cycle:

1. **Prompt v1** — an initial generation based on a general description of the desired lifestyle scene.
2. **Observed Issues** — evaluation of lighting, texture, composition, tonal contrast, and background distractions in the v1 output.
3. **Prompt v2 / Final Prompt** — a refined prompt addressing the observed issues with more specific direction (lighting behavior, texture emphasis, negative space, tonal separation, camera framing).
4. **Observed Improvements** — evaluation of the refined output against catalog-readiness standards.
5. **Prompt Log & Final Image** — a summary log capturing the goal, issue, adjustment, and final result for each scene.

## Scenarios

| # | Scenario | Category | Key Issues Addressed in v2 |
|---|----------|----------|------------------------------|
| 1 | Living Room Sofa | Home / Living Room (Premium E-Commerce) | Uneven lighting, flat fabric texture, distracting background elements, lack of negative space |
| 2 | Bedroom Linen | Bedroom / Linen Product | Flat lighting, overly smooth bedsheet texture, distracting wall art |
| 3 | Casual Wear | Apparel / Casual Wear | Poor tonal separation between t-shirt and background, unnatural lighting/shadows, distracting context elements |
| 4 | Studio Hoodie | Apparel / Studio-Lifestyle | Lack of depth/separation, similar hoodie-background tones, cluttered composition |
| 5 | Table Lamp | Home Decor Product | Tonal similarity between lamp and background, mild background distraction |

## Common Refinement Patterns

Across all five scenarios, the v1 → v2 iteration consistently applied the following corrections:

- **Lighting control** — shifting from generic "natural lighting" to specific direction such as soft, diffused, evenly distributed daylight with realistic shadows.
- **Texture emphasis** — explicitly calling out material properties (fabric, linen, cotton) to avoid overly smooth, artificial-looking surfaces.
- **Tonal separation** — ensuring the primary product's color contrasts with the background/wall to maintain visual focus.
- **Negative space and composition** — adding negative space and centering the composition for flexible e-commerce cropping.
- **Background simplification** — reducing or repositioning secondary elements (plants, side tables, wall art, decor) so they support rather than compete with the primary product.

## Repository Structure

```
.
├── README.md
├── AI_Lifestyle_Image_Generation_and_Prompt_Iteration.md   # Full prompt logs, v1/v2 comparisons, and final images
├── image.png        # Final image - Living Room Sofa (Prompt 1)
├── image 1.png      # Final image - Bedroom Linen (Prompt 2)
├── image 2.png      # Final image - Casual Wear (Prompt 3)
├── image 3.png      # Final image - Studio Hoodie (Prompt 4)
└── image 4.png      # Final image - Table Lamp (Prompt 5)
```

## Notes

- All final prompts emphasize: photo-realism, soft natural lighting with realistic shadows, material/texture accuracy, tonal contrast between product and background, negative space, and minimal/subdued background elements — forming a reusable template for future e-commerce lifestyle image prompts.
