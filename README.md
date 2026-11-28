# Japanese Architecture LoRA

## Overview

An experimental AI image-generation project exploring alternative architectural forms inspired by traditional Japanese architecture.

The project uses a LoRA-fine-tuned image-generation model to generate architectural designs based on six categories: Buddhist temples, castles, machiya, pagodas, samurai residences, and Shinto buildings.

## Objectives

- Explore alternative architectural forms inspired by traditional Japanese buildings.
- Examine how architectural features such as roof structures, proportions, materials, and decorative details can be varied.
- Investigate how a fine-tuned image-generation model combines recognizable architectural characteristics.
- Identify the limitations of AI-generated architectural designs.

## Methodology

The project involved collecting and organizing 543 architectural image entries, preparing the images for model training, fine-tuning an image-generation model using LoRA, and generating alternative architectural images using text prompts.

The generated images were examined through qualitative visual analysis, focusing on building proportions, roof structures, facade details, and combinations of architectural features.

## Tools and Technologies

- Python
- Stable Diffusion WebUI
- sd-scripts
- Low-Rank Adaptation (LoRA)
- AI image generation

## Results

The generated images retained recognizable features of traditional Japanese architecture while introducing variations in proportions, roof arrangements, and architectural details.

The experiment also demonstrated limitations in prompt adherence and the predictability of generated designs.

## Limitations

This project focuses on visual exploration rather than historical reconstruction or architectural engineering. The generated images have not been verified for structural feasibility or historical accuracy.

Some training configuration details were not preserved, which limits exact reproducibility.

## Project Status

Completed experimental research project. Further work could include more systematic dataset documentation, controlled image-generation experiments, and quantitative evaluation of the generated results.
## Selected Generated Images

### Buddhist Temple
![Buddhist temple](Buddhisttemple_generatedimage.png)
![Buddhist temple variation 2](Buddhisttemple_generatedimage2.png)
![Buddhist temple variation 3](Buddhisttemple_generatedimage3.png)

### Japanese Castle
![Japanese castle](castle_generatedimage.png)

### Machiya
![Machiya](machiya_generatedimage.png)

### Pagoda
![Pagoda](pagoda_generatedimage.png)

### Samurai Residence
![Samurai residence](samurairesidence_generatediamge.png)

### Shinto Shrine
![Shinto shrine](shintoshrine_generatedimage.png)
