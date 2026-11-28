**English** · [Polski](Almanac-topic-flow-pl)

*Generated from [docs/almanac/solutions/flow.md](https://github.com/radiokociamuzyka/save-my-chat/blob/master/docs/almanac/solutions/flow.md); edit the source, not this page.*

---

# flow

Branches, versions, merges and the automation of the BOS craft loop.

- [version-hook-merges](Almanac-version-hook-merges): a merge never bumps nor reformats a file; the hook stages the version alone
- [dependabot-branch-drift](Almanac-dependabot-branch-drift): `dev/dependabot` follows `development`, vendored copies follow their packages
- [feed-too-quickly](Almanac-feed-too-quickly): many writes to GitHub need a pace and a rerun that finds what exists
- [feed-edit-refused](Almanac-feed-edit-refused): a workflow's token may create in Discussions but not edit: nothing posted is edited, a change is a new comment or answer; one refusal must not stop a batch
- [ignored-site-dir](Almanac-ignored-site-dir): a tool's default output folder in `.gitignore` hid the site's sources: `git check-ignore -v`
- [commit-with-a-path](Almanac-commit-with-a-path): `git commit -- <path>` commits only that path; stage, then commit without paths; a slip on `dev/*` is completed by the next commit, its message naming it
- [folder-add-swept-owners-file](Almanac-folder-add-swept-owners-file): staging a folder took the owner's untracked note into an agent's commit; stage by name, check `git status` first, fetch the owner's branch before committing an edit of theirs
- [amo-throttled](Almanac-amo-throttled): AMO throttles an add-on's uploads; a throttled upload is a warning that lets the site, wiki and feed run, the next release carries it
