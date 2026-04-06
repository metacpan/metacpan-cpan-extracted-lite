# CLAUDE.md — metacpan-cpan-extracted-lite

## What this is

A frozen, smaller version of [metacpan-cpan-extracted](https://github.com/metacpan/metacpan-cpan-extracted) used as a test fixture for MetaCPAN development. The full repo requires several GB; this one is ~90MB.

Used by [metacpan-docker](https://github.com/metacpan/metacpan-docker): symlinked as `src/metacpan-cpan-extracted` during `bin/metacpan-docker init`.

## Structure

```
distros/<first-letter>/<DistributionName>/
  ├── META.json          # Machine-readable metadata (76% of distros)
  ├── META.yml           # YAML metadata (96% of distros)
  ├── Makefile.PL        # ExtUtils::MakeMaker build (81%)
  ├── Build.PL           # Module::Build (26%)
  ├── lib/               # Perl modules (.pm files)
  ├── t/                 # Tests
  └── ...
```

Each distro is a single version snapshot (no per-version subdirectories).

**569 distros** across 7 letter directories: `a`, `b`, `e`, `f`, `M`, `s`, `t`.

~90% are Mojo/Mojolicious ecosystem (under `M/`).

## Known edge cases

These are **intentional test data**, not bugs:

- 2 META.json files contain `\@` escapes (old ExtUtils::MakeMaker output)
- 2 META.yml files have broken YAML or non-UTF-8 encoding
- 24 distros have no metadata files at all
- Some older distros place `.pm` files at the root instead of under `lib/`

## Conventions

- Default branch is `master` (not `main`)
- This is test fixture data — changes should preserve MetaCPAN's ability to test edge cases
- Don't "fix" intentionally broken metadata files — they test MetaCPAN's error handling
- New distros go under `distros/<first-letter-lowercase>/` (uppercase `M` is a historical exception)
