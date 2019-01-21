## Tengo Objects

In Tengo, all object types implement [Object]() interface. That means 

### Object Iterface

```golang
TypeName() string
```

TypeName method should return the name of the type. Type names are not directly used by the runtime _(except when it reports a run-time error)_, but, it is generally a good idea to keep it short but distinguishable from other types.

```golang
String() string
```
String method should return a string representation of the underlying value. The value returned by String method will be used whenever string formatting for the value is required, most commonly when being converted into String value.

```golang
BinaryOp(op token.Token, rhs Object) (res Object, err error)
```

In Tengo, a type can overload binary operators (`+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `&^`, `>>`, `<<`, `>`, `>=`; _note that `<` and `<=` operators are not overloadable as they're simply implemented by switching left-hand side and right-hand side of `>`/`>=` operator_) by implementing BinaryOp method. BinaryOp method takes the operator `op` and the right-hand side object `rhs`, and, should return a resulting value `res`. 

**Error value vs runtime error**

If the method returns an error `err`, it will be treated as a run-time error, which will halt the execution (`VM.Run()`) and will return the error to the user. For example, the most runtime type implementations returns `ErrInvalidOperator` error when the given operator is not supported by the type.

You can instead return an `Error` object as its result (`res`), which is generally better as Tengo is a dynamically typed language.

```golang
IsFalsy() bool
```

```golang
Equals(o Object) bool
```

```golang
Copy() Object
```

### Runtime Types

- Primitive value types: [Int](), [String](), [Float](), [Bool](), [Char](), [Bytes]()
- Composite value types: [Array](), [Map](), [ImmutableMap]()
- Functions: [CompiledFunction](), [BuiltinFunction](), [UserFunction]()
- Iterators: [StringIterator](), [ArrayIterator](), [MapIterator](), [ImmutableMapIterator]()
- [Error]()
- [Undefined]()
- Other internal objects: [Closure](), [CompiledModule](), [Break](), [Continue](), [ReturnValue]()

### User Types

To extend 

### Callable Types

If the type implements [Callable]() interface, Tengo runtime will treat the value of such type as if it's fun

```golang
Call(args ...Object) (ret Object, err error)
```