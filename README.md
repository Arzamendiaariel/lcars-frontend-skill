# LCARS Frontend Skill

A [Claude Code skill](https://code.claude.com/docs/en/skills) for building Star Trek LCARS-themed interfaces with Tailwind CSS.

![LCARS Admin Dashboard](https://raw.githubusercontent.com/Arzamendiaariel/lcars-frontend-skill/main/screenshots/desktop.png)

## What is LCARS?

LCARS (Library Computer Access and Retrieval System) is the iconic computer interface from Star Trek. This skill provides a complete design system with colors, components, and layout patterns to build LCARS-themed admin panels and dashboards.

## What's Included

- **`SKILL.md`** — Claude Code skill with complete design reference: color palette, 30+ component classes, layout patterns, common mistakes, and framework-specific implementations
- **`lcars-admin.css`** — Production-ready CSS file (~900 lines) with all LCARS components scoped under `.lcars-admin`

## Frameworks Covered

| Framework | Sidebar Toggle | Template Syntax |
|-----------|---------------|-----------------|
| **Rails** (ERB) | Stimulus controller | `<%= yield %>` |
| **Phoenix** (HEEx/LiveView) | `Phoenix.LiveView.JS` | `<%= @inner_content %>` |
| **React** (JSX) | `useState` | `{children}` |
| **Vue** (SFC) | `ref()` | `<slot />` |

## Install as Claude Code Skill

```bash
# Copy to your skills directory
mkdir -p ~/.claude/skills/lcars-frontend
cp SKILL.md ~/.claude/skills/lcars-frontend/

# Copy the CSS to your project
cp lcars-admin.css your-project/path-to-stylesheets/
```

## Quick Start

1. Add `lcars-admin.css` to your project
2. Add `class="lcars-admin"` to your `<body>` tag
3. Use LCARS component classes in your views:

```html
<div class="lcars-panel">
  <table class="lcars-table">
    <thead><tr><th>Name</th><th>Status</th></tr></thead>
    <tbody>
      <tr>
        <td>USS Enterprise</td>
        <td><span class="lcars-badge lcars-badge-completed">Active</span></td>
      </tr>
    </tbody>
  </table>
</div>
```

## Color Palette

| Color | Hex | CSS Variable |
|-------|-----|-------------|
| Pale Canary | `#ff9` | `--lcars-pale-canary` |
| Golden Tanoi | `#fc6` | `--lcars-golden-tanoi` |
| Neon Carrot | `#f93` | `--lcars-neon-carrot` |
| Anakiwa | `#9cf` | `--lcars-anakiwa` |
| Blue Bell | `#99c` | `--lcars-blue-bell` |
| Periwinkle | `#ccf` | `--lcars-periwinkle` |
| Hopbush | `#c69` | `--lcars-hopbush` |
| Eggplant | `#646` | `--lcars-eggplant` |
| Lilac | `#c9c` | `--lcars-lilac` |
| Red Alert | `#f44` | `--lcars-red-alert` |

## License

MIT
