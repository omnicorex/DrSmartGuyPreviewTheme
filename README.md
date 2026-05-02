# Dr. Smart Guy Monster — Markdown Monster Preview Theme

A dark, navy-based preview theme for [Markdown Monster](https://markdownmonster.west-wind.com/) inspired by the [Material Deep Ocean](https://material-theme.com/) palette. Features electric blue headings, orange accents, and the Questa type family.

## Preview

| Element | Treatment |
|---|---|
| Background | Deep navy `#0F111A` with subtle blue radial glow |
| Body text | `#A6ACCD` · Questa Sans · 20px |
| H1 | Electric blue `#82AAFF` · Questa Slab · underline |
| H2 | Cyan-blue `#89DDFF` · Questa Slab · underline |
| H3 | Teal `#80CBC4` · Questa Slab |
| H4 | Soft blue `#B2CCD6` · Questa Slab |
| H5 | Orange `#F78C6C` |
| Links | Orange `#F78C6C` → bright orange `#FFCB6B` on hover |
| Bold | Near-white `#E4E9FF` |
| Italic / em | Bright orange `#FFCB6B` |
| Inline code | Orange-tinted, orange text |
| Code blocks | Near-black `#080A12` · terminal-bright syntax colors |
| Blockquotes | Orange left border, warm dark background |
| List markers | Orange |
| Table headers | Electric blue text, blue-tinted background |

### Syntax highlight colors

| Token | Color |
|---|---|
| Keywords | Purple `#C792EA` (italic) |
| Strings | Green `#C3E88D` |
| Variables / attributes | Cyan `#89DDFF` |
| Types / class names | Yellow `#FFCB6B` |
| Numbers / built-ins | Orange `#F78C6C` |
| HTML tags | Red `#FF5370` |
| Comments | Muted `#4B526D` (italic) |
| Functions / subst | Electric blue `#82AAFF` |

## Install

1. Copy the `DrSmartGuyMonster` folder into your Markdown Monster preview themes directory:

   ```
   %AppData%\Markdown Monster\PreviewThemes\
   ```

   The final path should look like:

   ```
   %AppData%\Markdown Monster\PreviewThemes\DrSmartGuyMonster\Theme.css
   %AppData%\Markdown Monster\PreviewThemes\DrSmartGuyMonster\Theme.html
   %AppData%\Markdown Monster\PreviewThemes\DrSmartGuyMonster\fonts\
   ```

2. Restart Markdown Monster (or reload the preview).

3. Go to **View → Preview Themes** and select **Dr. Smart Guy Monster**.

## Files

```
DrSmartGuyMonster/
  ├── Theme.html              — preview page template (standard MM structure)
  ├── Theme.css               — all styling and @font-face declarations
  └── fonts/
      ├── Questa Sans/        — humanist sans-serif, used for body text
      │     QuestaSans-{weight}.otf
      └── Questa Slab/        — slab serif, used for headings
            QuestaSlab-{weight}.otf
```

## Color palette

All colors are defined as CSS custom properties at `:root`:

```css
/* Base surface */
--background:       #0F111A
--background-deep:  #080A12
--background-soft:  #1A1C27
--current-line:     #1F2438
--foreground:       #A6ACCD
--comment:          #4B526D

/* Electric blues — headings */
--blue-electric:    #82AAFF
--blue-cyan:        #89DDFF
--blue-teal:        #80CBC4
--blue-soft:        #B2CCD6

/* Orange accents */
--orange:           #F78C6C
--orange-bright:    #FFCB6B

/* Syntax */
--syn-purple:       #C792EA
--syn-green:        #C3E88D
--syn-red:          #FF5370
--syn-yellow:       #FFCB6B
```

## Typography

- **Body:** Questa Sans (Regular 400, Italic, Bold 700) with standard + discretionary ligatures and contextual alternates enabled (`liga`, `dlig`, `calt`)
- **Headings:** Questa Slab (weight 650) with ligatures, contextual alternates, and swashes (`liga`, `dlig`, `calt`, `swsh`)
- **Code:** Cascadia Code / Cascadia Mono / Consolas fallback chain

The Questa fonts are not bundled under an open license — supply your own copies in the `fonts/` directory. The theme falls back to Georgia (headings) and system-ui (body) if the fonts are absent.

## License

MIT — see [LICENSE](LICENSE)
