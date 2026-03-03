---
name: lcars-frontend
description: >
  Use when building or modifying views that need LCARS (Star Trek computer
  interface) styling with Tailwind CSS. Triggers: LCARS theme, Star Trek UI,
  admin panel with LCARS, dark sci-fi interface, LCARS colors/elbows/bars,
  lcars-panel/lcars-table/lcars-btn classes. Works with Rails ERB, Phoenix
  HEEx/LiveView, React JSX, and Vue SFC.
---

# LCARS Frontend Styling

LCARS (Library Computer Access and Retrieval System) is the Star Trek computer interface. This skill provides a complete design system for building LCARS-themed interfaces using custom CSS scoped under `.lcars-admin` plus Tailwind for layout utilities. The CSS is framework-agnostic — implementation patterns vary by framework.

## Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--lcars-pale-canary` | `#ff9` | Hover states, emphasis |
| `--lcars-golden-tanoi` | `#fc6` | Headings, labels, active nav, top bar |
| `--lcars-neon-carrot` | `#f93` | Decorative caps |
| `--lcars-anakiwa` | `#9cf` | Links, primary buttons, stat labels |
| `--lcars-blue-bell` | `#99c` | Default nav, table headers, borders, sidebar, bottom bar |
| `--lcars-periwinkle` | `#ccf` | Body text, detail values, table cells |
| `--lcars-hopbush` | `#c69` | Decorative accents, blockquote borders |
| `--lcars-eggplant` | `#646` | Muted/empty states, subtle borders |
| `--lcars-lilac` | `#c9c` | Nav section headers |
| `--lcars-red-alert` | `#f44` | Danger, failures, error alerts |
| `--lcars-mars` | `#f84` | Secondary alert |
| `--lcars-bg` | `#000` | Page background |
| `--lcars-text` | `#ff9` | Default text |
| `--lcars-text-muted` | `#99c` | Muted text |
| `--lcars-heading` | `#fc6` | Heading color |

## Component Classes

### Layout
| Class | Purpose |
|-------|---------|
| `.lcars-frame` | Desktop grid frame (elbows + bars + sidebar + content). Use Tailwind `hidden md:grid` for responsive visibility |
| `.lcars-mobile-bar` | Sticky mobile top bar (golden-tanoi). Use `md:hidden` |
| `.lcars-mobile-sidebar` | Slide-in overlay sidebar. Add `.open` class to show |
| `.lcars-content` | Main scrollable content area |
| `.lcars-elbow` | Corner piece (combine with `-top-left` or `-bottom-left`) |
| `.lcars-sidebar-strip` | Vertical color strip left of nav |
| `.lcars-sidebar-nav` | Navigation container |
| `.lcars-bar-top` / `.lcars-bar-bottom` | Horizontal decorative bars |

### Components
| Class | Purpose | Replaces |
|-------|---------|----------|
| `.lcars-panel` | Dark translucent card | `bg-white rounded shadow p-6` |
| `.lcars-table` | Pill-header table | Any table with Tailwind color classes |
| `.lcars-btn` | Base pill button | Generic button styles |
| `.lcars-btn-primary` | Anakiwa button | `bg-blue-600 text-white` |
| `.lcars-btn-danger` | Red-alert button | `bg-red-600 text-white` |
| `.lcars-btn-secondary` | Golden-tanoi button | Secondary button styles |
| `.lcars-label` | Golden-tanoi form label | `font-medium text-gray-700` |
| `.lcars-input` | Dark input with blue-bell border | `border-gray-300 rounded-md` |
| `.lcars-link` | Anakiwa link | `text-blue-600 hover:underline` |
| `.lcars-stat` | Stat card container | `bg-gray-50 rounded` |
| `.lcars-stat-value` | Large golden-tanoi number | — |
| `.lcars-stat-label` | Small anakiwa label | — |
| `.lcars-detail-label` | Golden-tanoi dt/label | `text-gray-500 font-medium` |
| `.lcars-detail-value` | Periwinkle dd/value | `text-gray-900` |
| `.lcars-nav-section` | Lilac section header | — |
| `.lcars-nav-item` | Pill-shaped nav link | Sidebar link styles |
| `.lcars-badge` | Base status badge | — |
| `.lcars-badge-completed` | Anakiwa badge | — |
| `.lcars-badge-failed` | Red-alert badge | — |
| `.lcars-badge-pending` | Blue-bell badge | — |
| `.lcars-flash-notice` | Success flash | Alert/notice divs |
| `.lcars-flash-alert` | Error flash | Alert/error divs |
| `.lcars-section-title` | Golden-tanoi section heading | `text-lg font-bold` |
| `.lcars-prose` | Styled markdown content | Prose/typography classes |
| `.lcars-code` / `.lcars-pre` | Code inline/block | Code styling |
| `.lcars-muted` | Muted text | `text-gray-500` |
| `.lcars-instructions` | Instructional content block | — |

