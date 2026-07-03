This guide explains how to install Gonfig and add it to your Go project.

---

# Requirements

Before installing Gonfig, ensure you have:

- Go 1.18 or later (Generics support is required)
- Go Modules enabled

You can verify your Go installation by running:

```bash
go version
```

---

# Installing Gonfig

Install the latest version using Go Modules:

```bash
go get github.com/vrianta/gonfig/v1
```

This command downloads the package and adds it to your project's `go.mod` file.

---

# Importing Gonfig

Import the package into your Go application:

```go
import (
    gonfig "github.com/vrianta/gonfig/v1"
)
```

You can use any import alias, but `gonfig` is recommended for consistency throughout the documentation.

---

# Verifying the Installation

Create a simple Go program to verify everything is working correctly.

```go
package main

import (
    "fmt"

    gonfig "github.com/vrianta/gonfig/v1"
)

var Config = gonfig.New[struct {
    Name string `default:"Gonfig"`
}](true)

func main() {
    fmt.Println(Config.Name)
}
```

Run the program:

```bash
go run .
```

Output:

```text
Gonfig
```

If you see the output above, Gonfig has been installed successfully.

---

# Updating Gonfig

To update to the latest release, run:

```bash
go get -u github.com/vrianta/gonfig/v1
```

Then tidy your module dependencies:

```bash
go mod tidy
```

---

# Troubleshooting

## Package Not Found

If Go cannot find the package, make sure you are inside a Go module.

Initialize one if necessary:

```bash
go mod init github.com/yourusername/your-project
```

Then install Gonfig again.

---

## Go Version Too Old

Gonfig uses Go generics, which require Go 1.18 or newer.

Check your version:

```bash
go version
```

Upgrade Go if your version is older than 1.18.

---

## Module Not Updated

If your project still cannot find Gonfig after installation, run:

```bash
go mod tidy
```

This synchronizes your module dependencies.

---

# Next Steps

Now that Gonfig is installed, continue with the **Quick Start** guide to create your first configuration using environment variables, command-line arguments, and default values.