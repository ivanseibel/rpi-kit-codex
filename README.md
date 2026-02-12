# RPI Kit

This folder packages the RPI workflow artifacts so they can be copied into another repository.

## How the RPI workflow is implemented (Codex)

- This kit is designed to work with **Codex-style instruction discovery** using repository-backed artifacts.
- **Custom instructions (governance + phase gates):** `AGENTS.md` (repo-wide) and `.rpi/AGENTS.md` (directory-scoped; kept identical).
- **Skills (on-demand workflows/resources):** `.agents/skills/<skill>/` (notably `.agents/skills/rpi-workflow/`).
- **Docs:** `.rpi/docs/` (start with `.rpi/docs/rpi-workflow.md`).
- **CI validation:** `.github/workflows/rpi-validate.yml` checks governance + skills and ensures legacy VS Code/Copilot instruction locations are not present.

See `INVENTORY.md` for the complete list of shipped artifacts.

## Kit Root

- Kit root: rpi-kit (copyable folder)

## Install

```bash
node install.js --target /path/to/target
```

**Requirements by Platform:**

- **Linux**: Node.js 16+ (or newer) installed. Run directly:
  ```bash
  node install.js --target /path/to/target
  ```

- **macOS**: Node.js 16+ (or newer) installed:
  ```bash
  node install.js --target /path/to/target
  ```

- **Windows**: Node.js 16+ (or newer) installed:
  ```powershell
  node install.js --target C:\path\to\target
  ```

**Shell wrapper:**

If you prefer, you can also run the POSIX wrapper:

```bash
sh install.sh --target /path/to/target
```

### Options

- --target <path>   Target repository root (default: current directory)
- --mode <mode>     overwrite behavior: skip | overwrite | prompt (default: skip)
- --config <path>   optional config file with per-file overrides
- --dry-run         show planned file operations without writing

## Overwrite Modes

- skip: do not overwrite existing files
- overwrite: replace existing files
- prompt: ask per file on conflicts

## Config File

The config file is line-based key/value pairs:

```
# rpi-kit.config
# default mode for all files
default=skip

# per-file overrides
file:AGENTS.md=overwrite
file:.rpi/AGENTS.md=overwrite
```

## Dependency Discovery

The installer copies the core kit roots and also scans skill and documentation markdown files for local link targets. Any referenced local paths found are added to the copy list if they exist in the kit. Rules:

- Absolute links like /path/to/file resolve from the target repo root.
- Absolute links like /path/to/file resolve from the kit root during scanning (and are installed into the target at the same relative path).
- Relative links resolve from the referencing file directory.
- Links with http, https, mailto, or # anchors are ignored.

## Template Processing

Templates live in rpi-kit/templates and end with .rpi-template.md. Each template must include frontmatter with a target path and content markers.

Templates are optional. If present, templates live in rpi-kit/templates and end with .rpi-template.md. Each template must include frontmatter with a target path and content markers.

## Notes

- The installer only copies the RPI kit artifacts and referenced dependencies.
- The kit includes Codex custom instructions (`AGENTS.md` + `.rpi/AGENTS.md`), skills (`.agents/skills/`), docs (`.rpi/docs/`), and CI validation (`.github/workflows/rpi-validate.yml`).
