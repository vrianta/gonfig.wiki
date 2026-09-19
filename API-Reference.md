# API Reference

This page documents the public API exposed by Gonfig v1.1.1.1.

## Overview

Gonfig populates exported fields in Go structs from environment variables, command-line arguments, and default values. Configuration is controlled with struct tags.

Import the v1 package with:

```go
import gonfig "github.com/vrianta/gonfig/v1"
```

The package name is `structparser`, so using the `gonfig` import alias is recommended in application code.

## New

Creates a new configuration value, applies its tags, and returns the value.

```go
cfg := gonfig.New[Config](false)
```

Signature:

```go
func New[T any](crashOnFail bool) T
```

`crashOnFail` controls behavior when a required field is missing. When it is `true`, Gonfig panics unless help output was requested. When it is `false`, `New` returns the zero or partially populated value; use `Parse` when the error must be inspected.

Example:

```go
type Config struct {
    Host string `env:"APP_HOST" default:"localhost"`
    Port int    `env:"APP_PORT" default:"8080"`
}

cfg := gonfig.New[Config](false)
```

## Parse

Populates an existing pointer to a struct and returns that pointer.

```go
cfg := &Config{}
parsed, err := gonfig.Parse(cfg, false)
if err != nil {
    log.Fatal(err)
}
_ = parsed
```

Signature:

```go
func Parse[T any](ctx *T, crashOnFail bool) (*T, error)
```

`ctx` must be a non-nil pointer to a struct. Passing a nil pointer, a pointer to a non-struct, or a struct containing an unexported field returns an error. Nested structs are processed recursively. Invalid source values are skipped by the current parser; use validation and required fields to detect missing values.

When `crashOnFail` is `true`, a missing required value causes a panic. Otherwise, `Parse` returns an error.

## ParseOSArgs

Scans `os.Args` and caches command-line options for subsequent parsing.

```go
func ParseOSArgs()
```

Most applications do not need to call this directly because `Parse` initializes the argument cache on demand. Supported forms include:

```text
--port=8080
-port=8080
--port 8080
-port 8080
--debug
```

A flag without a value is treated as the boolean value `true`. Arguments that do not begin with `-` are ignored.

## Struct Tags

### `env`

Reads a value from the named environment variable.

```go
Host string `env:"APP_HOST"`
```

Empty or unset environment variables are skipped. Supported field types are strings, booleans, signed and unsigned integers, `float32`, `float64`, `time.Duration`, and pointers to those types.

### `arg`

Reads a value from a command-line option. The tag value is the option name without leading dashes.

```go
Port  int  `arg:"port"`
Debug bool `arg:"debug"`
```

Both `--port=8080` and `--port 8080` are supported. Boolean options may be written as `--debug`.

### `default`

Provides a fallback value when the field was not populated by `env` or `arg`.

```go
Host string `default:"localhost"`
```

Supported field types are strings, booleans, signed and unsigned integers, `float32`, `float64`, `time.Duration`, and pointers to those types. Duration values use Go duration syntax such as `30s` or `5m`.

### `required`

Requires the field to be non-zero after parsing.

```go
APIKey string `env:"APP_API_KEY" required:"true"`
```

The tag's presence enables validation; both `required:"true"` and `required:""` are recognized. A missing required value returns an error, or panics when `crashOnFail` is `true`.

### `description`

Adds descriptive text to the help output for a field.

```go
Host string `env:"APP_HOST" description:"Server host address"`
```

## Processing Order

For each exported, non-struct field, Gonfig applies sources in this order:

1. `env`
2. `arg`
3. `default`
4. `required` validation

Nested structs are processed recursively. Pointer fields are allocated when a value is supplied by `env`, `arg`, or `default`; an unset pointer remains nil.

## Help Output

Passing `-help` or `--help` prints a table containing field names, argument names, environment variable names, defaults, required status, and descriptions.

```shell
./app --help
```

Help output is generated during `Parse` or `New` and is written to standard output.

## Error Handling

Use `Parse` when startup code should handle errors explicitly:

```go
cfg := &Config{}
if _, err := gonfig.Parse(cfg, false); err != nil {
    log.Fatal(err)
}
```

Use `New` with `crashOnFail` set to `true` for fail-fast initialization:

```go
cfg := gonfig.New[Config](true)
```

Errors can occur when the input is invalid, a field is unexported, or a required field remains zero-valued.

## Complete Example

```go
package main

import (
    "fmt"

    gonfig "github.com/vrianta/gonfig/v1"
)

type Config struct {
    Host    string `env:"APP_HOST" arg:"host" default:"localhost" description:"Server host"`
    Port    int    `env:"APP_PORT" default:"8080" description:"Server port"`
    Debug   bool   `arg:"debug" default:"false"`
    APIKey  string `env:"APP_API_KEY" required:"true"`
}

func main() {
    cfg := &Config{}
    if _, err := gonfig.Parse(cfg, false); err != nil {
        panic(err)
    }

    fmt.Println(cfg.Host, cfg.Port, cfg.Debug)
}
```

## Version

This reference describes the v1.1.1.1 API. The module path is:

```text
github.com/vrianta/gonfig/v1
```
