# CSS changes

In this release the following CSS changes were introduced in both `nominalStyle.css` and `topologicalStyle.css`:

## White fill on transformers removed

Before:
```css
.nad-branch-edges circle {stroke: var(--nad-vl-color, lightgrey); stroke-width: 0.05; fill: white}
(...)
.nad-3wt-bg circle {stroke: none; fill: white}
```

After:
```css
.nad-branch-edges circle {stroke: var(--nad-vl-color, lightgrey); stroke-width: 0.05; fill: none}
```

## White stroke on nodes removed
Before:
```css
.nad-vl-nodes circle, .nad-vl-nodes path {fill: var(--nad-vl-color, lightblue); stroke-width: 0.05; stroke: white; stroke-linejoin:round}
(...)
@keyframes node-over-blink {
  0%, 80%, 100% {stroke: white; stroke-width: 0.05}
  40% {stroke: #ff5722; stroke-width: 0.15}
}
@keyframes node-under-blink {
  0%, 80%, 100% {stroke: white; stroke-width: 0.05}
  40% {stroke: #00BCD4; stroke-width: 0.15}
}
```

After:
```css
.nad-vl-nodes circle, .nad-vl-nodes path {fill: var(--nad-vl-color, lightblue)}
(...)
@keyframes node-over-blink {
  0%, 80%, 100% {stroke: white; stroke-width: 0}
  40% {stroke: #ff5722; stroke-width: 0.15}
}
@keyframes node-under-blink {
  0%, 80%, 100% {stroke: white; stroke-width: 0}
  40% {stroke: #00BCD4; stroke-width: 0.15}
}
```

## Stroke width added on disconnected bus node
Before:
```css
.nad-vl-nodes circle.nad-unknown-busnode {stroke: lightgrey; stroke-dasharray: .05,.05; fill: none}
```

After:
```css
.nad-vl-nodes circle.nad-unknown-busnode {stroke: lightgrey; stroke-width: 0.05; stroke-dasharray: .05,.05; fill: none}
```
