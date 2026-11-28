# Project Workflow

## 1. Research Approach

This project used an experimental approach combined with qualitative visual analysis to explore alternative architectural forms inspired by traditional Japanese architecture.

The generated images were treated as visual design experiments rather than historically accurate reconstructions.

## 2. Data Collection and Organization

A dataset of **543 Japanese architectural image entries** was collected and organized into six categories:

- Buddhist temples
- Castles
- Machiya
- Pagodas
- Samurai residences
- Shinto buildings

Where available, information about roof type, historical period, symmetry, materials, and decorative features was also recorded.

## 3. Image Preparation

The collected images were organized according to their architectural categories and resized using tools provided with `sd-scripts`.

This preparation was carried out before using the images for model training.

## 4. LoRA Fine-Tuning

A Low-Rank Adaptation (LoRA) approach was used to fine-tune an image-generation model with the collected Japanese architectural images.

The project was carried out locally on Windows using:

- Stable Diffusion WebUI
- sd-scripts

The purpose was to adapt the image-generation model to the visual characteristics represented in the architectural dataset.

**Reproducibility note:** The exact training configuration and certain LoRA parameters were not preserved. Therefore, the complete training process cannot be reproduced exactly from the available records.

## 5. Image Generation

After fine-tuning, the model was used to generate alternative architectural designs through text prompts.

Prompts were developed for all six architectural categories, describing features such as:

- Building proportions and massing
- Roof structures
- Materials
- Facade elements
- Decorative details

The documented generation setup used:

| Setting | Value |
|---|---|
| Interface | Stable Diffusion WebUI (txt2img) |
| Checkpoint | Protogen X34 Photorealistic |
| Resolution | 512 × 512 |
| Sampler | Euler a |
| Sampling steps | 20 |
| CFG scale | 12 |
| Batch size | 1 |
| Batch count | 4 |

These settings describe the documented generation setup and were not necessarily identical for every generated image.

## 6. Qualitative Visual Analysis

The generated images were examined using four main areas:

1. **Building proportions and massing:** Changes in overall size, width, height, layering, and arrangement.
2. **Roof structures:** Roof shape, curvature, layering, spacing, and relationship with the main building.
3. **Facade and material features:** Timber structures, wall treatments, latticework, stone foundations, windows, and entrances.
4. **Combinations of architectural features:** How characteristics associated with different architectural forms appeared together.

The generated outputs were compared with the characteristics described in the prompts to identify retained features, changes, and differences between intended and generated results.

## 7. Project Limitations

- Generated images are visual explorations, not historically verified reconstructions.
- Some generated designs did not fully follow their intended prompts.
- Structural feasibility and precise architectural measurements were not verified.
- Some original training information was not preserved, limiting exact reproducibility.

---

**Project focus:** Exploring alternative visual forms inspired by traditional Japanese architecture using a LoRA-fine-tuned image-generation model.
