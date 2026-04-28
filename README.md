# Dracula Preview Theme for Markdown Monster

A preview theme for [Markdown Monster](https://markdownmonster.west-wind.com/) based on the [Dracula color palette](https://draculatheme.com/).

## Preview

| Element | Color |
|---|---|
| Background | `#282a36` |
| Foreground | `#f8f8f2` |
| H1 | Pink `#ff79c6` |
| H2 | Purple `#bd93f9` |
| H3 | Cyan `#8be9fd` |
| H4 | Green `#50fa7b` |
| Links | Cyan → Green on hover |
| Inline code | Pink tint |
| Code blocks | `#1e2029` with syntax highlighting |
| Blockquotes | Purple left border |

Syntax highlighting uses the bundled **vs2015** highlight.js theme, with Dracula colors mapped over the token classes.

## Install

1. Copy the `Dracula` folder into your Markdown Monster preview themes directory:

   ```
   %AppData%\Markdown Monster\PreviewThemes\
   ```

   So the final path is:

   ```
   %AppData%\Markdown Monster\PreviewThemes\Dracula\Theme.css
   %AppData%\Markdown Monster\PreviewThemes\Dracula\Theme.html
   ```

2. Restart Markdown Monster (or it may pick it up immediately).

3. Go to **View → Preview Themes** and select **Dracula**.

## Files

```
Dracula/
  ├── Theme.html   — preview page template (standard MM structure)
  └── Theme.css    — all styling, built on Dracula CSS custom properties
```

## Color palette

All colors are defined as CSS custom properties at `:root` so they're easy to tweak:

```css
--background:      #282a36
--background-deep: #1e2029
--background-soft: #343746
--current-line:    #44475a
--foreground:      #f8f8f2
--comment:         #6272a4
--cyan:            #8be9fd
--green:           #50fa7b
--orange:          #ffb86c
--pink:            #ff79c6
--purple:          #bd93f9
--red:             #ff5555
--yellow:          #f1fa8c
```

## License

MIT
