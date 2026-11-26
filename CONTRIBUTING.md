# Contributing

Contributions should preserve read-only verification and explicit baseline changes.

- Add a fixture for every new Git ref/object shape.
- Do not print remote stderr or credential-helper output.
- Add tests for malformed input, clean state, drift and failed transport.
- Keep snapshot and report outputs no-clobber by default; add tests for existing targets, concurrent target creation and explicit overwrite. Preserve the `advance --yes` and `--accept-changes` review gates, and require `--allow-empty` before clearing a non-empty baseline.
- Explain whether a new classification is a documented Git fact or a naming heuristic.
- Keep release authenticity, signatures and provenance outside the claim unless they are independently implemented and tested.

Run `python -m unittest discover -s tests -v` with `PYTHONPATH=src` before proposing changes.

## Reporting a problem

When reporting a tag comparison, include Python and Git versions, the command and exit code, and a small local fixture that shows the expected tag objects. Review any baseline or report before attaching it because it can contain repository addresses.

Update the localized examples under `docs/i18n/` when you change a command they use.
