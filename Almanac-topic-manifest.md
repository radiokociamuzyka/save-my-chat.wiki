**English** · [Polski](Almanac-topic-manifest-pl)

*Generated from [docs/almanac/solutions/manifest.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/solutions/manifest.md); edit the source, not this page.*

---

# manifest

- [gecko-id-format](Almanac-gecko-id-format): the id is `name@domain` (or a GUID), never a bare domain nor `@` glued to one
- [linter-userscripts-register](Almanac-linter-userscripts-register): an MV3 API the linter calls removed is a false positive named exactly in `scripts/lint.mjs`, and removed when the linter is fixed; never `warningsAsErrors` off, never an alias around the linter.
- [shims-with-eval](Almanac-shims-with-eval): a shim deep in the dependencies held eval: put its native form in its place (`resolve.alias`), never a known finding
