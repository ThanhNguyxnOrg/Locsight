# 📋 Changelog

All notable changes to **Locsight** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.2.0] — 2026-10-08

### 🌋 Codebase Observatory & Refactoring Decision System: v2.2.0

This release elevates Locsight from a static metrics counter into a comprehensive **Codebase Observatory & Refactoring Decision System**, introducing 2D Refactoring Hotspot analysis ($Complexity \times Churn$ matrix), multi-mode dynamic Graph Heatmaps, and one-click architectural exports (SVG, 2x Retina PNG, and Mermaid.js diagram copy).

#### 🔥 Refactoring Hotspots Matrix (Hotspots Tab)
- **2D Risk Scatter Matrix**: Correlates file cyclomatic complexity with git commit churn ($Score = Complexity \times \ln(Commits + 1)$) on an interactive Recharts scatter plot with quadrant reference medians.
- **Four-Quadrant Classification**: Automatically categorizes every repository file into one of four actionable tiers:
  - `Hotspot - Refactor Priority #1` (Critical red): High complexity, high churn — primary sources of regression bugs.
  - `Complex Legacy - Monitor` (Orange): High complexity, low churn — stable legacy modules to handle with care.
  - `Active & Clean` (Green): Low complexity, high churn — healthy codebase components undergoing active feature work.
  - `Stable & Simple` (Muted gray): Low complexity, low churn — reliable foundations.
- **Interactive Quadrant Filter Chips**: Filter files dynamically by quadrant state with instant counters and color-coded status badges.
- **Top 25 Refactoring Targets Table**: Ranked action table showing file path, complexity count, commit churn, exact hotspot score, and quadrant classification badge.
- **Git History Guard**: Informative fallback notification for non-git directories explaining how to enable churn tracking.

#### 🕸️ Graph Heatmap Overlay & Thermal Visualization (Graph Tab)
- **Multi-Mode Heatmap Toggle**: Switch node color representations seamlessly between:
  - `Default`: Language-based aesthetic styling.
  - `Complexity`: Continuous gradient from low to critical cyclomatic complexity.
  - `Churn`: Thermal scale indicating commit frequency and editing volatility.
  - `Hotspot`: Combined risk thermal score highlighting architectural trouble zones.
- **Full Hierarchy & Cluster Compatibility**: Heatmap colors applied across both Hierarchical card borders/accents and Cluster radial nodes.
- **Visual Thermal Legend**: Bottom-docked color scale indicator providing immediate visual grounding for active heatmap modes.

#### 📸 Architectural Visual Export & Mermaid Sharing (Graph Tab)
- **One-Click SVG Vector Export**: Download high-fidelity SVG graphics directly from the live graph canvas for publication in technical whitepapers and documentation.
- **2x Retina PNG Export**: High-resolution raster export rendered on an off-screen canvas with theme background preservation.
- **Mermaid.js Flowchart Clipboard Shortcut**: One-click "Mermaid" button that serializes all visible dependency edges into Markdown-ready Mermaid syntax with instant visual copy feedback (`Copied!`).

#### ⚡ Navigation & UI Polish
- **Dedicated Sidebar Navigation Tab**: Added new **Hotspots** navigation item with Flame icon and keyboard shortcut (`Ctrl/Cmd + 6`).
- **Shortcut Rebalancing**: Shifted subsequent tabs to accommodate Hotspots (`Health`: `7`, `Insights`: `8`, `Git`: `9`, `Export`: `0`).
- **Version Alignment**: Updated active version stamps to `v2.2.0` across application shell, welcome banner, and project metadata.

---

## [2.1.0] — 2026-06-09

### 🚀 Living Architecture & C4 Model Visualization: v2.1.0

This release introduces the **Living Architecture Engine (v2.1.0)**, porting advanced modular dependency metrics, structure validation, and C4 Model analysis capabilities from ArchPulse. It also features a fully interactive Graph layout toggle, collapsible metadata sidepanels, full-width circular dependency logs, and normalized Windows-to-Unix paths in all exports.

#### 🕸️ Living Architecture Engine & C4 Model (Graph Tab)
- **C4 Model Architecture Levels**: Added a premium-styled view mode selector for C4 hierarchy levels:
  - `System`: View the codebase as a single monolithic block.
  - `Container`: View grouped items at the root directory level.
  - `Component`: View grouped items at the immediate parent folder level.
  - `File`: View the detailed fine-grained structure at the file level.
