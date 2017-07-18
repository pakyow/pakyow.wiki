Definition of the 1.0 Presenter API for `View`, `ViewSet`, `Presenter`, and a handful of subclasses.

**For Consideration:**

* Both `match` and `repeat` have been combined as `transform`.
  * The only difference between these methods was that one accepts a block, the other doesn't.
* The `with_index` transformation methods have been removed from the spec.
  * I don't know that they've ever been used in in practice?
* Will form objects be created implicitly by `find` or must `form` be used to get the full behavior?
  * Related: will forms have presenters? Can we automatically set them up to some extent?

**Significant View Types**

Defined as significant in `StringDoc`. Probably accessible through `View`.

* title
* container
* partial
* component
* form
* scoped

## `View`

_Single view, which is either a doc or a node._

### Traversal

Methods for narrowing to a specific part of the view.

**`find`**

Finds a specific scoped node within the view, returning a new view set (even if the set is empty).

Note that internally we still keep up with whether a node is a scope (a scoped node that contains a prop) or a prop (a scoped node that doesn't contain a scoped child). Requiring the developer to know what node is a scope vs a prop is unnecessary; both scopes and props can be traversed and interacted with in the same way.

Given this view:

```html
<div@post>
  <p@body>body goes here</p>
</div>
```

The top level scope can be found:

```ruby
view.find(:post)
```

Traversal through `n` scopes is also possible in a single method call:

```ruby
view.find(:post, :body, ...)
```

The above example is equivalent to:

```ruby
view.find(:post).find(:body).find(...)
```

**`with`**

Creates a context in which the view can be further manipulated. Returns the resulting view.

```ruby
view.with do |view|
  ...
end
```

This is more for organization as anything else, though it could be thought of as a transaction for transformations.

**`container `**

Finds a container by name. Returns a view or nil.

```ruby
view.container(:foo)
```

**`partial `**

Finds a partial by name. Returns a view set.

```ruby
view.partial(:foo)
```

**`component `**

Finds a component by name. Returns a view set.

```ruby
view.component(:foo)
```

**`form `**

Finds a form by scope. Returns a view set.

```ruby
view.form(:post)
```

### Transformation

Methods that transform the view with data.

**`bind`**

Recursively binds values to a view.

```html
<div@post>
  <h1@title></h1>
</div>
```

```ruby
view.bind(post: { title: "..." })

# or
view.find(:post).bind(title: "...")
```

`bind` optionally accepts a block, which is yielded the view and object for each binding.

**`transform`**

_Previously known as `match`._

Transforms a view to match the shape of the data.

```html
<div@post>
  <h1@title></h1>
  <p@body></p>
</div>
```

```ruby
view.find(:post).transform({})
```

Resulting view:

```html
<div@post>
</div>
```

```ruby
view.find(:post).transform(title: "foo")
```

Resulting view:

```html
<div@post>
  <h1@title>foo</h1>
</div>
```

Optionally accepts a block, which is yielded the transformed view and object for each transformation.

**`present`**

_Previously known as `apply`._

Tranforms the view, then binds data to it.

Optionally accepts a block, which is yielded the presented view and object for each presentation.

### Modification

General modification methods.

append, prepend, after, before, replace, remove, clear, text=, html=, title=

### Attributes

Methods for dealing with attributes of the view.

attrs, attributes

### Introspection

Methods for learning more about a view.

title, html, text, scoped_as, ==, name, type

* title?
* container?
* partial?
* component?
* form?
* scoped?

### Initialization

Methods for creating new view objects.

new, self.load

### Rendering

Methods for rendering a view.

to_html, to_s

## `ViewSet`

_Set of `View` objects that can be acted on at once._

**`for`**

Yields a view and its matching data.

**`for_with_index `**

TODO

## `Presenter`

_Presents a `View` object in context of a request._

mixin

## `Form`