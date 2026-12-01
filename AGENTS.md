# Repository instructions

The Quotcat plugin for Claude, Codex and ChatGPT contains workflows in `skills/`, the Hugin MCP connection in `.mcp.json`, and setup guides in `docs/connect/`.

## Version

For every change, bump the patch version in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. Both values must match.

## Guides and skills

Keep the English and Russian setup guides in sync. Write shared skills and references in English without product names. Keep the Alice setup guides, builder and archive workflow here.

After a version bump or skill change, run `python3 scripts/build-alice-archives.py` and include the updated archives and download links. The workflow verifies a reproducible build.

## Verification

Run `claude plugin validate .` and run the skill compatibility test in the Hugin repository. Keep the shared workflows in sync with the other distribution and the server rules.