- **Hierarchical Layout Algorithm**: Implemented a Bellman-Ford topological layout engine that calculates dependency levels and automatically stacks files vertically from parent callers to child helpers, centering rows and wrapping nodes dynamically when a layer has more than 5 nodes.
- **Card-Style Graph Nodes**: Replaced simple circles with rich rectangular Card nodes in Hierarchical mode. Cards feature dynamic directory-based HSL colored borders, SVG file/folder icons, and subtext detailing `Language` and `Lines of Code (LOC)`.
- **Cubic Bezier Connection Paths**: Configured smooth S-curve edges connecting the bottom of caller nodes directly to the top of dependency nodes.
- **Layout Style Toggle Control**: Added a segmented control toolbar to switch between `HIERARCHICAL` (top-down dependency hierarchy) and `CLUSTER` (force-directed radial view) layouts.
- **Interactive Blast Radius & Navigation**: Highlights transitive upstream and downstream dependencies recursively on node click with BFS, fading unrelated nodes, while calculating the Blast Radius project impact percentage. Includes direct clicking from side lists to jump and center focus onto target nodes.
- **Expanded Zoom & View Reset**: Nosedived minimum zoom levels to `0.05` for massive codebase overviews and raised maximum zoom levels to `5.0`. Added a new Reset View button (compass icon) to immediately reset scale and translation vectors to defaults.
- **Collapsible Detail Panel**: Equipped the selected file info card with Collapse/Expand (`Minimize2`/`Maximize2`) actions to shrink the panel into a compact bar, alongside a Close (`X`) action to clear selection.

#### 🫀 Codebase Health & Dependency Loops (Health Tab)
- **Full-Width Circular Dependency Log**: Redesigned the Circular Dependency Warning section in the Health tab from a split side-by-side format into a unified vertical stack (`flex-col`), giving cycle path logs 100% viewport width.
- **Refined Cycle Path View**: Set log monospace text size to `11px`, added borders between cycle lines, and split path elements cleanly using cross-platform slash regexes.

#### 📁 Normalized Exports & Asset Icons
- **Unix Path Normalization**: Normalized all exported paths to Unix slashes `/` during Mermaid, Draw.io, and Structurizr exports, resolving key lookup issues in Bellman-Ford layering and correcting overlapping boxes or infinite connector lines in Diagrams.net.
- **Config Asset Classification**: Mapped the `"config"` subcategory to the `Boxes` icon in the Assets tab, properly representing Unity `.prefab`, `.unity`, Godot `.tscn`, `.import`, and Unreal `.uproject` files.

---

## [2.0.0] — 2026-06-09

### 🚀 Asset Intelligence Engine & Customization: v2.0.0

This major release introduces the **Asset Intelligence Engine (v2.0.0)**, expanding Locsight's codebase analysis to non-code assets (multimedia, 3D/game engines, CAD drawing files, documents, fonts, archives, and databases). It also integrates Game Engines and CAD tools into the Locsight Tech Stack detection system, adds GDScript support, modularizes the unit test suite, and adds **Dashboard & Export View Toggles** to customize report visualization.

#### 🎨 Dashboard & Export Customization
- **Dashboard View Toggles**: Added a premium-styled Toolbar to turn on/off specific report sections (*Code Analysis*, *Multimedia*, *Game & 3D*, *CAD Drawings*, and *Documents*).
- **Global Settings Synchronization**: Embedded visibility settings inside the global application context, syncing switches between Dashboard View Toolbar and Export Dialog Checkboxes.
- **LocalStorage Persistence**: Auto-saves customize state to local storage, keeping user choices persistent across reloads.
- **Dedicated Asset Panels**: Renders clean, standalone statistic cards on the Dashboard representing file counts, size summaries, and hints for each enabled category.
- **Dynamic Stats Recalculation**: Recalculates all high-level dashboard metrics (`LINES OF CODE`, `FILES`, `LANGUAGES`), complexity indices, COCOMO estimation parameters, and code duplicates in real-time according to filter states.
- **Synchronized Report Export**: Recalculates metrics, filters asset reports, and filters duplicate groups dynamically at the backend when downloading HTML, MD, CSV, or JSON reports, ensuring a 100% match with the dashboard.

