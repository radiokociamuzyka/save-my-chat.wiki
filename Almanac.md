**English** · [Polski](Almanac-pl)

*Generated from [docs/almanac/README.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/README.md); edit the source, not this page.*

---

# almanac

What was learnt the hard way, as in BOS and P_JOL_ROLL. A problem met and
solved gets its case here, so the next one is recognised faster.

| Where | What |
| --- | --- |
| `cataclistics/<case>.md` | one case per page: what happened, why, how it was solved, how to recognise it again; ready to become a GitHub issue or a Q&A discussion (phase 2) |
| `solutions/<topic>.md` | one page per topic, a line per case that belongs to it |

## Cases

- [gecko-id-format](Almanac-gecko-id-format): a domain is not an add-on id
- [turndown-fences-and-pipes](Almanac-turndown-fences-and-pipes): turndown closes fences early and splits table cells
- [lost-user-messages](Almanac-lost-user-messages): AI Mode saved without the user's messages
- [version-hook-merges](Almanac-version-hook-merges): the version hook bumped a merge, reformatted the manifest, staged more than the version
- [dependabot-branch-drift](Almanac-dependabot-branch-drift): dependabot's branch left behind, half the workflows updated
- [copilot-reader-blind](Almanac-copilot-reader-blind): the Copilot reader saw no messages on the live page
- [ai-mode-swapped-pairs](Almanac-ai-mode-swapped-pairs): AI Mode saved every question after its answer, 1,0,3,2,5,4
- [feed-too-quickly](Almanac-feed-too-quickly): the first feed run refused by GitHub, "submitted too quickly"
- [feed-edit-refused](Almanac-feed-edit-refused): the workflow's token refused an edit of a feed note, and the run stopped
- [linter-userscripts-register](Almanac-linter-userscripts-register): AMO's linter calls userScripts.register removed in MV3
- [webdriver-moz-extension](Almanac-webdriver-moz-extension): WebDriver may not open the extension's own pages
- [vite-glob-before-imports](Almanac-vite-glob-before-imports): a glob's imports run before the imports written above it
- [ignored-site-dir](Almanac-ignored-site-dir): the public site's folder was ignored as MkDocs' output
- [shims-with-eval](Almanac-shims-with-eval): a dependency's shims brought eval into the build
- [licenses-met](Almanac-licenses-met): two licenses met, LGPL-3.0 inside the MPL-2.0 extension
- [commit-with-a-path](Almanac-commit-with-a-path): a path given to git commit took only that path, the staged readers left out
- [snap-private-tmp-run](Almanac-snap-private-tmp-run): `task run`'s profile did not exist for a snap's Firefox
- [npx-orphan-watch](Almanac-npx-orphan-watch): a Vite watcher outlived `task run` and locked the next one
- [verify-beside-task-run](Almanac-verify-beside-task-run): the checks could not build while `task run` was running
- [folder-add-swept-owners-file](Almanac-folder-add-swept-owners-file): a folder added to a commit swept the owner's new file into it
- [amo-throttled](Almanac-amo-throttled): AMO throttled an upload, and the site, wiki and feed were skipped
