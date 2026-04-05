# metacpan-cpan-extracted-lite

**Please:** do not delete this repository, this is useful for developing.

This repository is a smaller & frozen version of [metacpan-cpan-extracted](https://github.com/metacpan/metacpan-cpan-extracted).

The goal is to be able to develop without cloning the original repo.

The original repository requires several GB of disk space.
Cloning such a large repo can be very inconvenient & slow on a development server.

## Usage

This repository is used by [metacpan-docker](https://github.com/metacpan/metacpan-docker)
as a drop-in replacement for `metacpan-cpan-extracted` during local development.
It is symlinked as `src/metacpan-cpan-extracted` by the `metacpan-docker init` script.

## Structure

Distributions are organized under `distros/` by the lowercase first letter of the
distribution name:

```
distros/
  a/          # 3 distros  (abbreviation, accessors, accessors-fast)
  b/          # 22 distros (Benchmark-*)
  e/          # 1 distro   (eBay-API)
  f/          # 2 distros  (failures, fewer)
  M/          # 515 distros (Mojo*, Mojolicious-*)
  s/          # 1 distro   (snapcast)
  t/          # 25 distros (Test-*, Time-*, Tree-*, Try-*, etc.)
```

Each distro directory contains the extracted contents of a CPAN tarball,
mirroring what the CPAN indexer would see.

## Adding a distribution

Use the helper script to download and add a distribution from CPAN:

```bash
bin/add-distro Try-Tiny
bin/add-distro Moose
```

This fetches the latest release from MetaCPAN, extracts it, and places it
in the correct `distros/<first-letter>/` directory.

## Validation

Run the validation script to check repository integrity:

```bash
bin/validate            # reports warnings
bin/validate --strict   # exits non-zero on warnings (used in CI)
```

This checks that:
- Each distro is in the correct first-letter directory
- Every distro has at least a META.json or META.yml file
- No distro directories are empty

## Known edge cases

Some distributions intentionally contain unusual metadata that exercises
parser edge cases in MetaCPAN:

- **Invalid JSON escapes**: `Mojolicious-Command-migration/META.json` and
  `Mojolicious-Plugin-Sentry/META.json` contain `\@` escape sequences
  (produced by older ExtUtils::MakeMaker)
- **Invalid YAML**: `MojoX-Run/META.yml` has unquoted email addresses with
  angle brackets that break YAML parsing
- **Non-UTF-8 encoding**: `Mojolicious-Plugin-SemanticUI/META.yml` contains
  non-UTF-8 bytes in the author field
- **Missing metadata**: 24 distros have no META.json or META.yml at all
- **Minimal metadata**: Some META files lack prereqs or other common fields
- **XS distributions**: `Mojo-Base-XS` and `Benchmark-Perl-CoreHashes`
  include `.xs` files

Thanks.
