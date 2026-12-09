## What it does

Checks for a parameter of a dataclass's `__post_init__` method that has the name of an `InitVar`
field, but is in the position of a different `InitVar` field.

## Why is this bad?

The generated `__init__` method passes the `InitVar` fields to `__post_init__` as positional
arguments, in the order that the fields are declared. A parameter gets the value of the field at its
position, not the value of the field with its name. If two `InitVar` fields have the same type, the
parameters can be in the wrong order without a type error, and each parameter silently gets the
value of a different field.

This rule does not check a dataclass that does not generate an `__init__` method, because the
arguments that `__post_init__` gets are then unknown.

## Example

```python
from dataclasses import InitVar, dataclass


@dataclass
class Rectangle:
    width: InitVar[int]
    height: InitVar[int]

    # `height` gets the value of `width`, and `width` gets the value of `height`:
    #
    # error: [mismatched-post-init-parameter-order]
    def __post_init__(self, height: int, width: int) -> None: ...
```

Use this instead:

```python
from dataclasses import InitVar, dataclass


@dataclass
class Rectangle:
    width: InitVar[int]
    height: InitVar[int]

    def __post_init__(self, width: int, height: int) -> None: ...
```

## See also

- `invalid-dataclass-post-init` reports a `__post_init__` method that cannot accept the arguments
    that the generated `__init__` method passes to it.