## Desktop Frame Structure

```
[elbow-top-left]──[page-title ══ BAR-TOP ══ decorative-caps]
│ sidebar-strip │ nav-pills │ scrollable content              │
[elbow-bot-left]──[══════ BAR-BOTTOM ═════ decorative-caps]
```

- Elbows: `border-radius` corners with `::after` pseudo-element cutouts
- Bars: horizontal strips with rounded end caps in accent colors
- Sidebar: vertical blue-bell strip + nav area with pill-shaped links
- Content: black background, scrollable, padded

## Mobile Pattern

```
[sticky golden-tanoi bar: hamburger + app-title]  ← always visible
[content area — body scrolls naturally]
[slide-in sidebar overlay when toggled]            ← fixed, transform-based
```

**Critical rule:** Content is rendered TWICE in the layout (once in desktop frame, once in mobile wrapper). Framework-specific responsive classes control visibility. Do NOT set `display` on `.lcars-frame` in CSS — it breaks responsive hiding.

## Framework Implementations

### Rails (ERB + Stimulus)

**Layout** (`app/views/layouts/admin.html.erb`):
```erb
<body class="lcars-admin" data-controller="sidebar">
  <%# Mobile %>
  <div class="lcars-mobile-bar md:hidden">
    <button data-action="sidebar#toggle" class="lcars-mobile-hamburger">☰</button>
    <%= link_to "APP NAME", root_path, class: "lcars-mobile-title" %>
  </div>
  <div data-sidebar-target="sidebar" class="lcars-mobile-sidebar md:hidden">
    <div data-action="click->sidebar#close" class="lcars-mobile-overlay"></div>
    <div class="lcars-mobile-sidebar-panel">
      <nav data-action="click->sidebar#close"><%= render "navigation" %></nav>
    </div>
  </div>

  <%# Desktop %>
  <div class="lcars-frame hidden md:grid">
    <div class="lcars-elbow lcars-elbow-top-left"></div>
    <div class="lcars-bar-top">
      <div class="lcars-bar-top-title"><%= content_for(:title) || "APP" %></div>
      <div class="lcars-bar-top-fill"></div>
      <div class="lcars-bar-top-cap" style="background: var(--lcars-neon-carrot)"></div>
      <div class="lcars-bar-top-cap" style="background: var(--lcars-anakiwa); width: 8rem; border-radius: 0 0 0 1rem"></div>
    </div>
    <div class="lcars-sidebar-strip"></div>
    <nav class="lcars-sidebar-nav"><%= render "navigation" %></nav>
    <div class="lcars-content"><%= yield %></div>
    <div class="lcars-elbow lcars-elbow-bottom-left"></div>
    <div class="lcars-bar-bottom">
      <div class="lcars-bar-bottom-fill"></div>
      <div class="lcars-bar-bottom-cap" style="background: var(--lcars-neon-carrot)"></div>
      <div class="lcars-bar-bottom-cap" style="background: var(--lcars-anakiwa); width: 8rem; border-radius: 1rem 0 0 0"></div>
    </div>
  </div>
  <div class="lcars-content md:hidden"><%= yield %></div>
</body>
```

