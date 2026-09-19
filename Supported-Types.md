Gonfig supports most built-in Go primitive types and a few special types when parsing values from `default`, `env`, and `arg` tags.

The same type support applies to all value sources.

---

# String

```go
type Config struct {
    Host string `default:"localhost"`
}
```

---

# Boolean

```go
type Config struct {
    Debug bool `default:"true"`
}
```

Accepted values are those supported by `strconv.ParseBool`.

Examples:

- `true`
- `false`
- `1`
- `0`
- `t`
- `f`

---

# Signed Integers

Supported types:

- `int`
- `int8`
- `int16`
- `int32`
- `int64`

Example:

```go
type Config struct {
    Port int `default:"8080"`
}
```

Overflow is detected and reported as an error.

---

# Unsigned Integers

Supported types:

- `uint`
- `uint8`
- `uint16`
- `uint32`
- `uint64`

Example:

```go
type Config struct {
    Workers uint `default:"8"`
}
```

Overflow is detected and reported as an error.

---

# Floating Point Numbers

Supported types:

- `float32`
- `float64`

Example:

```go
type Config struct {
    Rate float64 `default:"3.14"`
}
```

Overflow is detected and reported as an error.

---

# `time.Duration`

`time.Duration` is supported as a special case.

Example:

```go
type Config struct {
    Timeout time.Duration `default:"30s"`
}
```

Valid duration formats are those accepted by `time.ParseDuration`.

Examples:

```text
500ms
5s
1m
10m30s
2h
```

---

# Nested Structs

Nested structs are parsed recursively.

```go
type Database struct {
    Host string `default:"localhost"`
    Port int    `default:"5432"`
}

type Config struct {
    Database Database
}
```

Each nested field is processed using the same rules as the parent struct.

---

# Pointer Types

Pointers to the supported scalar types are supported. Gonfig allocates a
pointer when a value is supplied by `env`, `arg`, or `default`. An unset
pointer remains nil.

```go
type Config struct {
    Host  *string `env:"APP_HOST" default:"localhost"`
    Port  *int    `default:"8080"`
    Debug *bool   `default:"true"`
}
```

---

# Unsupported Types

The following types are **not currently supported**:

- Arrays
- Slices
- Maps
- Interfaces
- Channels
- Functions
- Complex numbers

Using unsupported types with `default`, `env`, or `arg` tags will result in an error.

---

# Summary

| Type | Supported |
|------|-----------|
| string | ✅ |
| bool | ✅ |
| int, int8, int16, int32, int64 | ✅ |
| uint, uint8, uint16, uint32, uint64 | ✅ |
| float32, float64 | ✅ |
| time.Duration | ✅ |
| Nested structs | ✅ |
| Arrays | ❌ |
| Slices | ❌ |
| Maps | ❌ |
| Pointers to supported scalar types | ✅ |
| Interfaces | ❌ |

---

# Next

Continue to **Examples** to learn how Gonfig can initialize structs in different parts of your application.