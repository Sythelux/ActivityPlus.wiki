# Contributing

Bug reports and pull requests are welcome. Report bugs on [GitHub Issues](https://github.com/Sythelux/ActivityPlus/issues) and include your server software and version, your browser, and what you clicked.

## Setup

```sh
bun install
bun run dev
```

Needs bun 1.3+ and Node 24+. Use `bun run <script>`, never plain `bun build`.

## Before you hand off

Run these in order:

1. `bun run test`
2. `bun run check` (svelte-check, the type-ramp detector, then the dash lint)
3. `bun run build`
4. `bun run test:server` (boots the built server, so it needs the build)
5. `bun run dev` (it must compile and serve)

## Commit messages

Scoped commits: `<scope>: <Description>`. The scope is the area you touched (comma-separate several). The description is imperative, capitalized, with no trailing period.

```
nav: Grey out coming-soon features
```

Reference an issue in a trailer such as `Closes #123`. This is not the conventional-commits `feat:` style.

## No em or en dashes

The repository rejects the characters U+2014 and U+2013 in tracked text files. Use a period, comma, colon or parentheses. `bun run lint:dashes` checks every tracked file, and `bun run check` runs it. A pre-commit hook in `.githooks` runs the same check on staged lines; `bun install` turns it on by setting `core.hooksPath`. If a dash is real data, write it as a code escape sequence (for example `\u2014` in JavaScript) so the source stays clean.

## Design rules

`STYLE_GUIDE.md` in the repository is the authority for code and design conventions: the Topbar and Menubar split, grey-not-hide, the masonry packer, card tokens and the things to avoid. Read it before changing UI. The product is called Activity+. The UI says "Lists" and "Groups".

## Translations

Interface text lives in `src/lib/i18n/messages/`, one file per locale: `en`, `de`, `ja`, `zh-cn`, `zh-hk`, `zh-tw`. English is the fallback for missing keys. Tags are defined in `src/lib/i18n/tags.ts`. There is no i18n library; add a string to the catalogs and use `$t(...)`. Some specs check that new strings exist in every locale.

## Branches and releases

`main` is the released line, `develop` is where work lands. Branch from `develop` as `feature/<issue>-<slug>` or `fix/<issue>-<slug>`. The version bump belongs to the release pull request, not to feature branches. The full policy is in `RELEASING.md`.

## Licence

MIT. Activity+ began from Cuckoo.Plus by Morse_Guo (MIT); see `NOTICE.md`.
