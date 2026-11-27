# Changelog

## 0.2.1 — development snapshot (unreleased)

- Treat versions with both a prerelease and build suffix as fixed-version candidates, including when checking whether an advance needs `--accept-changes`.
- Keep console output usable when the terminal encoding cannot display a tag or path.
- Include localized guides in source archives and check the installed distributions in CI.
- Local repositories now resolve nested annotated tags to their final target, matching a remote tag listing. Older local baselines containing nested tags may report a one-time target difference. Compare the recorded object with `git rev-parse 'refs/tags/<name>^{}'` before accepting an update.
- A Git hook's inherited repository paths no longer override the selected local source.
- The source distribution includes the reader documentation, icon and its source note.

## 0.2.0 — development snapshot (unreleased)

- Require `advance --allow-empty` before replacing a non-empty baseline with zero matching tags.
- Keep the existing baseline unchanged when an empty advancement is refused.
- Add regression coverage for a tagless remote and include patterns that match no current tags.
