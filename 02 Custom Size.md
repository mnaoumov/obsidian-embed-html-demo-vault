# Custom Size

## Width only

Set width in pixels after `|`:

```
![[basic.html|400]]
```

![[basic.html|400]]

## Width x Height

Set both dimensions with `WIDTHxHEIGHT`:

```
![[basic.html|600x200]]
```

![[basic.html|600x200]]

## Height only

Leave the width empty to set only the height (keeps the default width):

```
![[basic.html|x200]]
```

![[basic.html|x200]]

## Auto-fit to content

Use `-` (shorthand for the CSS `fit-content` keyword) to size a dimension to the
embedded content instead of a fixed value — no inner scrollbar, no empty gap.

Fit the height, keep the default width:

```
![[auto-fit.html|-]]
```

![[auto-fit.html|-]]

Fixed width, auto height:

```
![[auto-fit.html|500x-]]
```

![[auto-fit.html|500x-]]

## Full control with CSS

For finer control, pass CSS declarations. Any of `width`, `height`, `min-width`,
`max-width`, `min-height`, `max-height` are accepted, using any CSS length or a
content keyword (`max-content`, `min-content`, `fit-content`).

Auto height, clamped so runaway content still scrolls past 300px:

```
![[auto-fit.html|height: max-content; max-height: 300px]]
```

![[auto-fit.html|height: max-content; max-height: 300px]]

Half width with a minimum:

```
![[basic.html|width: 50%; min-width: 300px]]
```

![[basic.html|width: 50%; min-width: 300px]]

## Default size

Without any size parameter, the plugin uses the default width (`100%`) and height (`400px`), configurable in plugin settings. The settings also expose default min/max width and height, and the default width/height accept a content keyword to make auto-fit the default.
