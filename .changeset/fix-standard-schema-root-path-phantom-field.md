---
'@tanstack/form-core': patch
---

fix(form-core): prevent root-path standard-schema issues from creating a phantom "" field

Issues with an empty `path` (e.g. `z.union` branch-mismatch errors or root-level `.refine()` failures) were being written to `fieldMeta[""]`, producing an unreachable phantom field. They are now kept only on the form-level `errorMap`, where they can be read as `form.state.errorMap[cause][""]`.
