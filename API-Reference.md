This page documents the public API exposed by Gonfig.

---

## Overview

Gonfig is intentionally small. Most applications only need a few functions to create and populate structs from different sources.

---

## New

Creates a new instance of a struct and applies default values.

```go
cfg := gonfig.New[Config]()
```

Returns:

```go
*Config
```

### Example

```go
type Config struct {
    Host string `default:"localhost"`
    Port int    `default:"8080"`
}

cfg := gonfig.New[Config]()

fmt.Println(cfg.Host)
fmt.Println(cfg.Port)
```

---

## Load

Loads values into an existing struct.

```go
err := gonfig.Load(cfg)
```

This function reads configured sources and populates matching fields.

Returns an error if loading fails.

---

## MustLoad

Same as `Load`, but panics if an error occurs.

```go
gonfig.MustLoad(cfg)
```

Useful during application startup.

---

## Parse

Creates a new struct and loads values.

```go
cfg, err := gonfig.Parse[Config]()
```

Equivalent to:

```go
cfg := gonfig.New[Config]()
err := gonfig.Load(cfg)
```

---

## MustParse

Same as `Parse`, but panics on error.

```go
cfg := gonfig.MustParse[Config]()
```

Ideal for small applications and CLI tools.

---

## RegisterSource

Registers a custom configuration source.

```go
gonfig.RegisterSource(source)
```

Sources are queried in registration order.

---

## RegisterDecoder

Registers a decoder for custom types.

```go
gonfig.RegisterDecoder(decoder)
```

Useful for types such as:

- URLs
- UUIDs
- IP addresses
- Decimal types
- Custom enums

---

## Validate

Runs validation without loading new values.

```go
err := gonfig.Validate(cfg)
```

Returns an error if validation fails.

---

## Reset

Resets a struct back to its default values.

```go
gonfig.Reset(cfg)
```

---

## Clone

Creates a deep copy of a configuration object.

```go
copy := gonfig.Clone(cfg)
```

---

# Error Handling

Most functions return an error.

```go
cfg, err := gonfig.Parse[Config]()
if err != nil {
    log.Fatal(err)
}
```

Applications that prefer fail-fast startup can use the `Must*` variants.

---

# Generic Support

All public APIs use Go generics.

```go
cfg := gonfig.New[Config]()
```

No reflection is required by the caller.

---

# Thread Safety

Creating new configuration objects is safe for concurrent use.

Mutating the same configuration instance from multiple goroutines should be synchronized by the application.

---

# Next

Continue with the **Tags** documentation to learn how struct tags control loading, defaults, validation, and behavior.