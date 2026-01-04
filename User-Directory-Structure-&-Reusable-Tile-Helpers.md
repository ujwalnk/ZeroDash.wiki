# Reusable User Functions

ZeroDash encourages users to define reusable helper functions for tiles instead of repeating tile definitions across layouts.

All user-defined code and configuration should live inside the `/user/` directory.
This ensures that future ZeroDash updates do not overwrite user files.

# User Directory Structure

Recommended Structure
```bash
/user/
  config.js
  searchConfig.js
  applications.js
  links.js
  buttons.js
  toggles.js
  widgets.js
  icons/
    generic-fire.png
    generic-fire-off.png

```

Why this matters

- Keeps user code isolated from core code
- Makes upgrades safe and predictable
- Encourages reuse across layouts
- Keeps `config.js` clean and readable

All user files and configuration are expected to live under `/user/`.

## Icons in `/user/icons`

Users are encouraged to store custom icons inside:

```bash
/user/icons/
```

Example usage:

```js
image: "/user/icons/generic-on.png"
```

#  Why use helper functions

Without helpers, layouts become repetitive and error-prone.
Helper functions allow you to:
- Define a tile once
- Reuse it across multiple layouts
- Change behavior in a single place
- Keep layouts focused only on positioning

## Helper Function Pattern

A helper function:
- Accepts layout parameters `(x, y, width, height)`
- Returns a complete tile object
- Encapsulates behavior and configuration

General shape:
```js
export function someTile(x, y, width, height) {
  return {
    type: "...",
    layout: { x, y, width, height },
    config: { ... }
  };
}
```

### Example: Application Helper

```js
// In directory /user/applications.js
export function myApp(x, y, width, height) {
  return {
    type: "app",
    layout: { x, y, width, height },
    config: {
      label: "myApp",
      url: "https://myApp.example.com",
      statusCheckUrl: "https://myApp.example.com/health",
      image: "/user/icons/myApp.svg"
    }
  };
}
...
```

### Example: Link Helper

```js
// In directory /user/links.js

export function linkDocs(x, y, width, height) {
  return {
    type: "link",
    layout: { x, y, width, height },
    config: {
      label: "Docs",
      url: "https://docs.example.com",
      image: "/user/icons/docs.svg"
    }
  };
}
...
```


### Example: Button Helper


```js
// In directory /user/buttons.js

export function restartService(x, y, width, height) {
  return {
    type: "button",
    layout: { x, y, width, height },
    config: {
      label: "Restart",
      url: "/webhook/restart",
      method: "POST"
    }
  };
}
...
```

### Example: Toggle Helper


```js
// In directory /user/toggles.js

export function govPerformance(x, y, width, height) {
  return {
    type: "toggle",
    layout: { x, y, width, height },
    config: {
      label: "Performance",
      displayLabel: true,
      method: "GET",
      statusCheckUrl: "/governor/performance/status",
      targetUrl: {
        trueUrl: "/governor/performance/on",
        falseUrl: "/governor/performance/off",
        trueImage: "/user/icons/generic-fire.png",
        falseImage: "/user/icons/generic-fire-off.png"
      },
      tag: "cpu-governor"
    }
  };
}
...
```

### Example: Widget Helper


```js
// In directory /user/widgets.js

export function cpuWidget(x, y, width, height) {
  return {
    type: "widget",
    layout: { x, y, width, height },
    config: {
      url: "/widgets/cpu.html",
      refreshInterval: 10
    }
  };
}

```

## Importing Helpers into `config.js`

```js
import * as Widgets from "./widget.js";
import * as Apps from "./application.js";
import * as Buttons from "./button.js";
import * as Toggles from "./toggles.js";
import * as Links from "./link.js";
```

Using helpers inside layouts:

```js

tiles: [
  Apps.myApp(1, 1, 1, 1),
  Links.linkDocs(2, 1, 1, 1),
  Buttons.restartService(3, 1, 1, 1),
  Toggles.govPerformance(1, 2, 1, 1),
  Widgets.cpuWidget(1, 3, 4, 2)
]

```

# Recommended Best Practices

- One file per tile type
- Keep helpers small and focused
- Avoid logic in `config.js`
- Prefer descriptive helper names
- Store icons in `/user/icons`
- Reuse helpers across layouts freely

# Summary

- All user code lives under /user/
- Helper functions prevent duplication
- Layouts focus only on positioning
- Behavior is defined once and reused
- This structure is upgrade-safe and scalable

