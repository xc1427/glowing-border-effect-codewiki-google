## Cursor Cloud specific instructions

This is a static HTML/CSS-only project with zero dependencies. There is no build system, no package manager dependencies, no backend, and no automated tests or linting configured.

### Running the application

Serve the project root with any static HTTP server and open `glowing-border-effect.html`:

```
python3 -m http.server 8080
# then open http://localhost:8080/glowing-border-effect.html
```

### Notes

- The `package.json` exists only for metadata (`name`/`description`); it has no `scripts`, `dependencies`, or `devDependencies`.
- The only external resource is a Google Fonts stylesheet loaded via CDN. The page works without it (falls back to system sans-serif).
- No lint, test, or build commands exist. Changes can be verified visually in a browser.
