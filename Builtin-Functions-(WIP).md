# Builtin Functions

## print

Prints a string representation of the given variable to the standard output.

```golang
v := [1, 2, 3]
print(v)  // "[1, 2, 3]"
```

## len

Returns the number of elements if the given variable is array, string, map, or module map.

```golang
v := [1, 2, 3]
l := len(v) // l == 3
```

## copy

Creates a copy of the given variable. `copy` function calls `Object.Copy` interface method, which is expected to return a deep-copy of the value it holds.

```golang
v1 := [1, 2, 3]
v2 := v1
v3 := copy(v1)
v1[1] = 0
print(v2[1]) // "0"; 'v1' and 'v2' referencing the same array
print(v3[1]) // "2"; 'v3' not affected by 'v1'
```

## append

## string

## int

## bool

## float

## char

## is_string

## is_int

## is_bool

## is_float

## is_char

## is_error

## is_undefined