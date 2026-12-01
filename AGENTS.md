# Repository instructions

The Quotcat plugin for Claude, Codex and ChatGPT contains workflows in `skills/`, the Hugin MCP connection in `.mcp.json`, and setup guides in `docs/connect/`.

## Version

For every change, bump the patch version in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. Both values must match.

## Guides and skills

Keep the English and Russian setup guides in sync. Write shared skills and references in English without product names. Keep the Alice setup guides, builder and archive workflow here.

After a version bump or skill change, run `python3 scripts/build-alice-archives.py` and include the updated archives and download links. The workflow verifies a reproducible build.

## Cross-repository changes

Treat `quotcatapp/plugins` and `getquotalogic/plugins` as a pair. When work starts in either plugin, apply each shared addition, edit, rename or removal to the other plugin in the same task. This includes skills and their references, setup guides, manifests, scripts and workflows. Preserve each distribution's product name, language, repository links and MCP endpoint.

When work starts in Hugin and requires a new or updated skill, implement it under the same `skills/<name>/` path in both plugin repositories. Before finishing, compare the affected files in both checkouts. Shared skill instructions and references must match.

Keep all Yandex and Alice integration changes in `quotcatapp/plugins` only, including setup instructions, assets, archives, build scripts and release steps.

## Verification

Run `claude plugin validate .` and run the skill compatibility test in the Hugin repository. Keep the shared workflows in sync with the other distribution and the server rules.
