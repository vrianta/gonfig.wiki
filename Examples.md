This page demonstrates common ways to use Gonfig in real-world applications.

Although Gonfig is primarily designed for configuration management, it can also be used to initialize **any Go struct** with sensible defaults, environment variables, command-line arguments, and validation.

---

# Application Configuration

The most common use case is managing application configuration.

```go
var Config = gonfig.New[struct {
    Host   string `env:"APP_HOST" default:"localhost"`
    Port   int    `env:"APP_PORT" default:"8080"`
    Debug  bool   `arg:"debug" default:"false"`
}](true)
```

This pattern works well for:

- Web servers
- REST APIs
- CLI applications
- Background workers
- Microservices

---

# Creating Objects with Default Values

Gonfig can initialize ordinary structs with default values.

```go
user := gonfig.New[struct {
    Name     string `default:"Guest"`
    Age      int    `default:"18"`
    Country  string `default:"India"`
    Verified bool   `default:"false"`
}](true)

fmt.Println(user.Name)
```

No environment variables or command-line arguments are required.

This makes Gonfig useful as a lightweight object initializer.

---

# Creating Objects During Runtime

Objects do not have to be created globally.

They can be initialized anywhere in your application.

```go
func NewGuestUser() User {
    return gonfig.New[User](true)
}
```

Or inside a function:

```go
settings := gonfig.New[Settings](true)
```

This is useful when objects depend on runtime conditions.

---

# Global Objects

Objects can also be initialized as package-level variables.

```go
var DefaultUser = gonfig.New[User](true)

var DefaultSettings = gonfig.New[Settings](true)
```

The objects are available throughout the application.

---

# Environment Variable Based Objects

Populate a struct directly from environment variables.

```go
type Database struct {
    Host     string `env:"DB_HOST"`
    Port     int    `env:"DB_PORT"`
    Username string `env:"DB_USER"`
    Password string `env:"DB_PASSWORD"`
}

var DatabaseConfig = gonfig.New[Database](true)
```

---

# Command-Line Objects

Read values directly from command-line arguments.

```go
type Options struct {
    Input  string `arg:"input"`
    Output string `arg:"output"`
    Force  bool   `arg:"force"`
}

var CLI = gonfig.New[Options](true)
```

Example:

```bash
myapp --input=input.txt --output=output.txt --force
```

---

# Combining Multiple Sources

A field can use environment variables, command-line arguments, and default values together.

```go
type Server struct {
    Host string `env:"APP_HOST" arg:"host" default:"localhost"`
    Port int    `env:"APP_PORT" arg:"port" default:"8080"`
}
```

Gonfig processes each field in this order:

1. Environment Variable
2. Command-line Argument
3. Default Value
4. Required Validation

---

# Nested Structures

Gonfig recursively initializes nested structs.

```go
type Database struct {
    Host string `default:"localhost"`
    Port int    `default:"5432"`
}

type Server struct {
    Port int `default:"8080"`
}

type Config struct {
    Database Database
    Server   Server
}

var App = gonfig.New[Config](true)
```

---

# Required Fields

Ensure important values are always provided.

```go
type Credentials struct {
    APIKey string `env:"API_KEY" required:"true"`
}

var Auth = gonfig.New[Credentials](true)
```

If `API_KEY` is not available, Gonfig reports an error (or panics when `crashOnFail` is `true`).

---

# Feature Flags

Feature flags become easy to manage.

```go
type Features struct {
    Debug     bool `default:"false"`
    EnableLog bool `default:"true"`
}

var Flags = gonfig.New[Features](true)
```

---

# Working with Durations

Gonfig supports `time.Duration`.

```go
type Server struct {
    ReadTimeout  time.Duration `default:"30s"`
    WriteTimeout time.Duration `default:"1m"`
}

var Config = gonfig.New[Server](true)
```

---

# Independent Objects

Different packages can initialize their own objects independently.

```go
var Database = gonfig.New[DatabaseConfig](true)

var Cache = gonfig.New[CacheConfig](true)

var Server = gonfig.New[ServerConfig](true)
```

There is no requirement to maintain a single global configuration object.

---

# Testing

Default values make it easy to create test objects.

```go
user := gonfig.New[struct {
    Name string `default:"Test User"`
    Role string `default:"admin"`
}](true)
```

This reduces boilerplate in unit tests while keeping object initialization consistent.

---

# When to Use Gonfig

Gonfig is useful whenever you need to initialize exported Go structs.

Typical use cases include:

- Application configuration
- CLI applications
- Default object initialization
- Feature flags
- Database settings
- HTTP server settings
- Test fixtures
- Runtime object creation
- Environment-driven objects