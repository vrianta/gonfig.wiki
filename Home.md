Welcome to the official **Gonfig** documentation.

Gonfig is a lightweight, dependency-free Go library that populates struct fields from **environment variables**, **command-line arguments**, and **default values** using struct tags. It provides a simple and type-safe way to manage application configuration while keeping your code clean and maintainable.

Whether you're building a small CLI tool or a production web service, Gonfig helps you define your entire configuration in a single Go struct.

---

# Why Gonfig?

Many applications only need a simple configuration system without introducing additional complexity.

Gonfig focuses on a small set of features that cover the majority of configuration needs:

- Environment variables for deployment
- Command-line arguments for runtime customization
- Default values for sensible fallbacks
- Required validation for mandatory configuration

Instead of maintaining separate configuration files and parsing logic, you define your application's configuration once using a Go struct.

---

# Features

- Lightweight with no external dependencies
- Configuration through familiar Go struct tags
- Load values from environment variables
- Parse command-line arguments
- Support for default values
- Validate required configuration fields
- Recursive parsing of nested structs
- Strongly typed configuration
- Simple, minimal API

---

# Tags

1. `default`
2. `env`
3. `arg`
4. `required`
5. `description` 

# Default Arguments

* `-help\--help`: Help statement is automatically generated for the configs user can access them just buy passing -help or --help flag

---

# Installation

Install Gonfig using Go modules:

```bash
go get github.com/vrianta/gonfig/v1@v1.1.0
```

Import the package:

```go
import (
    gonfig "github.com/vrianta/gonfig/v1"
)
```

---

# Quick Example

```go
package main

import (
    "fmt"

    gonfig "github.com/vrianta/gonfig/v1"
)

var Config = gonfig.New[struct {
    Host   string `env:"APP_HOST" default:"localhost"`
    Port   int    `env:"APP_PORT" default:"8080"`
    Debug  bool   `arg:"debug" default:"false" description:"Output Debug logs in console"`
    ApiKey string `env:"APP_API_KEY" required:"true"`
}](true)

func main() {
    fmt.Printf("%s:%d\n", Config.Host, Config.Port)
}
```

With this configuration:

- `Host` is loaded from `APP_HOST`
- `Port` is loaded from `APP_PORT`
- `Debug` is read from the `--debug` command-line flag
- `ApiKey` is required and must be provided

---

# How Gonfig Works

Gonfig reads exported struct fields and processes configuration tags in a fixed order:

1. Environment variables (`env`)
2. Command-line arguments (`arg`)
3. Default values (`default`)
4. Required validation (`required`)

This predictable order ensures every field receives the correct value before validation is performed.

---

# Next Steps

If you're new to Gonfig, continue with the **Installation** and **Quick Start** guides.

If you're already using Gonfig, explore the **Configuration Tags** and **API Reference** sections to learn more about the available features.