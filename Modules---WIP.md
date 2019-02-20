## Types of Modules

### User Modules

```golang
mod1 := import("mod1")           // load from "./mod1.tengo"
mod2 := import("../mod2.tengo")  // load from "../mod2.tengo"
```

- Must be a valid file path.
- Relative path is resolved from the current working directory.
- `.tengo` extension is optional.


### Builtin Modules

_These were previously known as standard library/modules._

```golang
var1 := os.getenv("VAR1")
```

- Builtin modules are used without `import` expression.
