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