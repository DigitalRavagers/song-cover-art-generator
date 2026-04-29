# Album Branding System

## Brand Token File Structure

Each album should maintain a `brand-tokens.md` file that defines the consistent visual language across all track covers.

### Required Token Categories

```yaml
album_name: "[Album Title]"
artist_name: "[Artist Name]"
release_year: "YYYY"

# COLOR SYSTEM
color_palette:
  primary: "#HEXCODE"      # Dominant color - appears in every cover
  secondary: "#HEXCODE"    # Supporting color - creates contrast
  accent: "#HEXCODE"       # Highlight color - draws attention
  neutral_dark: "#HEXCODE" # For shadows and depth
  neutral_light: "#HEXCODE" # For highlights and space

# TYPOGRAPHY SYSTEM
typography:
  title_font: "[Font Name]"
  title_style: "[Bold/Italic/Uppercase/etc]"
  title_placement: "[Position on cover]"
  artist_font: "[Font Name]"
  artist_style: "[Style treatment]"
  artist_placement: "[Position on cover]"

# COMPOSITION RULES
composition:
  subject_position: "[Center/Left/Right/Rule of thirds]"
  safe_margin: "[Percentage for text safe zone]"
  aspect_ratio: "1:1"      # Standard for most platforms

# SYMBOLIC LANGUAGE
symbol_library:
  - symbol: "[Name]"
    meaning: "[What it represents]"
    usage: "[How it's used across tracks]"
  # Add more symbols as needed

# MOOD PROGRESSION
mood_arc:
  track_1: "[Opening mood]"
  track_n: "[Closing mood]"
  # Define how visual mood shifts across album
```

## Consistency Checklist

For each new track cover in the album:

- [ ] Uses the defined color palette
- [ ] Maintains typography system
- [ ] Follows composition rules
- [ ] Incorporates at least one symbol from the library
- [ ] Fits the album's mood arc progression
- [ ] Includes artist name placement consistent with brand
- [ ] Maintains visual hierarchy (title > artist > subject > background)

## Multi-Track Release Strategy

### Phase 1: Core Identity
Create the brand token file and first single cover that establishes:
- Primary visual language
- Typography lockup
- Core symbolic elements
- Color harmony

### Phase 2: Variation Within System
Each subsequent track:
- Rotates primary subject matter
- Maintains background treatment consistency
- Varies symbolic elements while keeping style unified
- Adjusts color balance to match track mood within palette

### Phase 3: Collection Assembly
When all tracks are complete:
- Review all covers side-by-side
- Verify consistent cropping and alignment
- Confirm typography reads at thumbnail size
- Export all formats needed (streaming, social, print)

## Platform-Specific Adaptations

| Platform | Dimensions | Safe Zone | Notes |
|----------|-----------|-----------|-------|
| Spotify | 3000×3000px | Center 70% | Thumbnail visibility critical |
| Apple Music | 3000×3000px | Center 70% | Similar to Spotify |
| Bandcamp | 1400×1400px | Full image | Allows more artistic cropping |
| Vinyl LP | 3000×3000px | Full image | Higher resolution for print |
| Social Stories | 1080×1920px | Center 50% | Vertical crop needed |
