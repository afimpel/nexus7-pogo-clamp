# Publicar un release

**Español** · [English](make_release.en.md)

Se llaman `n7-AAAAMM-vX.Y.Z`. Actualizá `VERSION`, agregá la sección `## n7-AAAAMM-vX.Y.Z` a `CHANGELOG.md` y a `CHANGELOG.en.md` y sumá la fila en `versions.md`, `versions.en.md` y los README. Después, el tag: el CI verifica que coincida con `VERSION` y arma el release de GitHub con las notas de esa sección.

```bash
git add -A && git commit -m "Release n7-AAAAMM-vX.Y.Z" && git push
git tag -a n7-AAAAMM-vX.Y.Z -m "n7-AAAAMM-vX.Y.Z" && git push origin n7-AAAAMM-vX.Y.Z
git push origin HEAD:versionX.0
```

Volver al [README](../README.md).
