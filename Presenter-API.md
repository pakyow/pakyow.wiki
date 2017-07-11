Definition of the 1.0 Presenter API for `View`, `ViewSet`, and `Presenter`.

**For Consideration:**

* Should we combine `match` and `repeat`? The only difference is if a block is given or not.

**Significant View Types**

Defined as significant in `StringDoc`. Probably accessible through `View`.

* title
* container
* partial
* component
* form
* scoped

## View

_Single view, which is either a doc or a node._

### Traversal

find
with, for, for_with_index

* container(:name)
* partial(:name)
* component(:name)
* form(:scoped)

### Transformation

append, prepend, after, before, replace, title=, remove, clear, text=, html=
match, repeat, repeat_with_index, bind, bind_with_index, apply, mixin

### Attributes

attrs, attributes

### Introspection

title, html, text, scoped_as, ==, name, type

* title?
* container?
* partial?
* component?
* form?
* scoped?

### Initialization

new, self.load

### Rendering

to_html, to_s

## ViewSet

_Set of `View` objects that can be acted on at once._

TODO

## Presenter

_Presents a `View` object in context of a request._

TODO