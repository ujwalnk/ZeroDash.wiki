# What is a layout?

A layout defines:
- A grid (rows × columns)
- A set of tiles
- When it should be used (media query)
- Layout Name: A human-readable name (no-spaces)

# Layout selection order

1. URL override

```
https://site.com/<layoutName>
```

2. Manual override (right-click layout menu)
3. Media query match
4. Fallback order in config

Layout overrides do not modify configuration.

# Minimal example
```js
{
  name: "admin",
  mediaQuery: "(min-width: 1024px)",
  rows: 24,
  columns: 45,
  tiles: []
}
```