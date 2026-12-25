---
"@biomejs/biome": patch
---

Fixed [#13854](https://github.com/biomejs/biome/issues/13854): The language server now reloads plugins when their files change, including their manifests and the modules imported by JavaScript plugins. Previously, diagnostics kept coming from the old version of a plugin, or alternated between the old and the new version.
