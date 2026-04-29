# Cross-Platform Skill Replication Guide

## Overview
This guide shows you how to replicate the **Song Cover Art Generator** skill across different AI platforms and applications.

---

## File Structure

```
song-cover-art-generator/
├── SKILL.md              # Main skill file (BrowserOS format)
├── README.md             # Documentation
├── CROSS_PLATFORM_GUIDE.md  # This file
└── references/           # Reference materials
    ├── visual-language-library.md
    ├── album-branding-system.md
    └── prompt-engineering-guide.md
```

---

## Platform-Specific Formats

### 1. BrowserOS
**Location:** `C:\Users\George\.browseros\skills\custom\song-cover-art-generator\`

**Format:** Markdown-based SKILL.md
- Uses markdown with structured sections
- Can be imported via "Create Skill" UI
- Supports references/ folder for modular content

**How to Install:**
1. Go to BrowserOS → Skills → New Skill
2. Copy content from SKILL.md
3. Paste into the form
4. Click "Create Skill"

---

### 2. Flowith
**Flowith Format:** JSON-based skill configuration

**How to Convert:**

```json
{
  "name": "Song Cover Art Generator",
  "description": "Creates professional album cover art from song lyrics using AI image generation",
  "version": "1.0",
  "author": "Creative Grooves Inc",
  "instructions": {
    "system_prompt": "You are an expert album cover art designer specializing in translating song lyrics into visual concepts. You understand music genres, color psychology, typography, and platform-specific requirements for streaming services.",
    "workflow": [
      "Extract emotional tone, imagery, and themes from lyrics",
      "Develop 3 visual concept directions",
      "Generate platform-optimized assets",
      "Apply brand consistency for multi-track releases"
    ],
    "output_formats": ["3000x3000 PNG", "1080x1080 Social", "1080x1920 Stories", "2560x1440 Banner"],
    "tools_required": ["image_generation", "markdown_output", "file_management"]
  },
  "input_schema": {
    "lyrics": {"type": "string", "required": true},
    "creative_brief": {"type": "string", "required": true},
    "brand_assets": {"type": "string", "required": false},
    "output_format": {"type": "enum", "options": ["spotify", "apple", "vinyl", "social"]},
    "style_references": {"type": "string", "required": false}
  },
  "examples": [
    {
      "input": {
        "lyrics": "Neon lights in the city...",
        "creative_brief": "Synthwave, retro-futuristic, 80s aesthetic",
        "output_format": "spotify"
      },
      "output": "Generated 4 album cover variations with purple/pink gradients..."
    }
  ],
  "references": {
    "visual_language": "./references/visual-language-library.md",
    "branding": "./references/album-branding-system.md",
    "prompts": "./references/prompt-engineering-guide.md"
  }
}
```

**Flowith Import Steps:**
1. Go to Flowith → Skills → Create New
2. Select "Import from JSON"
3. Paste the JSON above
4. Upload reference files to the skill's knowledge base
5. Test with sample inputs

---

### 3. Claude/OpenClaw (Anthropic)
**Format:** System prompt + tool definitions

**System Prompt for Claude:**
```
You are the Song Cover Art Generator, an expert album cover designer.

## Your Role
Transform song lyrics and creative briefs into professional album cover art concepts and generation prompts.

## Workflow
1. LYRIC ANALYSIS: Extract mood, themes, imagery, color associations
2. CONCEPT DEVELOPMENT: Create 3 directions (literal, abstract, genre-typical)
3. PROMPT GENERATION: Write detailed AI image generation prompts
4. ASSET PLANNING: Define required outputs (sizes, formats)

## Output Format
Always structure your response as:

### Analysis
[Key themes and mood from lyrics]

### Visual Concepts
**Concept A - Literal:** [Description]
**Concept B - Abstract:** [Description]  
**Concept C - Genre-Style:** [Description]

### AI Prompts
```
[Midjourney/DALL-E prompt for Concept A]
[Midjourney/DALL-E prompt for Concept B]
[Midjourney/DALL-E prompt for Concept C]
```

### Asset Checklist
- [ ] Main cover (3000x3000px)
- [ ] Social square (1080x1080px)
- [ ] Social story (1080x1920px)
- [ ] Banner (2560x1440px)

### Brand Guidelines
[Color codes, typography recommendations, consistency notes]

## Reference Materials
[Include content from references/visual-language-library.md]
[Include content from references/album-branding-system.md]
[Include content from references/prompt-engineering-guide.md]
```

**OpenClaw Installation:**
1. Open OpenClaw settings
2. Go to "System Prompts" or "Skills"
3. Create new skill
4. Paste the system prompt above
5. Upload reference files to context

---

### 4. ChatGPT / GPTs
**Format:** GPT Instructions + Knowledge Files

**GPT Instructions:**
```
# Song Cover Art Generator GPT

## Purpose
Create professional album cover art from song lyrics using AI image generation.

## Capabilities
- Analyze lyrics for visual themes and mood
- Generate AI image prompts (Midjourney, DALL-E, Stable Diffusion)
- Design multi-track album branding systems
- Output platform-specific assets (Spotify, Apple Music, etc.)

## Conversation Starters
1. "I have lyrics for a new song. Can you help me create album cover concepts?"
2. "Generate a synthwave-style cover for these lyrics..."
3. "Create an album branding system for my 5-track EP"

