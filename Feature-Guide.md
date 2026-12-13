# Feature guide

### Build a theme collection
In **Export → Build collection ZIP**, select palettes across families and searches. Choose Standard, Neumorphic, or Neumorphic · Perceptual; optionally include matching icons. The ZIP includes the selected variants and required ancestors/shared assets, rather than a separate copy of every dependency.

### Use palette-matched icons
Chromatic icons ZIP creates a selectable style for the chosen palette, preserving glyphs on ambiguous surfaces where contrast cannot be safely assigned. Standalone theme icons and Aftermarket's supported runtime plugin-icon tinting are different routes. Installing a Colorway package alone cannot replace arbitrary plugin-owned icons.

### Change background patterns
The optional companion Colorway Pattern Manager Lua script is added via OBS **Tools → Scripts**. Choose and Apply a pattern; Restore original restores the saved SVG. The companion preview HTML is a preview-only custom browser dock, not an active-theme selector. Native theme reloading depends on OBS's AutoReload setting; otherwise restart OBS after changes.

### Share palette colors
Export a Chatterino/Chatterino7 JSON and install it in that client's Themes directory. It reproduces palette colors, not OBS widget shapes. Alternatively export Browser Source palette CSS and use its variables in your own overlay styles. The CSS export preserves transparency and does not automatically recolor arbitrary third-party widgets.

## Detailed references

- [README](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/README.md)
- [INSTALL](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/docs/INSTALL.md)
- [OBS THEME COMPATIBILITY](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/docs/OBS_THEME_COMPATIBILITY.md)
- [THEME COLLECTIONS](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/docs/THEME_COLLECTIONS.md)
- [NEUMORPHIC](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/docs/NEUMORPHIC.md)
- [SOFT TOUCH](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/docs/SOFT_TOUCH.md)
- [PLUGIN ICONS](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/docs/PLUGIN_ICONS.md)
- [THEME CREDITS](https://github.com/myrqyry/colorway/blob/46e715980fd08484df29a9955e6e552e68c27714/docs/THEME_CREDITS.md)

---

Documented against [public source 46e7159](https://github.com/myrqyry/colorway/tree/46e715980fd08484df29a9955e6e552e68c27714) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/colorway/blob/main/README.md).