**Sidebar controller** (`sidebar_controller.js`):
```js
import { Controller } from "@hotwired/stimulus"
export default class extends Controller {
  static targets = ["sidebar"]
  toggle() { this.sidebarTarget.classList.toggle("open") }
  close() { if (window.innerWidth < 768) this.sidebarTarget.classList.remove("open") }
}
```

**Navigation** — use `main_app.` prefix on route helpers for engine compatibility:
```erb
<%= link_to "Dashboard", main_app.admin_path, class: "lcars-nav-item #{request.path == main_app.admin_path ? 'active' : ''}" %>
```

**View** (index example):
```erb
<% content_for(:title) { "Projects - Admin" } %>
<div class="flex justify-end mb-6">
  <%= link_to "New Project", new_admin_project_path, class: "lcars-btn lcars-btn-primary" %>
</div>
<div class="lcars-panel">
  <table class="lcars-table">
    <thead><tr><th>Name</th><th>Status</th></tr></thead>
    <tbody>
      <% @projects.each do |p| %>
        <tr><td><%= p.name %></td><td><span class="lcars-badge lcars-badge-completed">Active</span></td></tr>
      <% end %>
    </tbody>
  </table>
</div>
```

### Phoenix (HEEx + LiveView)

**Layout** (`admin_live.html.heex` or `admin.html.heex`):
```heex
<body class="lcars-admin">
  <!-- Mobile -->
  <div class="lcars-mobile-bar md:hidden">
    <button phx-click={JS.toggle_class("open", to: "#mobile-sidebar")} class="lcars-mobile-hamburger">☰</button>
    <.link navigate={~p"/admin"} class="lcars-mobile-title">APP NAME</.link>
  </div>
  <div id="mobile-sidebar" class="lcars-mobile-sidebar md:hidden">
    <div phx-click={JS.remove_class("open", to: "#mobile-sidebar")} class="lcars-mobile-overlay"></div>
    <div class="lcars-mobile-sidebar-panel">
      <nav phx-click={JS.remove_class("open", to: "#mobile-sidebar")}>
        <%= render_slot(@navigation) %>
      </nav>
    </div>
  </div>

  <!-- Desktop -->
  <div class="lcars-frame hidden md:grid">
    <div class="lcars-elbow lcars-elbow-top-left"></div>
    <div class="lcars-bar-top">
      <div class="lcars-bar-top-title"><%= assigns[:page_title] || "APP" %></div>
      <div class="lcars-bar-top-fill"></div>
      <div class="lcars-bar-top-cap" style="background: var(--lcars-neon-carrot)"></div>
      <div class="lcars-bar-top-cap" style="background: var(--lcars-anakiwa); width: 8rem; border-radius: 0 0 0 1rem"></div>
    </div>
    <div class="lcars-sidebar-strip"></div>
    <nav class="lcars-sidebar-nav"><%= render_slot(@navigation) %></nav>
    <div class="lcars-content"><%= @inner_content %></div>
    <div class="lcars-elbow lcars-elbow-bottom-left"></div>
    <div class="lcars-bar-bottom">
      <div class="lcars-bar-bottom-fill"></div>
      <div class="lcars-bar-bottom-cap" style="background: var(--lcars-neon-carrot)"></div>
      <div class="lcars-bar-bottom-cap" style="background: var(--lcars-anakiwa); width: 8rem; border-radius: 1rem 0 0 0"></div>
    </div>
  </div>
  <div class="lcars-content md:hidden"><%= @inner_content %></div>
</body>
```

**Sidebar toggle** — use Phoenix `JS` commands (no separate JS controller needed):
```elixir
JS.toggle_class("open", to: "#mobile-sidebar")
JS.remove_class("open", to: "#mobile-sidebar")
```

