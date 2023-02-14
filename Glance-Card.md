## align

> This appears to be broken currently, though it is mostly redundant now as Home Assistant centers items in glance cards by default. Consider this deprecated now, as it may be removed in a future version.

The `glance` card now has access to the **`align`** option. This allows you to align the entities inside the card, for example, when you only have one entity visible in your glance card instead of it being left-aligned it can now be centred.

Possible values for **`align`** are [`center`, `right`, `left`]

![example-glances-align](https://raw.githubusercontent.com/jcwillox/lovelace-canary/master/examples/glances-align.png)

```yaml
type: glance
title: Devices
show_state: false
align: center  # change alignment of entities.
entities:
  - entity: device_tracker.josh_pc
```