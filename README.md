# intelli-mcp 🚀

**The Type-Safe Bridge for AI-Driven Go Development.**

`intelli-mcp` is a lightweight Go library designed to eliminate AI hallucinations during "vibecoding" sessions. It automatically scans your project's folders and exposes your **Structs, Interfaces, and Types** to AI agents (Claude Code, Cursor, Windsurf, Copilot) using the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/).

---

## 🧐 The Usecase: Ending the "Fix-it" Loop

When coding with AI, the LLM often guesses field names (e.g., using `AccountID` instead of `ID`) or invokes non-existent methods. You then have to run tests, wait for failure, and paste the error back for the AI to fix it.

**`intelli-mcp` solves this by:**
1.  **Granting Real-Time Vision:** The AI "sees" your exact type system via the MCP server before it writes a single line of code.
2.  **Mapping Dependencies:** It exposes how structs relate and which interfaces they satisfy.
3.  **Preserving Context:** Instead of flooding the prompt with entire files, the AI surgically requests the definitions of the specific types it is currently working with.

---

# 🛠 Step-by-Step Setup

## 1. Install the Library
Add the dependency to your Go project:
```bash
go get [github.com/YOUR_GITHUB_USERNAME/intelli-mcp](https://github.com/YOUR_GITHUB_USERNAME/intelli-mcp)
```

## 2. Create your MCP Entrypoint
Create a small utility file, for example at cmd/intelli/main.go. This serves as the communication bridge.

```go
package main

import (
	"log"
	"[github.com/YOUR_GITHUB_USERNAME/intelli-mcp](https://github.com/YOUR_GITHUB_USERNAME/intelli-mcp)"
)

func main() {
	// Initialize intelli-mcp to watch your type-heavy directories
	server := intelli.NewServer(intelli.Config{
		ScanDirs: []string{"./internal/models", "./api/v1"},
	})

	log.Println("intelli-mcp server starting...")
	if err := server.Serve(); err != nil {
		log.Fatalf("MCP server failed: %v", err)
	}
}
```

## 3. Connect your AI Agent
Configure your IDE or Agent to use this server. Add this to your project's .mcp.json or your global agent configuration:

```JSON
{
  "mcpServers": {
    "intelli-mcp": {
      "command": "go",
      "args": ["run", "./cmd/intelli/main.go"]
    }
  }
}
```
## 4. 🚀 How to Release to pkg.go.dev
Go packages are distributed via Git tags. Follow these steps to make intelli-mcp public:

Commit your code: Ensure your go.mod path matches your GitHub URL.

#### Tag a Version:
```bash
git tag v0.1.0
git push origin v0.1.0
```

#### Index the Package: Trigger the Go Proxy to index your library:

```Bash
GOPROXY=proxy.golang.org go list -m [github.com/YOUR_GITHUB_USERNAME/intelli-mcp@v0.1.0](https://github.com/YOUR_GITHUB_USERNAME/intelli-mcp@v0.1.0)
View Documentation: Your library will appear shortly at https://pkg.go.dev/github.com/YOUR_GITHUB_USERNAME/intelli-mcp.
```

# ✨ Key Features
Zero-Config AST Scanning: Parses Go source code directly to find exported members without needing to compile or run the full app.

Comment-to-Context: Automatically sends your GoDoc comments to the AI so it understands the constraints and logic of your fields.

Interface Analysis: Helps the AI understand which methods are required to satisfy your project's interfaces.

JSON Schema Generation: Converts complex Go structs into a format that LLMs can reason about perfectly.

## Tools

`list`
- Description: Returns a list of all exported `tyoes`, `structs` and `interfaces` in a given package or directory.
- Use Case: When the Agent starts a task, it calls this to see what building blocks are available.

`describe_type`
- Description: Provides the full definition of a specific type, including field names, types, JSON tags, and GoDoc comments.
- Arguments: typeName (string)
- Example Response:
```json
  {
  "type": "struct",
  "name": "CreateUserRequest",
  "docs": "Used for the POST /users endpoint. Validated via middleware.",
  "fields": [
    {
      "name": "Email",
      "type": "string",
      "tags": "json:\"email\" validate:\"required,email\"",
      "comment": "Must be a valid corporate email address."
    }
  ]
}
```

`describe_struct`
- Description: Shows which structs implement a specific interface.
- Use Case: If the AI is told to "Use the Logger," it can find which concrete struct satisfies that interface.

`describe_interface`
- Description: Provides the full declaration of a specific interface.
- Arguments: interfaceName (string)

`find_implementations`
- Description: Shows which structs implement a specific interface.
- Use Case: If the AI is told to "Use the Logger," it can find which concrete struct satisfies that interface.
