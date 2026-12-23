# VS Code extension

The Dinoco extension turns `.dinoco` into a fully language-aware experience — not just colored text — and keeps database commands one keystroke away from the schema they operate on. It requires a local, trusted workspace, since it starts a real language server process and can execute the `dinoco` CLI on your behalf.

## Open a Dinoco project

Open the Cargo project root, then run **Dinoco: Open Schema** from the Command Palette. The extension looks for `dinoco/schema.dinoco` automatically, and activates on any `.dinoco` file regardless of how you opened it.

If the project hasn't been initialized yet, run **Dinoco: Initialize Project** instead. It opens an interactive task terminal so the database and connection prompts stay fully visible and answerable, exactly as if you'd run `dinoco init` yourself in a terminal.

## Language features

The v3.0.0 language server provides:

- Syntax highlighting, plus real semantic highlighting derived from the same symbol index used for hover and completion — so a model name is colored differently depending on whether it's being declared or referenced, something a regex-based grammar alone can't do reliably.
- Local diagnostics while you type, and a complete project compilation on every save.
- A cached semantic workspace: `schema.dinoco` plus every `.dinoco` file of each database's models folder.
- Completion for `database` and `workspace` keys, for the databases a workspace can name (fallbacks left out), for models and enums of the same models folder, and for scalars, attributes, defaults, relation keys, and referential actions.
- Hover documentation on types, fields, attributes, and database keys.
- Cross-file go to definition, find references, and safe rename within a models folder — including field references nested inside model attributes like `@relation(fields: [...])`.
- Document symbols (for the Outline view), folding ranges, and smart selection ranges.
- Diagnostics for `schema.dinoco` that match the CLI's: unknown keys, a missing or misplaced models folder, fallback rules, workspaces, and the removed `config` block and imports.
- Quick fixes for a schema with no `database` block and for type names that are probably typos of a real one.

Database commands sit in both the Command Palette and the schema editor's right-click context menu: generate models, generate a migration, and run pending migrations.

## Formatting

The extension calls the exact same formatter crate the CLI does — there's no separate reimplementation to drift out of sync. Format the active schema with **Dinoco: Format Schema**, or turn on format-on-save:

```json
{
  "[dinoco]": {
    "editor.defaultFormatter": "dinoco-rs.dinoco-vscode",
    "editor.formatOnSave": true
  }
}
```

Formatting is idempotent — running it a second time in a row never changes anything. Model-level `@@...` declarations are always normalized to sit after every field, separated by exactly one blank line.

The formatter itself is configurable from VS Code settings, not fixed to one style:

```json
{
  "dinoco.formatter.maxWidth": 100,
  "dinoco.formatter.useTabs": false,
  "dinoco.formatter.useSpaces": true,
  "dinoco.formatter.indentSize": 4,
  "dinoco.formatter.removeComments": false
}
```

- `dinoco.formatter.maxWidth` — the line width the formatter targets before breaking a long list or an attribute with named arguments (like `@relation(...)`) across multiple lines.
- `dinoco.formatter.useTabs` / `dinoco.formatter.useSpaces` — the indentation character. These two are mutually exclusive: enabling one disables the other automatically, and the extension keeps them in sync even if you hand-edit `settings.json` into an inconsistent state.
- `dinoco.formatter.indentSize` — spaces per indentation level, when using spaces.
- `dinoco.formatter.removeComments` — strip every `#` and `//` comment during formatting instead of preserving them in place.

> [!NOTE]
> Diagnostics catch models with no primary key and models that declare more than one. The same underlying validation checks composite attribute field names and types, rejects duplicate members, and flags a field trying to be both a standard and a full-text index — all before you ever get to running a migration against a real database.

Saving any `.dinoco` file makes the language server compile the project again: `dinoco/schema.dinoco`, then the models folder of every database it declares. A models file sees the declarations of every file in its own folder, exactly as the compiler does, and a diagnostic from another file of the folder is reported in that file.

## Troubleshooting

Set `dinoco.cli.path` when the `dinoco` binary isn't on the `PATH` VS Code's process actually sees (common on macOS when VS Code is launched from the Dock rather than a terminal). Only set `dinoco.server.path` to test a custom language server binary — packaged installs already bundle the right server for your platform, and this setting bypasses that.

Use **Dinoco: Show Language Server Output** to see startup and protocol logs, and **Dinoco: Restart Language Server** after swapping in a custom server binary. `dinoco.trace.server` accepts `off`, `messages`, or `verbose` for deeper protocol-level diagnostics when something's not behaving as expected.

> [!WARNING]
> Remote and virtual workspaces aren't supported. Generated files, local CLI commands, and interactive database prompts all assume a real, local workspace filesystem — there's no remote-execution path for any of them today.
