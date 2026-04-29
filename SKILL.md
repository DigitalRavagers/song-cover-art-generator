# Song Cover Art Generator

This skill transforms raw song input — lyrics, track descriptions, BPM/mood/genre notes, or music generation prompts — into a structured visual concept, then into a high-quality cover art image. It also supports modular asset generation for Canva layering and album-consistent branding.

## Workflow Overview

```
INPUT (lyrics / track info / music prompt)
    ↓
STEP 1: Parse & Extract Core Signals
    ↓
STEP 2: Generate the Visual Concept (present to user for confirmation)
    ↓
STEP 3: Build the Image Generation Prompt
    ↓
STEP 4: Generate the Cover Art
    ↓
STEP 5: Deliver with Concept Breakdown Table
    ↓
STEP 6 (optional): Generate Separate Modular Assets
```

## Step 1: Parse & Extract Core Signals from Input

When the user provides any of the following, extract these signals:

| Input Type | What to Extract |
| --- | --- |
| **Lyrics** | Recurring metaphors, emotional arc, key imagery, narrative POV, tension/resolution |
| **Track description / concept** | Core theme, psychological or emotional intent, setting, characters, message |
| **BPM / Genre / Mood** | Energy level (BPM), genre visual conventions, emotional register |
| **Music generation prompt** | Instrumentation, atmosphere, sonic texture — translate to visual equivalents |

**Key extraction questions:**

- What is the core emotional or psychological tension in this track?
- What is the journey or arc? (e.g., darkness → light, isolation → connection, chaos → control)
- Is there a central character, persona, or archetype?
- What environment or world does this track inhabit?
- What colors, textures, and lighting does the sound evoke?

## Step 2: Generate the Visual Concept

After extracting signals, synthesize a **Visual Concept** and present it to the user before generating any image. This is the critical translation layer — abstract themes become concrete visual decisions.

**Format the concept as:**

```
VISUAL CONCEPT: [Song Title] by [Artist]

Core Narrative: [1-2 sentences describing the visual story]

Central Subject: [Who or what is the focal point]
Environment: [The world/setting the subject inhabits]
Color Palette: [Primary and accent colors with emotional rationale]
Lighting: [Type and direction of light and what it represents]
Key Symbolic Elements: [List of visual metaphors and what they represent]
Typography: [Style and treatment for title and artist name]
Mood: [The overall emotional register of the image]
```

Ask the user: *"Does this concept align with your vision, or would you like to adjust anything before I generate the image?"*

If the user approves or makes adjustments, proceed to Step 3.

## Step 3: Build the Image Generation Prompt

Construct the prompt using this 5-section structure. Read the reference file for the full metaphor library, color archetypes, and typography guide: `/home/ubuntu/skills/song-cover-art-generator/references/visual-language-library.md`

**Prompt Structure:**

```
[A. TYPOGRAPHY]
Professional music album cover art. Song title '[TITLE]' displayed [PLACEMENT] in [TYPOGRAPHY STYLE], [COLOR TREATMENT]. Artist name '[ARTIST]' displayed [PLACEMENT] in [TYPOGRAPHY STYLE], [COLOR TREATMENT].

[B. CENTRAL SUBJECT]
Center composition: [SUBJECT DESCRIPTION — posture, clothing, expression, what they embody]. [IMMEDIATE PLATFORM OR ENVIRONMENT].

[C. SYMBOLIC ELEMENTS]
[SECONDARY VISUAL ELEMENTS — what they are, where they are, what they do in the composition].

[D. ENVIRONMENT]
Below: [LOWER ENVIRONMENT]. Above: [UPPER ENVIRONMENT].

[E. COLOR + TECHNICAL SPECS]
Color palette: [COLOR 1] and [COLOR 2] at the bottom transitioning through [COLOR 3] to [COLOR 4] at the top. High contrast, dramatic cinematic lighting, ultra-detailed, photorealistic with painterly textures, 4K resolution, sharp edges, perfectly aligned composition, no blur, no pixelation.
```

## Step 4: Generate the Cover Art

Use the `generate_image` tool.

**Always use:**

- `aspect_ratio`: `1:1` (unless user specifies otherwise)
- `path`: `/home/ubuntu/[song_title_slug]_cover.png`
- Resolution will be 2048×2048px minimum

## Step 5: Deliver with Concept Breakdown Table

Always deliver the image with a breakdown table that maps each visual element back to its conceptual meaning. This closes the loop between the input and the output.

**Delivery format:**

1. Present the image
1. Provide the breakdown table (Visual Element → Conceptual Meaning)
1. State specs: Resolution, Format, Aspect Ratio
1. Offer refinement options: color grade, typography, element removal, alternate composition

## Step 6 (Optional): Modular Asset Generation

When the user wants to use the cover art in Canva or build a layered design system, generate assets as **separate transparent PNG files** so they can be layered independently.

### When to activate this step:

- User says they want to use the image in Canva
- User asks to separate specific elements (e.g., "I want just the title text", "give me the character without the background")
- User is releasing multiple tracks on the same album and needs consistent assets

### Standard Asset Set

Generate each asset separately using `generate_image` with a **transparent background** where applicable:

| Asset | Description | Transparent BG |
| --- | --- | --- |
| `_bg.png` | Background environment only (no subject, no text) | No |
| `_subject.png` | Central character/subject only | Yes |
| `_title_text.png` | Song title typography only | Yes |
| `_artist_text.png` | Artist name typography only | Yes |
| `_symbol_[name].png` | Individual symbolic element (e.g., halo, unicorn, chains) | Yes |
| `_full_cover.png` | Complete assembled cover (reference) | No |

### Album Consistency System

When the user is releasing multiple tracks on the same album, maintain a **Brand Token File** for the album. Read the album branding reference for the full system: `/home/ubuntu/skills/song-cover-art-generator/references/album-branding-system.md`

**Core principle:** Every track cover shares the same palette, typography treatment, and symbolic language. Only the central subject and narrative elements change per track.

## Refinement Loop

After delivery, if the user requests changes:

- **Color/mood change** → Rebuild prompt Section E and regenerate
- **Typography change** → Rebuild prompt Section A and regenerate (or generate `_title_text.png` separately)
- **Element addition/removal** → Adjust Section C and regenerate
- **Full alternate composition** → Return to Step 2 and revise the Visual Concept first