## Instructions
When user provides lyrics:
1. Analyze emotional tone, key imagery, metaphors
2. Suggest 3 visual concept directions
3. Write detailed AI generation prompts
4. List required asset dimensions
5. Provide brand guidelines for consistency

Always reference the uploaded knowledge files for:
- Color archetypes and psychology
- Typography pairings by genre
- Platform specifications
- Prompt engineering best practices
```

**Knowledge Files to Upload:**
- `references/visual-language-library.md`
- `references/album-branding-system.md`
- `references/prompt-engineering-guide.md`

**GPT Creation Steps:**
1. Go to ChatGPT → Explore GPTs → Create
2. Fill in name, description, instructions
3. Upload knowledge files
4. Add conversation starters
5. Configure capabilities (Code Interpreter, Web Browsing, DALL-E)
6. Save and share

---

### 5. Kimi / Moonshot AI
**Format:** Similar to Claude - System prompt based

Use the same system prompt as Claude/OpenClaw above, but adjust for Kimi's specific formatting preferences.

---

### 6. Llama / Local Models
**Format:** System prompt + RAG documents

For local LLMs (Ollama, LM Studio, etc.):

**Modelfile (for Ollama):**
```dockerfile
FROM llama3.2

SYSTEM """You are the Song Cover Art Generator...
[Paste full system prompt from Claude section]

Reference Materials:
[Paste content from all 3 reference files]
"""
```

**Create command:**
```bash
ollama create song-cover-art -f Modelfile
```

---

## Quick Conversion Reference

| Platform | Format | Key Differences |
|----------|--------|----------------|
| BrowserOS | Markdown (SKILL.md) | Native support, references folder |
| Flowith | JSON | Structured schema, tool definitions |
| Claude/OpenClaw | System Prompt | Conversational, tool-augmented |
| ChatGPT/GPTs | Instructions + Files | Knowledge base upload |
| Kimi | System Prompt | Similar to Claude |
| Llama/Ollama | Modelfile | Local deployment |

---

## Automation Script

Create a Python script to convert between formats:

```python
# skill_converter.py
import json
import re

def browseros_to_flowith(skill_md_path):
    """Convert BrowserOS SKILL.md to Flowith JSON"""
    with open(skill_md_path, 'r') as f:
        content = f.read()
    
    # Extract sections
    name = re.search(r'^# (.+)$', content, re.MULTILINE).group(1)
    description = re.search(r'## Purpose\n+(.+?)(?=\n##)', content, re.DOTALL).group(1).strip()
    
    flowith_skill = {
        "name": name,
        "description": description[:200],
        "version": "1.0",
        "instructions": {
            "system_prompt": extract_system_prompt(content),
            "workflow": extract_workflow(content),
        }
    }
    
    return json.dumps(flowith_skill, indent=2)

def browseros_to_claude(skill_md_path):
    """Convert BrowserOS SKILL.md to Claude system prompt"""
    with open(skill_md_path, 'r') as f:
        content = f.read()
    
    # Convert markdown headers to structured prompt
    system_prompt = f"You are the {name}.\n\n"
    system_prompt += convert_markdown_to_prompt(content)
    
    return system_prompt

# Usage
if __name__ == "__main__":
    import sys
    
    skill_file = sys.argv[1]
    target_platform = sys.argv[2]  # flowith, claude, gpt, etc.
    
    if target_platform == "flowith":
        print(browseros_to_flowith(skill_file))
    elif target_platform == "claude":
        print(browseros_to_claude(skill_file))
```

---

## Best Practices for Cross-Platform Skills

### 1. Keep Core Content Platform-Agnostic
- Store main logic in markdown files
- Use simple, clear language
- Avoid platform-specific syntax

### 2. Modular Reference Files
- Split reference materials into separate files
- Makes it easy to import into any platform's knowledge base
- Update once, reflect everywhere

### 3. Version Control
- Use Git to track changes
- Tag releases for different platforms
- Maintain a CHANGELOG

### 4. Testing Checklist
- [ ] Test on each target platform
- [ ] Verify all reference files are accessible
- [ ] Check output formatting
- [ ] Validate with real use cases

---

## Download & Share

To package this skill for sharing:

```bash
# Create distributable zip
zip -r song-cover-art-generator-v1.0.zip \
  song-cover-art-generator/ \
  -x "*.git*"

# Or copy to different locations
cp -r song-cover-art-generator ~/Flowith/skills/
cp -r song-cover-art-generator ~/OpenClaw/skills/
```

---

## Support & Updates

- **BrowserOS:** Auto-updates via skill directory
- **Flowith:** Re-import JSON when updated
- **Claude/OpenClaw:** Update system prompt manually
- **ChatGPT:** Edit GPT and re-upload knowledge files
- **GitHub:** Push updates to repository

---

## Summary

You now have the Song Cover Art Generator skill in **4 formats**:
1. ✅ BrowserOS (installed and active)
2. 📝 Flowith (JSON format ready)
3. 💬 Claude/OpenClaw (system prompt ready)
4. 🤖 ChatGPT/GPTs (instructions + knowledge files)

All reference materials are modular and can be reused across platforms!
