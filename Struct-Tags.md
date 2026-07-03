Gonfig uses standard Go struct tags to control how values are loaded and initialized.

---

## `default`

The `default` tag defines the value used when no value is provided by any source.

```go
type Config struct {
    Host string `default:"localhost"`
    Port int    `default:"8080"`
}
```

```go
cfg := gonfig.New[Config]()

fmt.Println(cfg.Host) // localhost
fmt.Println(cfg.Port) // 8080
```

---

## Default Values

Default values are applied automatically when a new object is created.

```go
type Server struct {
    Address string `default:"127.0.0.1"`
    Port    int    `default:"3000"`
}

server := gonfig.New[Server]()
```

---

## Supported Types

The `default` tag can be used with any supported Go type.

For example:

```go
type Config struct {
    Enabled bool    `default:"true"`
    Retries int     `default:"3"`
    Timeout float64 `default:"1.5"`
}
```

---

## Nested Structs

Default values are applied recursively.

```go
type Database struct {
    Host string `default:"localhost"`
}

type Config struct {
    Database Database
}

cfg := gonfig.New[Config]()
```

The nested `Database.Host` field will be initialized with `"localhost"`.

---

## Example

```go
type App struct {
    Name    string `default:"My Application"`
    Version string `default:"1.0.0"`
    Debug   bool   `default:"false"`
}

app := gonfig.New[App]()

fmt.Println(app.Name)
fmt.Println(app.Version)
fmt.Println(app.Debug)
```

---

# Next

Continue to **Supported Types** to see which Go types Gonfig can initialize and populate.