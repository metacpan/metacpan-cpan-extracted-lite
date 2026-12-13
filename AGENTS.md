# AGENTS.md

Instructions for anyone, human or AI agent, who changes metacpan-cpan-extracted-lite. `CLAUDE.md`
only imports this file: add or change an instruction here, never in `CLAUDE.md`. How the project
uses AI is in [AI_POLICY.md](AI_POLICY.md); how to report a vulnerability is in
[SECURITY.md](SECURITY.md).

## What is this project

A small, frozen copy of [metacpan-cpan-extracted](https://github.com/metacpan/metacpan-cpan-extracted)
(the full one needs several GB). It is test data, not code:

- [metacpan-grep-front-end](https://github.com/metacpan/metacpan-grep-front-end) runs its CI and its
  development server against it (cloned next to the front-end as `../metacpan-cpan-extracted-lite`);
- [metacpan-docker](https://github.com/metacpan/metacpan-docker) links it as
  `src/metacpan-cpan-extracted` during `bin/metacpan-docker init`.

Do not delete this repository, and treat every change as a change to those projects' test data.

## Layout

```
distros/<letter>/<Distribution>/   # one unpacked release per distribution, no version folders
├── META.json / META.yml           # metadata, when the release has it
├── Makefile.PL / Build.PL
├── lib/  t/  ...
```

569 distributions under 7 letter folders (`a`, `b`, `e`, `f`, `M`, `s`, `t`); most are in the
Mojolicious ecosystem under `M/`. The layout matches what
[metacpan-grep-builder](https://github.com/metacpan/metacpan-grep-builder) writes for the full
extract.

## Rules

- Some files are broken on purpose and test error handling: `META.json` files with `\@` escapes,
  `META.yml` files with broken YAML or a non-UTF-8 encoding, distributions without metadata, `.pm`
  files at the root. Do not "fix" them.
- Add a distribution only with a reason (a test or a bug that needs it), as one unpacked release
  under `distros/<letter>/`, and say why in the pull request.
- Before you merge a change, run the front-end test suite against it (`make test-setup` then
  `make test` in metacpan-grep-front-end).
- Never add a file over 5 MB.
- **Commits**: Conventional Commits, `type(scope): summary` with a lowercase summary.
- **Language**: every commit message and pull request in English.