**Navigation component**:
```heex
<.link navigate={~p"/admin"} class={"lcars-nav-item #{if @current_path == "/admin", do: "active"}"}>
  Dashboard
</.link>
<span class="lcars-nav-section">Resources</span>
<.link navigate={~p"/admin/users"} class={"lcars-nav-item #{if String.starts_with?(@current_path, "/admin/users"), do: "active"}"}>
  Users
</.link>
```

**View** (index example):
```heex
<div class="flex justify-end mb-6">
  <.link navigate={~p"/admin/projects/new"} class="lcars-btn lcars-btn-primary">New Project</.link>
</div>
<div class="lcars-panel">
  <table class="lcars-table">
    <thead><tr><th>Name</th><th>Status</th></tr></thead>
    <tbody>
      <tr :for={project <- @projects}>
        <td><%= project.name %></td>
        <td><span class="lcars-badge lcars-badge-completed">Active</span></td>
      </tr>
    </tbody>
  </table>
</div>
```

### React (JSX)

**Layout component**:
```jsx
function LcarsLayout({ title, navigation, children }) {
  const [sidebarOpen, setSidebarOpen] = useState(false);

  return (
    <div className="lcars-admin">
      {/* Mobile */}
      <div className="lcars-mobile-bar md:hidden">
        <button onClick={() => setSidebarOpen(!sidebarOpen)} className="lcars-mobile-hamburger">☰</button>
        <a href="/admin" className="lcars-mobile-title">APP NAME</a>
      </div>
      <div className={`lcars-mobile-sidebar md:hidden ${sidebarOpen ? 'open' : ''}`}>
        <div onClick={() => setSidebarOpen(false)} className="lcars-mobile-overlay" />
        <div className="lcars-mobile-sidebar-panel">
          <nav onClick={() => setSidebarOpen(false)}>{navigation}</nav>
        </div>
      </div>

      {/* Desktop */}
      <div className="lcars-frame hidden md:grid">
        <div className="lcars-elbow lcars-elbow-top-left" />
        <div className="lcars-bar-top">
          <div className="lcars-bar-top-title">{title}</div>
          <div className="lcars-bar-top-fill" />
          <div className="lcars-bar-top-cap" style={{ background: 'var(--lcars-neon-carrot)' }} />
          <div className="lcars-bar-top-cap" style={{ background: 'var(--lcars-anakiwa)', width: '8rem', borderRadius: '0 0 0 1rem' }} />
        </div>
        <div className="lcars-sidebar-strip" />
        <nav className="lcars-sidebar-nav">{navigation}</nav>
        <div className="lcars-content">{children}</div>
        <div className="lcars-elbow lcars-elbow-bottom-left" />
        <div className="lcars-bar-bottom">
          <div className="lcars-bar-bottom-fill" />
          <div className="lcars-bar-bottom-cap" style={{ background: 'var(--lcars-neon-carrot)' }} />
          <div className="lcars-bar-bottom-cap" style={{ background: 'var(--lcars-anakiwa)', width: '8rem', borderRadius: '1rem 0 0 0' }} />
        </div>
      </div>
      <div className="lcars-content md:hidden">{children}</div>
    </div>
  );
}
```

**Navigation component**:
```jsx
function LcarsNav({ currentPath }) {
  const navItem = (label, path) => (
    <a href={path} className={`lcars-nav-item ${currentPath.startsWith(path) ? 'active' : ''}`}>
      {label}
    </a>
  );
  return (
    <>
      {navItem('Dashboard', '/admin')}
      <span className="lcars-nav-section">Resources</span>
      {navItem('Projects', '/admin/projects')}
      {navItem('Users', '/admin/users')}
    </>
  );
}
```

### Vue (SFC)