#### 📦 Asset Intelligence Engine
- **Non-code Asset Discovery**: Scans, lists, and classifies all non-code assets in parallel using Rayon.
- **Deep Metadata Parsing**: Automatically parses PNG and JPEG byte headers to extract image dimensions.
- **Dependency Relations & Graph**: Identifies references between assets (e.g. textures in Godot `.tscn` scenes or AutoCAD DXF Xrefs) to build an interactive relations tree.
- **Orphan Asset Scan**: Detects unused/unreferenced files in the codebase (excluding assets cross-referenced by other assets).
- **Optimization Suggestions**: Detects oversized images (>5MB) and uncompressed audio (>10MB WAV) and provides size savings estimations.

#### ⚙️ Game Engine & CAD Tech Stack Detections
- **Unity**: Detected via `ProjectSettings/ProjectVersion.txt` at the project root.
- **Godot**: Detected via `project.godot` at the project root.
- **Unreal Engine**: Detected via any `.uproject` file found at the project root.
- **CAD Drawings**: Detected via `.dwg`, `.dxf`, `.step`, `.stp`, `.iges`, or `.igs` files found at the project root.
- **Blender**: Detected via `.blend` files found at the project root.
- **Icon Mappings**: Configured dedicated icons for game engines and design tools on the dashboard.

#### 📁 GDScript Support
- **Godot Scripting**: Added support for `.gd` (GDScript) files in the language registry with line/comment counting.

#### 🧪 Test Separation & Automated README
- **Separated Test Suite**: Split the monolithic asset test into dedicated files: `asset_multimedia_tests.rs`, `asset_game_tests.rs`, `asset_cad_tests.rs`, `asset_other_tests.rs`, and `techstack_game_cad_tests.rs`.
- **Dynamic README stats**: Implemented automatic placeholders in `README.md` that are dynamically updated with the exact language count (currently 547) during compilation.
- **Export Test Cases**: Added automated unit tests `export_tests.rs` to verify dynamic calculations when exporting reports (full options, exclude code, and exclude multimedia scenarios).

#### 🔄 Update Checker
- **Check for Updates Settings**: Integrated a client-side update checker in Settings that queries the public GitHub Releases API for the latest version and redirects the user to download the update.

---

## [1.2.0] — 2026-06-09

### 🚀 500+ Languages, 1000+ Tech Stack & Data-Driven Architecture: v1.2.0

This release brings a complete backend architecture overhaul, shifting from hardcoded compile-time structures to a modern data-driven registry driven by TOML configurations and compile-time code generation. In addition, we expanded language support to over 500 languages, integrated recognition for over 1000 tech stack elements, and introduced a professional test suite with automated validation scripts.

#### ⚙️ Data-Driven Architecture & Codegen
- **TOML Registry**: Migrated language and tech stack mappings to `languages.toml` and `techstack.toml` inside the Rust backend, making definitions fully declarative and easy to extend.
- **Compile-Time Codegen**: Implemented a Rust `build.rs` script that parses TOML data at compile time and generates static structures in `$OUT_DIR/languages_gen.rs` and `$OUT_DIR/techstack_gen.rs`, achieving zero runtime overhead.

#### 📁 500+ Languages & Conflict Resolutions
- **500+ Language Definitions**: Expanded language database using Tokei and scc as references, supporting over 500 programming languages, markup languages, smart contracts, data configurations, and esoteric systems.
- **Enhanced Heuristics**: Added content-based conflict resolution and shebang detection for additional file extensions (including `.pro`, `.fs`, `.mod`, `.pp`, `.inc`, `.r`, etc.).

#### 🔍 1000+ Tech Stack recognition
- **1000+ Ecosystem Mappings**: Expanded dependencies and file-based detectors to support over 1000 libraries, frameworks, tools, and platforms across JavaScript/TypeScript, Python, Rust, Go, Java/Kotlin/Scala, PHP, Ruby, .NET, Swift/iOS, Dart/Flutter, Elixir, and new systems like Zig, Nim, OCaml, and Clojure.
- **File-based Detectors**: Extends detection rules to popular DevOps tools, environment configs, package lockfiles, and testing frameworks.

#### 🧪 Professional Test Suite & CI Validation
- **Integration Tests**: Added a complete Rust integration test suite in `tests/scanner_tests.rs` asserting minimum counts, duplicate extensions verification, shebang matching, conflict resolutions, and tech stack detection.
- **Registry Validator**: Developed a Node-based CLI validation script `scripts/validate-languages.cjs` to automatically verify schema syntax and registry constraints in CI/CD pipelines.

