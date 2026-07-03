This guide walks through creating your first configuration using Gonfig.

By the end of this guide, you'll know how to:

- Define a configuration struct
- Load values from environment variables
- Read command-line arguments
- Use default values
- Validate required fields

---

# Step 1: Define Your Configuration

Create a struct that represents your application's configuration.

```go
package main

import (
	gonfig "github.com/vrianta/gonfig/v1"
)

var Config = gonfig.New[struct {
	Host   string `env:"APP_HOST" default:"localhost"`
	Port   int    `env:"APP_PORT" default:"8080"`
	Debug  bool   `arg:"debug" default:"false"`
	ApiKey string `env:"APP_API_KEY" required:"true"`
}](true)
```

Each field is configured using struct tags.

| Tag | Purpose |
|------|---------|
| `env` | Read from an environment variable |
| `arg` | Read from a command-line argument |
| `default` | Use a fallback value |
| `required` | Ensure the field is populated |

---

# Step 2: Use the Configuration

Once `gonfig.New()` has been called, the configuration is ready to use.

```go
package main

import "fmt"

func main() {
	fmt.Println("Host:", Config.Host)
	fmt.Println("Port:", Config.Port)
	fmt.Println("Debug:", Config.Debug)
	fmt.Println("API Key:", Config.ApiKey)
}
```

No additional parsing is required.

---

# Step 3: Set Environment Variables

Export the environment variables before running your application.

### Linux/macOS

```bash
export APP_HOST=example.com
export APP_PORT=9000
export APP_API_KEY=my-secret-key
```

### Windows (PowerShell)

```powershell
$env:APP_HOST="example.com"
$env:APP_PORT="9000"
$env:APP_API_KEY="my-secret-key"
```

---

# Step 4: Run the Application

Run your application normally.

```bash
go run .
```

Output:

```text
Host: example.com
Port: 9000
Debug: false
API Key: my-secret-key
```

---

# Step 5: Override Values Using Command-Line Arguments

Values provided through command-line arguments override default values.

Example:

```bash
go run . --debug
```

Output:

```text
Debug: true
```

You can also provide explicit values.

```bash
go run . --debug=false
```

or

```bash
go run . --debug true
```

---

# Step 6: Default Values

If a value is not provided through an environment variable or command-line argument, Gonfig uses the value from the `default` tag.

```go
Port int `default:"8080"`
```

If `APP_PORT` is not defined, the resulting value will be:

```text
8080
```

---

# Step 7: Required Fields

Some configuration values should always be provided.

Mark them as required.

```go
ApiKey string `env:"APP_API_KEY" required:"true"`
```

If the field remains empty after processing all tags, Gonfig reports an error or panics depending on the `crashOnFail` argument passed to `gonfig.New()`.

---

# Tag Processing Order

Each field is processed in the following order:

1. Read from `env`
2. Read from `arg`
3. Apply `default`
4. Validate `required`

This ensures that default values are only used when no value has already been provided.

---

# Complete Example

```go
package main

import (
	"fmt"

	gonfig "github.com/vrianta/gonfig/v1"
)

var Config = gonfig.New[struct {
	Host   string `env:"APP_HOST" default:"localhost"`
	Port   int    `env:"APP_PORT" default:"8080"`
	Debug  bool   `arg:"debug" default:"false"`
	ApiKey string `env:"APP_API_KEY" required:"true"`
}](true)

func main() {
	fmt.Printf(
		"Server starting at %s:%d (debug=%t)\n",
		Config.Host,
		Config.Port,
		Config.Debug,
	)
}
```

Run the application:

```bash
export APP_API_KEY=my-secret-key
go run . --debug
```

Output:

```text
Server starting at localhost:8080 (debug=true)
```

---

# What's Next?

Now that you've created your first configuration, continue with the following guides:

- **Configuration Tags** – Learn how each struct tag works.
- **Environment Variables** – Load configuration from your environment.
- **Command-line Arguments** – Configure your application using CLI flags.
- **Default Values** – Provide sensible fallback values.
- **Required Fields** – Validate mandatory configuration.