**Layout component** (`LcarsLayout.vue`):
```vue
<template>
  <div class="lcars-admin">
    <!-- Mobile -->
    <div class="lcars-mobile-bar md:hidden">
      <button @click="sidebarOpen = !sidebarOpen" class="lcars-mobile-hamburger">☰</button>
      <router-link to="/admin" class="lcars-mobile-title">APP NAME</router-link>
    </div>
    <div :class="['lcars-mobile-sidebar', 'md:hidden', { open: sidebarOpen }]">
      <div @click="sidebarOpen = false" class="lcars-mobile-overlay" />
      <div class="lcars-mobile-sidebar-panel">
        <nav @click="sidebarOpen = false"><slot name="navigation" /></nav>
      </div>
    </div>

    <!-- Desktop -->
    <div class="lcars-frame hidden md:grid">
      <div class="lcars-elbow lcars-elbow-top-left" />
      <div class="lcars-bar-top">
        <div class="lcars-bar-top-title">{{ title }}</div>
        <div class="lcars-bar-top-fill" />
        <div class="lcars-bar-top-cap" style="background: var(--lcars-neon-carrot)" />
        <div class="lcars-bar-top-cap" style="background: var(--lcars-anakiwa); width: 8rem; border-radius: 0 0 0 1rem" />
      </div>
      <div class="lcars-sidebar-strip" />
      <nav class="lcars-sidebar-nav"><slot name="navigation" /></nav>
      <div class="lcars-content"><slot /></div>
      <div class="lcars-elbow lcars-elbow-bottom-left" />
      <div class="lcars-bar-bottom">
        <div class="lcars-bar-bottom-fill" />
        <div class="lcars-bar-bottom-cap" style="background: var(--lcars-neon-carrot)" />
        <div class="lcars-bar-bottom-cap" style="background: var(--lcars-anakiwa); width: 8rem; border-radius: 1rem 0 0 0" />
      </div>
    </div>
    <div class="lcars-content md:hidden"><slot /></div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
defineProps({ title: String });
const sidebarOpen = ref(false);
</script>
```

## CSS Setup

The full LCARS CSS file (`lcars-admin.css`) must be included in your project. It is pure CSS with no framework dependencies:

- **Rails**: Place in `app/assets/stylesheets/` — Propshaft/Sprockets auto-includes
- **Phoenix**: Place in `assets/css/` and import in `app.css`
- **React/Vue**: Import in your entry point (`import './lcars-admin.css'`)

The CSS is scoped under `.lcars-admin` — add this class to your `<body>` or root wrapper.

**Typography:** LCARS uses `"Arial Narrow", Arial, sans-serif`. The CSS sets this on `.lcars-admin`. Nav items, labels, and buttons are uppercase. Body content uses normal case.

## Design Customization

LCARS is a design *system*, not a single fixed look. Every Star Trek series adapts it differently. The skill provides boundaries (what makes it LCARS) and freedom (what you can change).

### Non-Negotiable (The LCARS Identity)

- **Black background** — always `#000` or near-black
- **Rounded corners everywhere** — pill shapes, elbows, no sharp 90-degree edges
- **Condensed uppercase type** — for nav, labels, buttons, headings
- **Pastel-on-dark palette** — light colors on dark backgrounds, never dark-on-white
- **Frame structure** — at least one elbow + bar combination visible on desktop
- **Pill-shaped nav items** — rounded-end navigation links

### Color Themes

Override CSS custom properties to change the entire mood. The default is Classic TNG (warm pastels). Alternate presets:

```css
/* Nemesis Blue — cool-shifted, used in Star Trek: Nemesis */
.lcars-admin.theme-nemesis {
  --lcars-pale-canary: #cef;
  --lcars-golden-tanoi: #9cf;
  --lcars-neon-carrot: #69c;
  --lcars-anakiwa: #ace;
  --lcars-blue-bell: #68a;
  --lcars-sidebar-color: #68a;
  --lcars-heading: #9cf;
  --lcars-text: #cef;
}

/* Lower Decks — warm orange, playful */
.lcars-admin.theme-lower-decks {
  --lcars-pale-canary: #fc9;
  --lcars-golden-tanoi: #f93;
  --lcars-neon-carrot: #f60;
  --lcars-anakiwa: #fc6;
  --lcars-blue-bell: #c96;
  --lcars-hopbush: #f69;
  --lcars-sidebar-color: #c96;
  --lcars-heading: #f93;
  --lcars-text: #fc9;
}

/* Picard — steely, desaturated, modern */
.lcars-admin.theme-picard {
  --lcars-pale-canary: #bbc;
  --lcars-golden-tanoi: #99a;
  --lcars-neon-carrot: #889;
  --lcars-anakiwa: #aab;
  --lcars-blue-bell: #778;
  --lcars-hopbush: #98a;
  --lcars-sidebar-color: #778;
  --lcars-heading: #99a;
  --lcars-text: #bbc;
}
```

