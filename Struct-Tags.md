Struct tags are the primary way to control how Gonfig populates your struct.

They allow you to define:

- Configuration keys
- Default values
- Environment variable names
- Command-line arguments
- Required fields
- Description of the vriable

Gonfig reads these tags automatically and applies them in the correct order.

---

# Available Tags

| Tag | Description |
|------|-------------|
| `default` | Default value when nothing else provides one. |
| `env` | Environment variable name. |
| `arg` | Command-line argument name. |
| `required` | Marks a field as required. |
| `description` | Description of the variable |

---

# default

Provides a default value for the field.
The value is applied when no configuration, environment variable, or command-line argument provides a value.

```go
type Config struct {
    Host string `default:"localhost"`
    Port int    `default:"8080"`
}
```

Result:

```go
Config{
    Host: "localhost",
    Port: 8080,
}
```

---

# env

Maps a field to an environment variable.

```go
type Config struct {
    Host string `env:"APP_HOST"`
    Port int    `env:"APP_PORT"`
}
```

Environment:

```bash
export APP_HOST=localhost
export APP_PORT=8080
```

Result:

```go
Config{
    Host: "localhost",
    Port: 8080,
}
```

---

# arg

Maps a field to a command-line argument.

```go
type Config struct {
    Host string `arg:"host"`
    Port int    `arg:"port"`
}
```

Run:

```bash
app --host=localhost --port=8080
```

Result:

```go
Config{
    Host: "localhost",
    Port: 8080,
}
```

---

# required

Marks a field as required.

If the field remains unset after all value sources have been processed, Gonfig returns an error.

```go
type Config struct {
    APIKey string `required:"true"`
}
```

If no value is provided:

```
required field "APIKey" is missing
```

---

# description

Maps a field to a command-line argument.

```go
type Config struct {
    Host string `arg:"host" description:"Host of the server"`
    Port int    `arg:"port" description:"port for the server"`
}
```

RUN: 
```bash
app --help
```

Result:

Maps a field to a command-line argument.

```go
type Config struct {
    Host string `arg:"host" description:"Host of the server"`
    Port int    `arg:"port" description:"port for the server"`
}
```

RUN: 
```bash
app --help
```

Result:

| FIELD | FLAG | ENV VAR | DEFAULT | REQUIRED | DESCRIPTION |
|---|---|---|---|---|---|
| Host | --host | - | - | false | Host of the server |
| Port | --port | - | - | false | port for the server |

---

# Combining Tags

Tags are designed to work together.

```go
type Config struct {
    Host string `env:"APP_HOST" arg:"host" default:"localhost"`
    Port int    `env:"APP_PORT" arg:"port" default:"8080"`
}
```

Gonfig checks every available source until a value is found.

---

# Multiple Tags with Required

```go
type Config struct {
    APIKey string `env:"API_KEY" arg:"api-key" required:"true"`
}
```

If the value exists in either:

- Environment variables
- Command-line arguments

the field is populated successfully.

Otherwise, Gonfig returns an error because the field is required.

---

# Nested Structs

Tags work the same way inside nested structs.

```go
type Database struct {
    Host string `default:"localhost"`
    Port int    `default:"5432"`
}

type Config struct {
    Database Database
}
```

Nested structs are processed recursively.

---

# Supported Tag Combinations

```go
type Config struct {
    Name string `default:"Guest"`

    Host string `env:"APP_HOST"`

    Port int `arg:"port"`

    APIKey string `required:"true"`

    URL string

    Username string `env:"DB_USER"`

    Password string `env:"DB_PASS" required:"true"`

    Timeout int `default:"30" arg:"timeout"`

    Address string `default:"localhost"`

    Token string `env:"TOKEN" arg:"token" required:"true"`
}
```

Any combination of supported tags may be used on the same field.

---

# Tag Processing

For each field, Gonfig processes tags in the following order:

1. `default`
2. `env`
3. `arg`
4. `required`
5. `description` 

Each step may overwrite the previous value.

This allows sensible defaults while still giving higher-priority sources the ability to override them.

---

# Example

```go
type Config struct {
    Host string `default:"localhost" env:"HOST" arg:"host"`
    Port int    `default:"8080" env:"PORT"`
}
```

Given:

```bash
export HOST=production.example.com
```

Running:

```bash
app --host=127.0.0.1
```

Produces:

```go
Config{
    Host: "127.0.0.1",
    Port: 8080,
}
```

The default value is applied first, the environment variable overrides it, and the command-line argument overrides the environment variable.