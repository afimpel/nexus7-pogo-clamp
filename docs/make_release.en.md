# Making a release

[Español](make_release.md) · **English**

They are named `n7-YYYYMM-vX.Y.Z`. Update `VERSION`, add the `## n7-YYYYMM-vX.Y.Z` section to `CHANGELOG.md` and `CHANGELOG.en.md`, and add the row to `versions.md`, `versions.en.md` and the READMEs. Then the tag: CI checks that it matches `VERSION` and creates the GitHub release with the notes from that section.

```bash
git add -A && git commit -m "Release n7-AAAAMM-vX.Y.Z" && git push
git tag -a n7-AAAAMM-vX.Y.Z -m "n7-AAAAMM-vX.Y.Z" && git push origin n7-AAAAMM-vX.Y.Z
git push origin HEAD:versionX.0
```

Back to the [README](../README.en.md).
