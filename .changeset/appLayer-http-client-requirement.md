---
"@savvy-web/silk-router-action": patch
---

## Maintenance

* Ports `AppLayer` to `@effected/github` 0.38, whose GitHub layers send requests through Effect's `HttpClient`. The layer now declares that requirement, and `ActionRuntime.layer` supplies it, so the action's inputs, outputs and behavior are unchanged
