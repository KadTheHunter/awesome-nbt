# Contributing
Want something added? Pick whichever works for you:

- [Open a suggestion](https://github.com/KadTheHunter/awesome-nbt/issues/new?template=suggestion.yaml) using the form.
- Bring it up in the #awesome-nbt channel on [Kad's Flagship](https://discord.gg/gvY4rYTgMa).
- Just PR it! Contributions are always welcome, and that's what most of the rest of this file is about.

Small edits like version bumps, dead link fixes and typo fixes are always welcome.

## What's Allowed?
Tools that work directly with NBT or component data: editing it, generating it, storing it, parsing it. Things that merely pass through NBT on the way to something else (world editors, head databases, map art makers) don't normally fit, but may be eligible for the Related Tools section; Open a suggestion if you think it belongs. Not sure where something lands? Open a suggestion instead of guessing.

Tools should ideally be maintained, if not on the latest version. Dead projects aren't auto-rejected, but they must be tagged appropriately so people know what they're getting into. See: [Tags](#tags)

If something similar is already listed, make the case for why yours deserves a spot next to it, or why it should replace it. Forks and continuations usually both stay, with the older one tagged.

## Format
```
- [Name](https://link) - Description starting with a capital, ending with a period.
```

- One line per tool
- English only!
- New entries go at the bottom of their relevant section; Entries can and will be re-ordered later as needed.

## Tags
Tags sit in front of the name, each in its own backticks: `⭐` `🔹 1.21.11` `⛔`

- `⭐` is exclusively for maintainers to hand out. Do **not** add it to your own contribution unless a maintainer has given the go-ahead!
- `🔹 <version>` **only** when a tool is behind the latest release. No tag means it works on the latest version. Should only list the last version it supports, but in some cases can list a version range (`🔹 <version1>-<version2>`), or two specific versions (`🔹 <version1>, <version2>`).
- `🤖` for projects built mostly on AI-generated code. Only used when an author has given disclosure, or other obvious evidence is found.
- `⛔` closed source. 
- `💲` paid, including freemium. 
- `🔸 <caveat>` anything else worth knowing (Stale, Windows OS Only, etc.).

After a Minecraft update there is an informal 2-4 week grace period before version tags are adjusted. Authors need time, and Mojang breaks *something* in basically every release. Any tag-bump PRs opened during that window will be ignored.