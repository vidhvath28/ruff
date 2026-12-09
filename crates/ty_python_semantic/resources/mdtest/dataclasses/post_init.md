# Tests for the `__post_init__` method

At runtime, if a dataclass has a `__post_init__` method then all `InitVar`-annotated fields will be
passed as positional arguments to that method as the final statement in the dataclass's generated
`__init__` method.

## Signature compatibility

The `__post_init__` signature must be compatible with the fields of the dataclass:

```py
from dataclasses import dataclass, InitVar

@dataclass
class Empty1:
    def __post_init__(self): ...  # fine

@dataclass
class Empty2:
    def __post_init__(self) -> None: ...  # fine

@dataclass
class Empty3:
    # The returned value is discarded,
    # so arbitrary return annotations are allowed
    def __post_init__(self) -> int:
        return 42

@dataclass
class Empty4:
    def __post_init__(self, *args): ...  # fine

@dataclass
class Empty5:
    def __post_init__(self, **kwargs): ...  # fine

@dataclass
class Empty6:
    def __post_init__(self, *args, **kargs): ...  # fine
```

```py
@dataclass
class Empty7:
    # no arguments will be passed to this method at runtime,
    # because there are no `InitVar` fields on the class,
    # so this is an error:
    #
    # snapshot: invalid-dataclass-post-init
    def __post_init__(self, required_argument: int): ...
```

```snapshot
error[invalid-dataclass-post-init]: Invalid `__post_init__` signature for dataclass `Empty7`
  --> src/mdtest_snippet.py:36:9
   |
36 |     def __post_init__(self, required_argument: int): ...
   |         ^^^^^^^^^^^^^
info: unexpected extra parameter `required_argument`
help: Parameter `required_argument` must have a default value
help: A `__post_init__` method must accept a call where all `InitVar` fields are passed as positional arguments
```

```py
@dataclass
class Empty8:
    # error: [invalid-dataclass-post-init]
    def __post_init__(self, *, required_argument): ...

@dataclass
class Empty9:
    # error: [invalid-dataclass-post-init]
    def __post_init__(self, required_argument, /): ...

@dataclass
class SingleField:
    x: int

    # `x` will not be passed to `__post_init__`,
    # because it is not an `InitVar`, so this is an
    #
    # error: [invalid-dataclass-post-init]
    def __post_init__(self, x: int) -> None: ...

@dataclass
class SingleFieldGood:
    x: int

    # this is fine!
    def __post_init__(self) -> None: ...

@dataclass
class HasInitVarNoParameter:
    x: InitVar[int]

    # error: [invalid-dataclass-post-init]
    def __post_init__(self) -> None: ...

@dataclass
class HasInitVarDifferentParameterName:
    x: InitVar[int]

    # because arguments are always passed in positionally
    # to `__post_init__` methods, we allow a parameter to
    # have an arbitrary name as long as it is inferred has
    # having a compatible type. So this is fine:
    def __post_init__(self, xx) -> None: ...
```

```py
@dataclass
class HasInitVarBadParameterType:
    x: InitVar[int]

    # snapshot: invalid-dataclass-post-init
    def __post_init__(self, value: str) -> None: ...
```

```snapshot
error[invalid-dataclass-post-init]: Invalid `__post_init__` signature for dataclass `HasInitVarBadParameterType`
  --> src/mdtest_snippet.py:85:9
   |
85 |     def __post_init__(self, value: str) -> None: ...
   |         ^^^^^^^^^^^^^
info: the second parameter has an incompatible type: `int` is not assignable to `str`
help: A `__post_init__` method must accept a call where all `InitVar` fields are passed as positional arguments
```

```py
@dataclass
class HasInitVarBadParameterKind:
    x: InitVar[int]

    # snapshot: invalid-dataclass-post-init
    def __post_init__(self, *, x: int) -> None: ...
```