---

## [1.1.0] — 2026-06-09

### 🚀 Issue Reporter, 160+ Languages, 220+ Tech Stack Detections & Ignore Configurations: v1.1.0

This release marks a massive upgrade to **Locsight**, bringing a dedicated GitHub Issue Reporter, expanding scanner capabilities with support for over 160 languages (including smart contracts, scientific computation, and functional languages), integrating over 220 tech stack libraries/frameworks, enabling pre-scan ignore rule configurations with glob matching, and resolving CI/CD release pipeline artifacts.

#### 🐛 Issue Reporter (UI)
- **Sidebar Integration**: Added a prominent, style-curated `Bug` icon button in the sidebar above the version tag, featuring custom micro-animation hover scales and subtle orange highlights.
- **One-click URL Launcher**: Clicking the reporter uses the Tauri v2 `opener` plugin to open a pre-filled GitHub issue window (`https://github.com/ThanhNguyxnOrg/Locsight/issues/new`) in the user's default browser.

#### 📁 Ignore Rules & Folder Picker (Pre-scan configuration)
- **Pre-scan Ignore Configuration**: When selecting a new folder or clicking recent projects, users are prompted with a scan configuration screen to configure ignore rules rather than scanning immediately.
- **Import from `.gitignore`**: Added a one-click button to import and append rules from the directory's `.gitignore` file into the editor.
- **Exclusion Glob Matching**: Replaced substring checking in directory walker with proper Rust `globset` matching supporting recursive wildcards (`**`), single wildcards (`*`), and negation patterns (`!`).
- **Enhanced Gutter Editor**: Added a scroll-synced line-number gutter and quick presets (`node_modules/`, `dist/`, `build/`, `*.log`, `.env*`, `coverage/`) in the Settings tab.

#### ⚙️ Language Engine Expansion (160+ Languages)
- **28+ New Configurations**: Extends scanner's language support to data/scientific (R, SAS, Stata, SPSS, Fortran 2008), smart contracts (Vyper, Cairo, Move), functional/proofs (F*, Lean, Isabelle), templates/markup (Mustache, Mermaid), query/config (SPARQL, Cypher, HOCON, CSV), and more (Pike, Pawn, Expect, Godot GDShaderinc) – total of 160+ supported languages.
- **Intelligent Octave Heuristics**: Added deep conflict heuristics resolving `.m` files, distinguishing between Objective-C, MATLAB, and GNU Octave based on specific keywords (e.g. `pkg load`, `#{`).
- **Conflict Heuristics for Extension Clashes**: Added heuristics to intelligently resolve extension conflicts for `.m` (Objective-C vs MATLAB vs Octave), `.v` (Verilog vs V vs Coq), and `.cl` (Common Lisp vs OpenCL).
- **Additional Shebang Resolvers**: Support for shebang interpreters for `Rscript`, `expect`, and `pike`.

#### 🔍 Extended Tech Stack Detection (220+ Mappings)
- **AI/ML Ecosystem**: Integrated detection for HuggingFace Transformers, OpenAI, LangChain, LlamaIndex, Anthropic, Keras, XGBoost, LightGBM, MLflow, and Weights & Biases.
- **Frontend & Backend Mappings**: Detects Qwik, Remix, Gatsby, Eleventy, htmx, Alpine.js, Lit, Stencil, Hono, Elysia, AdonisJS, Sails, and LoopBack.
- **Database & Testing**: Detects Drizzle ORM, Knex, MikroORM, Objection.js, Bookshelf.js, pg, mysql2, mongodb, Mocha, Chai, Ava, Tap, Supertest, MSW, Storybook, and Testing Library.
- **Mobile & Monorepo**: Detects NativeScript, Microsoft MAUI (parsing `.csproj`), Kotlin Multiplatform (parsing `.gradle`), and Monorepo frameworks (Rush, Bazel, Pants, Moon).
- **Environment & Infra**: Added file-based detectors for Bun (`bun.lockb`), Deno (`deno.json`), Heroku (`Procfile`), Vercel (`vercel.json`), Netlify (`netlify.toml`), Fly.io (`fly.toml`), Render (`render.yaml`), Railway (`railway.json`), Taskfile (`Taskfile.yml`), Justfile (`justfile`), Make (`Makefile`), EditorConfig (`.editorconfig`), Pre-commit (`.pre-commit-config.yaml`), Husky (`.husky`), Caddy (`Caddyfile`), Traefik (`traefik.yml`), Envoy (`envoy.yaml`), and HAProxy (`haproxy.cfg`).
- **8 New Ecosystem Package Parsers**: Built new parsers for Java Maven (`pom.xml`), Java Gradle (`build.gradle`), Ruby (`Gemfile`), .NET (`*.csproj`), Swift Package (`Package.swift`), Dart/Flutter (`pubspec.yaml`), Elixir (`mix.exs`), and Python Poetry (`pyproject.toml`).
- **CI/CD & DevOps Detection**: Added automatic discovery for GitLab CI, Jenkins, CircleCI, Azure Pipelines, Terraform, Kubernetes, Nginx, Turborepo, Nx, Lerna, and pnpm workspaces.

