## tools

- [HatchZip](https://github.com/xevrion/hatchzip) (`hatchzip`, alias `hz`) extracts large archives when disk space is limited.
  - It consumes the archive as it extracts, reusing the released space.
- `gws` provides administration and read/write access for Neurohive Google Workspace on Nei's Mac.
  - See `~/neurohive/docs/gsuite/workspace-admin.md` for setup and OAuth scopes.
- `gws-quorum` provides read-only access to Quorum Gmail on Nei's Mac.
  - Search unread mail with `gws-quorum gmail +triage --query 'in:inbox is:unread' --max 5`.
  - The wrapper at `~/.local/bin/gws-quorum` uses the OAuth profile in `~/.config/gws-quorum/`.
