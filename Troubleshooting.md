# Troubleshooting

- Theme not listed: check the actual OBS theme root (Linux, Windows, macOS and portable/Flatpak layouts differ); verify the variant, base and ancestor files are present.
- Icons or patterns missing: retain the package directory structure and check for older duplicate theme IDs.
- Font not visible: install it through the OS font installer and restart OBS.
- Pattern not refreshed: restart or follow the documented native AutoReload setup. The Lua helper does not edit user.ini.
- A preview is not a screenshot of every native widget. Follow the compatibility guide for OBS versions and the credits for palette provenance.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/colorway/issues)

---

Documented against [public source 46e7159](https://github.com/myrqyry/colorway/tree/46e715980fd08484df29a9955e6e552e68c27714) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/colorway/blob/main/README.md).
