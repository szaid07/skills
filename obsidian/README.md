# obsidian

**Skill:** `obsidian`  
**Category:** Productivity & Documents

Filesystem-first Obsidian vault operations: read notes, list notes, search by filename or content, create notes, append content, and manage wikilinks — all using file tools instead of shell commands for reliability with paths containing spaces.

## Capabilities

- **Read**: `read_file` with resolved absolute path
- **List**: `search_files` with `target: "files"` and `pattern: "*.md"`
- **Search**: content regex or filename pattern search
- **Create**: `write_file` with full markdown content
- **Append**: `patch` for anchored appends, `write_file` for full rewrites
- **Edit**: `patch` for focused note changes
- **Wikilinks**: `[[Note Name]]` syntax for linking related notes

## Vault Path

Resolved from `OBSIDIAN_VAULT_PATH` env var or defaults to `~/Documents/Obsidian Vault`.

## Trigger

Use when reading, searching, creating, or editing notes in an Obsidian vault.

## Full Skill

See [`obsidian.md`](./obsidian.md)
