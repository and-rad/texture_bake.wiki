## Baking creates unexpected results

This may be caused by a lot of things. Here are some common causes for unexpected bake results:
- Selected objects have modifiers enabled for rendering, but not for the viewport. Baking takes all modifiers into account that are enabled for rendering, even if they are hidden in the viewport.
- Conversely, selected objects may have modifiers enabled in the viewport, but not for rendering. These will not be taken into account during the bake process.
