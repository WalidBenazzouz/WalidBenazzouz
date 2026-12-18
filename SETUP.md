# Deploying your animated profile README

1. Create or use the **public** repository `WalidBenazzouz/WalidBenazzouz` (the repository name must match your GitHub username).
2. Upload the contents of this folder **at the repository root** (not the containing folder).
3. Keep `.github/workflows/snake.yml` and enable GitHub Actions with permission to write repository contents.
4. In **Actions → Generate snake animation → Run workflow**, run it once. The workflow creates an `output` branch containing the contribution snake SVG.
5. Review every project and certification before publishing; public repo links are only included where already provided in the original README.

## Animation and rendering notes

- GitHub README markdown does **not** execute arbitrary JavaScript, CSS or HTML animation frameworks. This design uses animated SVG assets and an Actions-generated contribution animation.
- SVG animation may be reduced or frozen in some clients and when reduced-motion settings are enabled.
- External badge/stat services may be rate-limited or temporarily unavailable. The main content remains readable without them.
- The architecture diagram is conceptual and intentionally does not disclose private banking infrastructure.

## Palette

Ink `#0B1420` · Deep navy `#111B28` · Frost `#E7F1F4` · Muted cyan `#7DE0D8`.
