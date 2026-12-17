---
name: simplify
description: Look through the current diff for simplification opportunities that result in net less code.
---

Do a pass through this diff and look for any simplification opportunities (result in net less code). We want to avoid overly defensive validations that are already asserted ahead of time or result in acceptable errors downstream. We want to avoid overly generalized functions or small one-time-use helpers. We want to avoid tests that are redundant or not valuable enough. There may be none. If so, just say so.
