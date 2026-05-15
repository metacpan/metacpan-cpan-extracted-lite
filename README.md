# metacpan-cpan-extracted-lite

**Please:** do not delete this repository, this is useful for developing.

This repository is a smaller & frozen version of [metacpan-cpan-extracted](https://github.com/metacpan/metacpan-cpan-extracted).

The goal is to be able to develop without cloning the original repo.

The original repository requires several GB of disk space.
Cloning such a large repo can be very inconvenient & slow on a development server.

## Structure

This repository mirrors the directory layout of [metacpan-cpan-extracted](https://github.com/metacpan/metacpan-cpan-extracted):

- `distros/` — Extracted distribution source trees, organized by first letter
- `distro_meta/` — YAML metadata (distro name, version) for each distribution
- `02packages.details.txt` — Package index listing all Perl packages found in the included distributions

## Regenerating metadata

If distributions are added or updated, regenerate the metadata files:

```bash
perl bin/generate-distro-meta
perl bin/generate-02packages
```

Thanks.
