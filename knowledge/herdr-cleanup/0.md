---
description: Herdr sessions no thread uses are removed.
dependencies: []
---

A session with any thread in it is never touched. Delete refuses a running session, so it is stopped first.

```sh
herdr session list
[ "$(herdr --session "$s" pane list | grep -c '"agent"')" = 0 ] \
  && herdr session stop "$s" && herdr session delete "$s"
```