#### 🎨 User Experience (UX Polish)
- **Dynamic Tooltips**: Keybinding tooltips dynamically adapt to the client Operating System (displaying `⌘` for macOS and `Ctrl+` for Windows/Linux).
- **Global Keybindings**: Added handlers for screen switching tabs (`Ctrl/Cmd + 1` through `8`) and folder picking (`Ctrl/Cmd + Shift + O`).
- **Folder Confirmation Dialog**: Guard rail alert added to prevent accidental data loss when switching active folders.
- **Welcome App Logo**: Replaced the square CSS-simulated shape with the actual `/logo.png` image on the welcome screen.

#### 📦 Artifact Packaging & Tauri Build
- **Clean Output Filenames (Version-Free Installer)**: Automatically strips version strings from build output installers (e.g. `Locsight_x64-setup.exe` instead of `Locsight_1.1.0_x64-setup.exe`), enabling persistent download paths.
- **Tauri Wrapper Proxy**: Implemented a Node-based wrapper script for `tauri build` that intercept and executes renaming processes both locally and on CI/CD GitHub Actions workflow.
- **CI Environment Resiliency**: Optimized `tauri-wrapper.cjs` to detect CI environments (`process.env.CI`) and skip renaming during automated workflows, ensuring GitHub Actions Release runner (`tauri-action`) successfully publishes Linux/Windows/macOS artifacts.

---

## [1.0.0] — 2026-06-08

### 🎉 Initial Production Release: v1.0.0

This release marks the initial stable launch of **Locsight** (formerly Codebase Analyzer), a next-generation local code visualization, metrics calculation, and structural discovery application built on a highly optimized Rust engine and modern React frontend.

#### ⚙️ Core Architecture & Engine
- **High-Performance Rust Scanner**: Fully parallelized directory walker utilizing `rayon` for work-stealing thread scheduling and `ignore` for glob-pattern `.gitignore` matching. Scans over 10,000 source files per second under local environments.
- **Tauri v2 Security Sandbox**: Designed around the least-privilege security architecture of Tauri v2, explicitly configuring scoping mechanisms for directory operations and native system dialog accesses.
- **Dynamic Platform Titlebars**: Custom user-interface window frame elements detecting platform type on startup:
  - **macOS**: Left-aligned traffic lights (Red/Yellow/Green) with reactive micro-icon visibility.
  - **Windows**: Right-aligned, edge-to-edge sharp controls mapping Windows 11 Fluent design behaviors (red-out hover states).
  - **Linux**: Clean, circular GTK-inspired title controls matching Gnome desktop metrics.

#### ✨ Features
- 📊 **Metric Dashboard**:
  - Raw Lines of Code (LOC) counter separating comments, code, and blanks.
  - Interactive file percentage distribution charts.
  - COCOMO II effort and cost estimation models based on project type parameters.
- 📁 **File Explorer & Treemap**:
  - Responsive directory hierarchy renderer displaying metrics at each node level.
  - Custom React squarified Treemap visualization using D3-hierarchy layout algorithm.
- 🕸️ **Dependency Graph**:
  - High-performance Canvas-rendered force-directed graph modeling file imports and modular coupling.
  - Implements real-time canvas pan, zoom, custom node searching, and isolation filters.
- 🫀 **Health Inspector & Secrets Scan**:
  - Structural analysis assessing code comment ratios, complexity grading, and documentation metrics.
  - Active regex-pattern and entropy-based Secrets Scanner detecting API Keys, private keys, database connections, and credentials, automatically masking sensitive contents.
  - Built-in annotations parser capturing `TODO`, `FIXME`, `HACK`, `BUG`, and `DEPRECATED` tags.
