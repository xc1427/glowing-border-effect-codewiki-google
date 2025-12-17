# Glowing Border Effect

A CSS-only animated glowing border that trails around an input field reproduced from codewiki.google.

## Key Techniques

| CSS Property | Purpose |
|--------------|---------|
| `::before` / `::after` | Create the glowing pseudo-elements |
| `offset-path: border-box` | Make the glow follow the container's shape |
| `offset-anchor` | Position the glow's origin point |
| `radial-gradient()` | Create the soft glow appearance |
| `filter: blur()` | Soften the gradient edges |
| `animation` + `offset-distance` | Animate position along the path |

## How It Works

```
┌─────────────────────────────────────┐
│  ::before / ::after pseudo-element  │
│  travels along offset-path          │
│       ──────►                       │
│  ┌─────────────────────────────┐    │
│  │     Input (z-index: 2)      │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

1. **Container** — `overflow: hidden` clips the glow, `border-radius` shapes the path
2. **Pseudo-elements** — Radial gradient blobs with blur, positioned via `offset-*`
3. **Animation** — `offset-distance: 0% → 100%` loops the glow around the border

## Usage

Open `glowing-border-effect.html` in a browser.

