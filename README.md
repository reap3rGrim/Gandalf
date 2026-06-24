# Gandalf

> Visual boilerplate generator for APIs. Just create a layout and get the boilerplate code. No setup, no signup, no docs required.

![Status](https://img.shields.io/badge/status-MVP-brightgreen)
![License](https://img.shields.io/badge/license-GPL%203.0-blue)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

**[🔗 Live Demo](https://reap3rgrim.github.io/gandalf)** · **[🐛 Report Bug](https://github.com/reap3rgrim/gandalf/issues)** · **[💡 Request Feature](https://github.com/reap3rgrim/gandalf/issues)**

---

## What is this?

A single HTML file that lets you visually design API endpoints and generates boilerplate code instantly.

**The problem:** Setting up API projects always involves heavy tooling, reading docs, configuring ORMs, and writing the same CRUD boilerplate over and over. Existing tools are overkill for simple projects — you just want working code, fast.

**The solution:** A visual flowchart where you connect a DB, map out GET/POST/PUT/DELETE endpoints, and copy the generated code. All in under 30 seconds. No authentication, no platform lock-in, no learning curve.

---

## Features

- 🗄️ **DB Connection** — Paste your PostgreSQL connection string and go
- 🎨 **Visual Canvas** — Drag-and-drop nodes for each endpoint, connected by chains
- 🔄 **Method Switching** — Click the method badge to toggle between GET, POST, PUT, DELETE
- 📋 **Instant Code Copy** — Hover on `<>` to preview boilerplate, click to copy to clipboard
- 🌐 **Multi-Language** — JavaScript, Python, Go, TypeScript (more coming)
- ➕ **Quick Add** — Add endpoints from the bottom bar or the `+` button on nodes
- ❌ **One-Click Remove** — Delete endpoints with a single click
- 🎯 **Zero Dependencies** — One HTML file, works offline, no `npm install`
- 🌙 **Dark Mode** — Linear-inspired dark theme, easy on the eyes

---

## Quick Start

```bash
git clone https://github.com/YOURUSER/api-flow-builder.git
cd api-flow-builder
open index.html
```

Or just use the [live version](https://reap3rgrim.github.io/gandalf) — no installation needed.

## How It Works

1. Paste your DB connection string in the bottom bar (e.g., `postgres://user:pass@host:5432/db`)
2. Add API endpoints using the `+` button on nodes or in the bottom bar
3. Switch HTTP methods by clicking the GET/POST/PUT/DELETE badge on each node
4. Preview the code by hovering over the `<>` icon
5. Copy the boilerplate by clicking the `<>` icon
6. Paste into your project — clean, ready-to-use code
7. Select your language from the bottom bar dropdown (JavaScript, Python, Go, TypeScript)

The canvas auto-organizes: endpoints stack vertically for small projects, and switch to a grid layout when you add more.

| Tool                       | Problem                                                                   |
| -------------------------- | ------------------------------------------------------------------------- |
| Supabase / Hasura / Strapi | Overkill for simple projects. Docker, config files, auth, learning curve. |
| Writing raw routes         | Repetitive boilerplate. Same CRUD code, different table names.            |
| AI code generators         | No visual overview. Hard to see your entire API surface at a glance.      |

## Tech Stack

- **Vanilla HTML, CSS, and JavaScript** — no frameworks, no React, no Vue, no build tools
- **No servers** — everything runs client-side
- **Template literals** for code generation
- **SVG** for connector lines
- **CSS Grid dot pattern** for the canvas background

That's it. One file. Open it and go.

---

## Roadmap

- [ ] Custom endpoint path editing (double-click to rename)
- [ ] Export all endpoints as a single project folder
- [ ] Schema introspection from live DB (auto-detect tables)
- [ ] MongoDB / MySQL support
- [ ] Query parameter and request body configuration
- [ ] Authentication header templates
- [ ] Light mode theme
- [ ] More languages: Rust, Kotlin, Swift, Ruby, PHP, C#
- [ ] Undo/redo support
- [ ] Keyboard shortcuts
- [ ] Export as OpenAPI spec

---

## Contributing

Pull requests are welcome! This is an early-stage MVP — there's plenty of low-hanging fruit.

**Some good first issues:**

- Adding a new language template
- Improving the code generation output
- Adding endpoint path editing
- Building an export feature
- Writing tests

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Check the [issues page](https://github.com/YOURUSER/api-flow-builder/issues) for open tasks.

---

## License

This project is licensed under **GPL 3.0** — free for open source use.

---
