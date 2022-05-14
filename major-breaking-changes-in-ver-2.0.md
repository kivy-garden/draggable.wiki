Here is a list of breaking changes I'm planning in ver 2.0. Give me your opinions on it.

## #1 rename on_drag_success to on_drag_succeed

Considering the other event names and the values of `DragContext.state`, I feel `on_drag_succeed` is more natural.

| event | DragContext.state |
| --- | --- |
| on_drag_success | succeeded |
| on_drag_fail | failed|
| on_drag_cancel | cancelled |

## #2 remove DraggableBehavior.drag_context, change the events' signiture

In order to implement `DraggableBehavior.drag_context` property, the `DraggableBehavior._drag_ctx` attribute is necessary, which made the code less readable. If each drag events provides `DragContext` as a parameter, we can rid of this attribute, and the code will become cleaner.

```python
class DraggableBehavior:

    @property
    def drag_context(self):  # <- remove
        ...

    def __init__(self, **kwargs):
        self._drag_ctx = None  # <- remove
        ...

    def on_drag_succeed(self, touch, ctx: DragContext):  # <- add 'ctx'
        ...

    def on_drag_fail(self, touch, ctx: DragContext):  # <- add 'ctx'
        ...

    def on_drag_cancel(self, touch, ctx: DragContext):  # <- add 'ctx'
        ...
```