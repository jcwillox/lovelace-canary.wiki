Canary's code is modularized and each **module** can be completely disabled from the Lovelace config.
Disabling modules may provide a slight performance improvement, however, it is primarily for compatibility and debugging purposes.

### Available Modules

* `generic-entity-row`
* `generic-card`
* `glance-card`
* `vertical-stack`
* `warning`

### Example
```yaml
canary:
  disable:
    - vertical-stack
    - warning
title: Home
views:
  ...
```