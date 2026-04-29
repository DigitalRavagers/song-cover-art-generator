# Song Cover Art Generator

A BrowserOS skill for generating professional song cover art from lyrics, track information, or music generation prompts. Part of the Creative Grooves Inc workflow tools.

## Overview

This skill transforms raw song input into structured visual concepts and high-quality cover art images. It supports:

- **Lyrics analysis** - Extract metaphors, emotional arcs, and imagery
- **Track metadata** - BPM, genre, mood interpretation
- **Visual concept generation** - Structured creative direction
- **Modular asset generation** - Separate elements for Canva/Photoshop layering
- **Album branding consistency** - Maintain visual identity across multiple tracks

## File Structure

```
song-cover-art-generator/
├── SKILL.md                          # Main skill instructions
├── README.md                         # This file
└── references/
    ├── visual-language-library.md    # Color archetypes, typography, lighting guides
    ├── album-branding-system.md      # Multi-track release consistency
    └── prompt-engineering-guide.md   # Image generation prompt structure
```

## Workflow

1. **Parse & Extract** - Analyze lyrics/track info for core signals
2. **Generate Visual Concept** - Present concept to user for approval
3. **Build Prompt** - Construct 5-section image generation prompt
4. **Generate Cover** - Create 1:1 aspect ratio cover art (2048×2048px minimum)
5. **Deliver with Breakdown** - Map visual elements to conceptual meaning
6. **Optional: Modular Assets** - Generate separate elements for layering

## Usage in BrowserOS

Copy this skill folder to your BrowserOS skills directory:

```
~/.browseros/skills/custom/song-cover-art-generator/
```

The skill will automatically be available for use with the `SKILL.md` instructions.

## Reference Materials

- **Visual Language Library** - Color archetypes, typography styles, lighting treatments, symbolic elements
- **Album Branding System** - Brand tokens, consistency checklist, platform-specific adaptations
- **Prompt Engineering Guide** - 5-section prompt structure, genre-specific prompting, quality control

## Credits

Developed for Creative Grooves Inc / Digital Ravagers
Part of the BrowserOS skill ecosystem
