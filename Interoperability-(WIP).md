## Tengo Objects

In Tengo, all object types implement [Object]() interface.

- Primitive value types: [Int](), [String](), [Float](), [Bool](), [Char](), [Bytes]()
- Composite value types: [Array](), [Map](), [ImmutableMap]()
- Functions: [CompiledFunction](), [BuiltinFunction](), [UserFunction]()
- Iterators: [StringIterator](), [ArrayIterator](), [MapIterator](), [ImmutableMapIterator]()
- [Error]()
- [Undefined]()
- Other internal objects: [Closure](), [CompiledModule](), [Break](), [Continue](), [ReturnValue]()

### Object Iterface

```golang
TypeName() string
```

TypeName method should return the name of the type. Type names are not directly used by the Tengo runtime _(except when it reports a run-time error)_.

```golang
String() string
```

String method should return a string representation of the underlying value. The main use cases for String method is when the value is being converted to String value.

```golang
BinaryOp(op token.Token, rhs Object) (res Object, err error)
```

```golang
IsFalsy() bool
```

```golang
Equals(o Object) bool
```

```golang
Copy() Object
```



### User Types

To extend 

### Callable Types

If the type implements [Callable]() interface, Tengo runtime will treat the value of such type as if it's fun