```snapshot
error[invalid-dataclass-post-init]: Invalid `__post_init__` signature for dataclass `HasInitVarBadParameterKind`
  --> src/mdtest_snippet.py:91:9
   |
91 |     def __post_init__(self, *, x: int) -> None: ...
   |         ^^^^^^^^^^^^^
info: parameter `x` is keyword-only but must also accept positional arguments
help: A `__post_init__` method must accept a call where all `InitVar` fields are passed as positional arguments
```

```py
@dataclass
class HasInitVarGood:
    x: InitVar[int]

    def __post_init__(self, x: int) -> None: ...

@dataclass
class HasInitVarGoodPositionalOnly:
    x: InitVar[int]

    # arguments are always passed to `__post_init__` positionally at runtime,
    # so this is fine
    def __post_init__(self, x: int, /) -> None: ...

@dataclass
class LotsOfInitVarsBad:
    a: int
    b: InitVar[str]
    c: InitVar[bytes]
    d: int
    e: int
    f: InitVar[range]
    g: int

    # Only `InitVar` fields are passed in at runtime, so this is an
    # error: [invalid-dataclass-post-init]
    # error: [mismatched-post-init-parameter-order]
    def __post_init__(self, a: int, b: str, c: bytes, d: int, e: int, f: range, g: int): ...

@dataclass
class LotsOfInitVarsOutOfOrder:
    a: int
    b: InitVar[str]
    c: InitVar[bytes]
    d: int
    e: int
    f: InitVar[range]
    g: int

    # the parameters are in the wrong order, so this is an
    # error: [invalid-dataclass-post-init]
    # error: [mismatched-post-init-parameter-order]
    def __post_init__(self, c: bytes, b: str, f: range): ...

@dataclass
class LotsOfInitVarsGood:
    a: int
    b: InitVar[str]
    c: InitVar[bytes]
    d: int
    e: int
    f: InitVar[range]
    g: int

    def __post_init__(self, b: str, c: bytes, f: range): ...

@dataclass
class InitVarSubclassGood(LotsOfInitVarsGood):
    h: InitVar[list[int]]
    i: str
    j: InitVar[bool]

    def __post_init__(self, b: str, c: bytes, f: range, h: list[int], j: bool): ...

@dataclass
class InitVarSubclassBad(LotsOfInitVarsGood):
    h: InitVar[list[int]]
    i: str
    j: InitVar[bool]

    # error: [invalid-dataclass-post-init]
    # error: [mismatched-post-init-parameter-order]
    def __post_init__(self, h: list[int], j: bool, b: str, c: bytes, f: range): ...
```

## Parameters named after a different `InitVar` field

Each `__post_init__` parameter gets the value of the `InitVar` field at its position, whatever the
parameter's name is. If a parameter has the name of a different `InitVar` field, the parameters are
probably in the wrong order. When the fields have the same type, this is not a type error, so we
report it with a separate rule. We report one diagnostic for each method, and annotate each
misplaced parameter with the field whose value it gets:

```py
from dataclasses import dataclass, InitVar

@dataclass
class Swapped:
    foo: InitVar[int]
    bar: InitVar[int]

    # snapshot: mismatched-post-init-parameter-order
    def __post_init__(self, bar: int, foo: int) -> None: ...
```

```snapshot
warning[mismatched-post-init-parameter-order]: Mismatched `__post_init__` parameter order for dataclass `Swapped`
 --> src/mdtest_snippet.py:9:29
  |
9 |     def __post_init__(self, bar: int, foo: int) -> None: ...
  |                             ^^^^^^^^  -------- Parameter `foo` receives the value of `InitVar` field `bar`
  |                             |
  |                             Parameter `bar` receives the value of `InitVar` field `foo`
info: `InitVar` fields are passed to `__post_init__` as positional arguments, in this order: `foo`, `bar`
```

We also report a parameter that has the name of a different field when the other parameters are not
a complete swap. Positional-only parameters get the same check. A parameter whose name is not the
name of an `InitVar` field can have any name:

