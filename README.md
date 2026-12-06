# TestDraCor

[![Valid TEI](https://github.com/dracor-org/testdracor/actions/workflows/validation.yml/badge.svg)](https://github.com/dracor-org/testdracor/actions/workflows/validation.yml)

This repo contains sample files for DraCor-API testing purposes.

The files are valid TEI, but not all of them comply with the DraCor schema.
Some come from corpora adopted from other projects (e.g. ShakeDraCor and
SweDraCor) and are kept as they are to test that the DraCor API also works with
such files. Their content may be obsolete when compared to the corresponding
mainstream repos.

## Releasing

Prepare releases with the [Release](.github/workflows/release.yml) workflow
(**Actions → Release → Run workflow**), which uses the
[DraCor release action](https://github.com/dracor-org/dracor-release-action).
Run it with *dry-run* first to see what would happen. It validates the TEI
files, determines the version, checks [corpus.xml](corpus.xml) and
CITATION.cff, commits to `main` and creates a draft release. Publish the draft
release to complete it.

Unlike the [newdracor](https://github.com/dracor-org/newdracor) template the
workflow only fails on invalid TEI and duplicate IDs, while violations of the
DraCor schema are reported as warnings. TestDraCor is not archived on Zenodo,
so the warning about the missing concept DOI can be ignored. Do not release
candidates (`-rc.N`), as the stable release following a candidate requires a
concept DOI.