Apply with `<body class="lcars-admin theme-nemesis">`. Create custom themes by overriding any subset of variables.

### Alert States

LCARS interfaces dramatically recolor during alerts. Override the key variables:

```css
/* Red Alert — override on body or a container */
.lcars-admin.red-alert {
  --lcars-golden-tanoi: #f44;
  --lcars-pale-canary: #f88;
  --lcars-anakiwa: #f66;
  --lcars-sidebar-color: #a00;
  --lcars-blue-bell: #a00;
}

/* Yellow Alert */
.lcars-admin.yellow-alert {
  --lcars-golden-tanoi: #fc0;
  --lcars-pale-canary: #fe6;
  --lcars-anakiwa: #fd3;
  --lcars-sidebar-color: #a80;
  --lcars-blue-bell: #a80;
}
```

Toggle alert classes dynamically via JS/Stimulus/LiveView to shift the entire UI.

### Department Colors

Assign sidebar or accent colors by department/function:

| Department | Accent Color | Hex |
|------------|-------------|-----|
| Command | Gold | `#fc6` |
| Science | Teal | `#6cc` |
| Engineering | Red-orange | `#f63` |
| Tactical | Orange | `#f93` |
| Medical | Blue | `#69f` |
| Operations | Pale canary | `#ff9` |

Use by overriding `--lcars-sidebar-color` or `--lcars-golden-tanoi` per section or page.

### Layout Variations

The default is a full frame (elbows on both corners + top/bottom bars). Variations:

- **L-frame** — remove bottom elbows/bar for a lighter feel. Just top elbow + top bar + sidebar
- **Sidebar-only** — no elbows or bars at all. Just the sidebar strip + nav pills next to content. Simplest layout
- **Right-anchored** — mirror the elbows to the right side (add `-top-right` / `-bottom-right` elbow classes)

To implement L-frame, simply remove the bottom row from the grid:
```html
<!-- Remove these three elements for L-frame -->
<!-- <div class="lcars-elbow lcars-elbow-bottom-left"></div> -->
<!-- <div class="lcars-bar-bottom">...</div> -->
```

### What You Can Freely Change

- Number and thickness of decorative bars and caps
- Cap colors (the small accent blocks at bar ends)
- Sidebar width and strip thickness
- Elbow corner radius size
- Number of decorative elements (more = busier TNG feel, fewer = modern Picard feel)
- Bar end-cap count and arrangement
- Content area padding and spacing
- Badge and button color assignments
- Table header color
- Animation presence (data cascade, blinkies) — add or omit as desired

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Setting `display: grid` on `.lcars-frame` in CSS | Let Tailwind `hidden md:grid` handle it — custom `display` overrides `hidden` |
| Adding `overflow: hidden` to mobile content | Let body scroll on mobile; only desktop frame needs `overflow: hidden` |
| Keeping duplicate headings when title is in top bar | Remove `<h2>`, title is shown in `.lcars-bar-top-title` |
| Mixing Tailwind color classes with LCARS classes | Remove all `bg-*`, `text-gray-*`, `border-gray-*` when using LCARS classes |
| Forgetting `!important` on third-party CSS overrides | Bulma/Bootstrap backgrounds need `!important` in LCARS overrides |
| Using framework route helpers in shared nav partials | Use framework-appropriate absolute paths or main app helper prefixes |
| Making all LCARS interfaces look identical | Use color themes, layout variations, and department colors to differentiate |