```py
@dataclass
class PartialMismatch:
    foo: InitVar[int]
    bar: InitVar[int]

    # error: [mismatched-post-init-parameter-order] "Mismatched `__post_init__` parameter order for dataclass `PartialMismatch`"
    def __post_init__(self, bar, other, /) -> None: ...

@dataclass
class UnrelatedNames:
    foo: InitVar[int]
    bar: InitVar[int]

    def __post_init__(self, x: int, y: int) -> None: ...  # ok

@dataclass
class SameOrder:
    foo: InitVar[int]
    bar: InitVar[int]

    def __post_init__(self, foo: int, bar: int, /) -> None: ...  # ok
```

## Parameter order with keyword-only and inherited fields

The generated `__init__` method passes keyword-only `InitVar` fields positionally too, in field
declaration order. Fields from a dataclass base come before the fields of the subclass:

```py
from dataclasses import dataclass, field, InitVar

@dataclass
class KeywordOnlyFirst:
    foo: InitVar[int] = field(kw_only=True)
    bar: InitVar[int]

    def __post_init__(self, foo: int, bar: int) -> None: ...  # ok

@dataclass
class KeywordOnlyFirstSwapped:
    foo: InitVar[int] = field(kw_only=True)
    bar: InitVar[int]

    # error: [mismatched-post-init-parameter-order]
    def __post_init__(self, bar: int, foo: int) -> None: ...

@dataclass
class Base:
    foo: InitVar[int]

    def __post_init__(self, foo: int) -> None: ...

@dataclass
class Child(Base):
    bar: InitVar[int]

    # error: [mismatched-post-init-parameter-order]
    def __post_init__(self, bar: int, foo: int) -> None: ...
```

## Parameter order in static methods and class methods

A static method has no bound first parameter, so its first parameter gets the first `InitVar` field.
A class method gets the class as its first argument. (`invalid-dataclass-post-init` does not yet
understand static and class methods, so it reports false positives here.)

```py
from dataclasses import dataclass, InitVar

@dataclass
class StaticMethod:
    foo: InitVar[int]
    bar: InitVar[int]

    @staticmethod
    # TODO: no error
    # error: [invalid-dataclass-post-init]
    def __post_init__(foo: int, bar: int) -> None: ...

@dataclass
class StaticMethodSwapped:
    foo: InitVar[int]
    bar: InitVar[int]

    @staticmethod
    # TODO: no `invalid-dataclass-post-init` error
    # error: [invalid-dataclass-post-init]
    # error: [mismatched-post-init-parameter-order]
    def __post_init__(bar: int, foo: int) -> None: ...

@dataclass
class ClassMethodSwapped:
    foo: InitVar[int]
    bar: InitVar[int]

    @classmethod
    # TODO: no `invalid-dataclass-post-init` error
    # error: [invalid-dataclass-post-init]
    # error: [mismatched-post-init-parameter-order]
    def __post_init__(cls, bar: int, foo: int) -> None: ...
```

## Parameter order without a generated `__init__` method

If the dataclass does not generate an `__init__` method, we do not know how `__post_init__` is
called, so we do not check the parameter names:

```py
from dataclasses import dataclass, InitVar

@dataclass(init=False)
class NoInit:
    foo: InitVar[int]
    bar: InitVar[int]

    def __post_init__(self, bar: int, foo: int) -> None: ...  # ok

@dataclass
class ExplicitInit:
    foo: InitVar[int]
    bar: InitVar[int]

    def __init__(self, foo: int, bar: int) -> None:
        self.__post_init__(bar, foo)

    def __post_init__(self, bar: int, foo: int) -> None: ...  # ok
```

## Parameter order check is independent of `invalid-dataclass-post-init`

The two rules can be enabled independently. Here, the parameter types do not match the field types,
but only `mismatched-post-init-parameter-order` is enabled:

```toml
[rules]
invalid-dataclass-post-init = "ignore"
```

```py
from dataclasses import dataclass, InitVar

@dataclass
class DifferentTypes:
    foo: InitVar[int]
    bar: InitVar[str]

    # error: [mismatched-post-init-parameter-order]
    def __post_init__(self, bar: str, foo: int) -> None: ...
```
