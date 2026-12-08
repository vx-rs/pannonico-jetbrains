# Pannonico for JetBrains IDEs

> **Pre-1.0 development notice:** Pannonico is under active development. Until version 1.0.0, public contracts and user-visible behavior may change between releases. Expect breaking changes while the program and distribution model are being stabilized.

This plugin keeps IntelliJ Platform 2026.2, build branch 262, as its minimum
and has no upper host-version bound:

```text
sinceBuild = 262
```

Newer minor, patch and major IDE versions are eligible on a best-effort basis.
Report observed failures through the issue tracker. The checked-in build
configuration explicitly disables Gradle's default upper bound on every build;
no extra release flag is needed.

When you open an HTML, Markdown, YAML, or JSON file, the plugin looks for the
nearest project root with `.pannonico` or `pannonico.yaml`. It uses the
platform's `LspIntegrationProvider` API to start that project's pinned
`pannonico-lsp.wasm` through verified Wasmtime 51.0.0. The IDE keeps its
existing support for those languages. The plugin acquires the server and
runtime separately from the ZIP.

The plugin uses platform modules shared by the JetBrains 262 family and does
not depend on `com.intellij.modules.ultimate`. Unified IntelliJ IDEA is the
single automated representative: its free tier includes core HTML support and
continues after the optional Ultimate trial expires. Publish only after the
maintained IntelliJ IDEA test host passes Plugin Verifier and the installed
Starter/Driver scenario. Other JetBrains products are not tested as separate
copies of that same platform-level integration; their own licensing still
applies.

A new IntelliJ IDEA installation may show an optional Ultimate trial tab or
badge. Neither activation nor a paid subscription is required for Pannonico's
HTML acceptance scenario.

Install [Pannonico from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/34033-pannonico)
or follow these steps in IntelliJ IDEA 2026.2.

1. Open **Settings** or **Preferences**, then **Plugins**.
2. Open **Marketplace**, search for `Pannonico`, and select **Install**.
3. Restart the IDE when requested.
4. Open a project whose root contains `pannonico.yaml` or `.pannonico`.
5. Open an HTML or Markdown file below that root.

## Completion

Typing the opening quote in `{{template "shell/header"}}` offers discovered
partial directories and names. Hover or Quick Documentation explains a known
reference and its source. Completion also covers layout selectors, `get`/`has`
dotted keys, `index` exact keys, `pageIs` page names, translation fallback
languages and date tokens.

Markdown inline, fenced, and indented code remains literal documentation, so
the plugin does not show template completion, Quick Documentation, definitions,
or diagnostics inside it. The same applies inside an HTML wrapper marked with
`pannonico-verbatim`. Language features resume in live source after the
literal region.

Configuration/data, frontmatter and template syntax errors appear as ordinary
editor highlights with compiler explanations. Save a correction to clear the
finding. These checks also run when the project cannot load. Use a CLI/MCP build
for rendered HTML and errors that depend on execution.

Template data completion in WebStorm:

![Pannonico template completion in WebStorm](media/webstorm-template.png)

Built-in Pannonico metadata completion in a Vite template:

![Pannonico metadata completion in a Vite template](media/webstorm-vite.png)

For manual installation, download `pannonico-jetbrains.zip` from the matching
[signed GitHub release](https://github.com/vx-rs/pannonico-jetbrains/releases). In **Plugins**, use
the gear menu and **Install Plugin from Disk**, select the ZIP without
extracting or repackaging it, and restart the IDE. This is a user installation
path; release acceptance remains the automated Starter/Driver test.

For offline use, configure both exact pinned files in the IDE VM options:

```text
-Dpannonico.lsp.wasm.path=/absolute/path/to/pannonico-lsp.wasm
-Dpannonico.wasmtime.path=/absolute/path/to/wasmtime
```

Wasmtime is not bundled or republished. Pannonico selects official Wasmtime
51.0.0 under `Apache-2.0 WITH LLVM-exception`; see
<https://github.com/bytecodealliance/wasmtime/releases/tag/v51.0.0>.

New releases use Sustainable Commercial License 1.0. You may use Free features for commercial
work if your business or freelance practice had less than USD 10,000 in total
turnover in its last completed financial year. At USD 10,000 or more, or to use
any Pro feature, you need a paid Pro license. You can also buy Pro to support
the project. Previously published betas keep the terms supplied with them.
Read [Sustainable Commercial License 1.0](https://github.com/vx-rs/pannonico-jetbrains/blob/master/LICENSE).

Read [SUPPORT.md](SUPPORT.md) before filing a
[JetBrains plugin issue](https://github.com/vx-rs/pannonico-jetbrains/issues).
Report suspected vulnerabilities through the private process in
[SECURITY.md](SECURITY.md), not through a public issue.