- 🔥 **Git Hotspots**:
  - Churn and complexity coordinate maps identifying high-churn risk areas.
  - Local commit and contributor metadata parsed directly from git histories.
- 📄 **Export Center**:
  - HTML, Markdown, JSON, and CSV report generator for standard compliance and audits.

#### 🚀 Release & Action Pipeline
- **Auto-build Matrix**: Structured Github Actions workflow building binaries across 6 compiler targets:
  - `x86_64-pc-windows-msvc` (Windows x64)
  - `aarch64-pc-windows-msvc` (Windows ARM64)
  - `x86_64-apple-darwin` (macOS Intel)
  - `aarch64-apple-darwin` (macOS Apple Silicon)
  - `x86_64-unknown-linux-gnu` (Linux DEB/AppImage x64)
  - `aarch64-unknown-linux-gnu` (Linux DEB/AppImage ARM64)
- **Automatic Changelog Extraction**: Automatically compiles release notes from `CHANGELOG.md` upon pushing `release: v*` tags.

## [2.2.1] - 2026-11-10

### Bug Fixes and Performance

- publish Locsight assets as ThanhNguyxnAgent ([fed698f](https://github.com/ThanhNguyxnOrg/Locsight/commit/fed698f564c712261e5550a377acfc7b377d27fa))

## [2.2.2] - 2026-11-10

### Bug Fixes and Performance

- scope shared Agent token to Locsight ([372597f](https://github.com/ThanhNguyxnOrg/Locsight/commit/372597f5d726f8e4c63532c6c8d71cd2c89d637d))

## [2.2.3] - 2026-11-21

### Bug Fixes and Performance

- stage release assets from the selected Tauri target (#107) ([5db8d9d](https://github.com/ThanhNguyxnOrg/Locsight/commit/5db8d9d08ff4c8e149797dd90c7dcdd85d87ee09))

## [2.2.4] - 2026-12-06

### Other changes

- deps(npm): bump @tauri-apps/cli (#109) ([f3c8d54](https://github.com/ThanhNguyxnOrg/Locsight/commit/f3c8d5492ee2e7c46e203c8a31ce77ff4b4735b7))
- deps(npm): bump lucide-react (#110) ([66690f5](https://github.com/ThanhNguyxnOrg/Locsight/commit/66690f58bf3d6b59f21fea2b2597944ea8a5dab3))
- ci: reserve installer packaging for releases (#108) ([97bc6a0](https://github.com/ThanhNguyxnOrg/Locsight/commit/97bc6a0fcef840f80868226df04c67b66af73658))
- deps(cargo): bump the analysis-engine group in /src-tauri with 2 updates (#113) ([f895309](https://github.com/ThanhNguyxnOrg/Locsight/commit/f8953096d5d7ca13f9a6e32216777c1dd64ac1c0))
- deps(npm): bump vite from 8.3.8 to 8.4.0 in the dev-tooling group (#114) ([0a2dde2](https://github.com/ThanhNguyxnOrg/Locsight/commit/0a2dde2d61d165855748d467aa8fd2712624fe33))
- deps(cargo): bump the rust-minor-patch group across 1 directory with 2 updates (#116) ([cd603ea](https://github.com/ThanhNguyxnOrg/Locsight/commit/cd603ea2e6fbec68539774073548c9b2e5f61597))
- deps(npm): bump the npm-minor-patch group with 2 updates (#115) ([d43b7da](https://github.com/ThanhNguyxnOrg/Locsight/commit/d43b7daac956802b179f7b1927ab9e9ef6483b3d))
- deps(npm): bump recharts (#112) ([6e646a2](https://github.com/ThanhNguyxnOrg/Locsight/commit/6e646a2698b11e5b51405fa3331a1bdb4fa32330))
- deps(npm): bump @types/react (#111) ([405a3b0](https://github.com/ThanhNguyxnOrg/Locsight/commit/405a3b0a280cdae5bccaecde655ab50ca9f5c937))
- deps(cargo): bump cookie from 0.18.1 to 0.18.3 in /src-tauri (#117) ([d8d6b3b](https://github.com/ThanhNguyxnOrg/Locsight/commit/d8d6b3b88c9d600bea3b4b2b98a1b77ab46b20c7))
- Patch vulnerable Rust dependencies ([1034282](https://github.com/ThanhNguyxnOrg/Locsight/commit/103428277c447b81409824a19a33373ad90578e4))
- deps(cargo): bump sha2 in /src-tauri in the analysis-engine group (#120) ([e766450](https://github.com/ThanhNguyxnOrg/Locsight/commit/e7664508a28f2c56cb058ab02bafd710a33bbee6))
- deps(npm): bump recharts (#119) ([7f875ee](https://github.com/ThanhNguyxnOrg/Locsight/commit/7f875ee93c57eac6edebcd964e7f90b08c907366))
- deps(npm): bump the dev-tooling group with 2 updates (#122) ([57d94b4](https://github.com/ThanhNguyxnOrg/Locsight/commit/57d94b437efc18d32738804da5aaf1049b5a7141))
- deps(npm): bump the tauri-api group with 3 updates (#121) ([3527047](https://github.com/ThanhNguyxnOrg/Locsight/commit/3527047cf135e676a97bfb56b106b4ec49979cbd))
- deps(npm): bump the npm-minor-patch group across 1 directory with 2 updates (#123) ([f795831](https://github.com/ThanhNguyxnOrg/Locsight/commit/f795831d1fba094a7551c30c723ca7308a3caa1f))

## [2.2.5] - 2026-12-07

### Bug Fixes and Performance

- align Rust tauri and plugin-dialog crate versions with npm packages (#125) ([f87e853](https://github.com/ThanhNguyxnOrg/Locsight/commit/f87e853500079b90518695c84fb151fc7bba9fe0))

## [2.2.6] - 2026-12-14

### Other changes

- deps(npm): bump the npm-minor-patch group with 3 updates (#130) ([32655da](https://github.com/ThanhNguyxnOrg/Locsight/commit/32655daf3d7f466288f22d2649e0a6d5cc272776))
- deps(cargo): bump serde in /src-tauri in the serialization group (#127) ([06826f2](https://github.com/ThanhNguyxnOrg/Locsight/commit/06826f2593e334389e2806073053d50ae60203c4))
- deps(npm): bump vite from 8.4.1 to 8.4.2 in the dev-tooling group (#129) ([fd41389](https://github.com/ThanhNguyxnOrg/Locsight/commit/fd41389d1f3319ca7e504bdeb7dc10ccde2e5f70))
- deps(cargo): bump walkdir from 2.5.1 to 3.1.0 in /src-tauri (#128) ([2d418c2](https://github.com/ThanhNguyxnOrg/Locsight/commit/2d418c22a6de4e575dec24cb039a2c573e0f6fb9))

## [2.2.7] - 2026-12-20

### Other changes

- deps(npm): bump @types/react from 19.3.3 to 19.3.4 in the react group (#132) ([754b38d](https://github.com/ThanhNguyxnOrg/Locsight/commit/754b38d489ab008e91a7461e8fc5db6f5571f2e1))
- deps(npm): bump vite from 8.4.2 to 8.4.4 in the dev-tooling group (#136) ([d65958f](https://github.com/ThanhNguyxnOrg/Locsight/commit/d65958f91f9ea8a3b1c9d2587a1e79aabacb66a3))
- deps(cargo): bump walkdir in /src-tauri in the analysis-engine group (#135) ([f66e8c5](https://github.com/ThanhNguyxnOrg/Locsight/commit/f66e8c541374435e3403ec52b36e961454657fe1))
- deps(cargo): bump the tauri-ecosystem group in /src-tauri with 2 updates (#134) ([c78f7e2](https://github.com/ThanhNguyxnOrg/Locsight/commit/c78f7e2f8aa490d0761ddf75d12235f4a037e8af))
- deps(npm): bump the npm-minor-patch group with 4 updates (#137) ([48074c3](https://github.com/ThanhNguyxnOrg/Locsight/commit/48074c311d9620a6fb3f40ebcc0ec51e83eaf9a5))
- deps(npm): bump @tauri-apps/cli (#133) ([4f6a6e7](https://github.com/ThanhNguyxnOrg/Locsight/commit/4f6a6e7ba0d045cb5cba2155e7c1962e957ab923))

## [2.2.8] - 2026-12-27

### Other changes

- deps(npm): bump the dev-tooling group with 3 updates (#139) ([801bc74](https://github.com/ThanhNguyxnOrg/Locsight/commit/801bc74fe5061370a232075a2df1627e14db7b2a))

