# asm2 Libraries

A collection of libraries designed to extend the capabilities of
[asm2](https://github.com/ASM2LANG/asm2) through metaprogramming,
macros, custom keywords and Go interoperability.

These libraries introduce higher-level programming features while
preserving asm2's existing syntax and compilation model.

Each library is maintained in a separate repository, allowing you to
install only the functionality your project needs.

## Available Libraries

| Library | Description |
|---|---|
| `control` | For loops, while loops, conditionals, defer, errdefer, try/catch, Option and Result |
| `errors` | Custom error types, error handlers and recovery |
| `assert` | Assertions, unit testing and test fixtures |
| `kit` | Classes, traits, threads, collections, unions and functional programming |
| `http` | HTTP clients, servers, async/await and concurrent requests |
| `json` | JSON parsing, serialization, validation and file operations |
| `pointers` | Typed references, dereferencing and pointer-like operations |
| `extensions` | Extend existing macros, defmacros and keywords |
| `asmx` | Command-line tooling, macro generation and build automation |

## Getting Started

### 1. Install the prerequisites

Make sure you have the following installed:

- [Go](https://go.dev/dl/) — use the version required by asm2's go.mod
- [Git](https://git-scm.com/)
- [asm2](https://github.com/KisuraWSP/asm2)

Clone and compile the asm2 compiler:

```bash
git clone https://github.com/KisuraWSP/asm2.git
cd asm2
go build -o lang .
```

Move the resulting executable into a directory included in your PATH.

On Windows, build it as `lang.exe`.

### 2. Initialize an asm2 project

Create a new project directory.

```bash
mkdir my-project
cd my-project

go mod init asm2

mkdir codebase
touch main.asm2
```

Your project should now look like this:

```text
my-project/
├── codebase/
├── go.mod
└── main.asm2
```

> The `asm2` Go module name is used by the libraries that import
> local Go runtime packages. If you choose a different module name,
> update their Go import paths accordingly.

### 3. Install a library

Clone the library's repository or download its source code.

```bash
git clone <library-repository-url>
```

Copy the library's `.asm2` files and any required runtime directories
into your project's `codebase/` directory.

For example, installing the control and JSON libraries should give
you the following structure:

```text
my-project/
├── codebase/
│   ├── control.asm2
│   └── json.asm2
├── go.mod
└── main.asm2
```

Some libraries rely on other libraries or Go runtime packages.

| Library | Required dependencies |
|---|---|
| `control` | None |
| `assert` | None |
| `errors` | `control.asm2` |
| `json` | `control.asm2` |
| `kit` | `kit/` Go package |
| `http` | `web/` and `kit/` Go packages |
| `pointers` | `refs/` Go package |
| `extensions` | None |
| `build` | `buildsys/` Go package |

Keep the runtime directory names unchanged when using the default
import paths.

Run the following command when your libraries introduce external
Go dependencies:

```bash
go mod tidy
```

## Your First Program

Open `main.asm2` and write:

```asm2
import "codebase/control.asm2";

var score, 0;

for!((var i, 0;), lt(i, 5), (add i, 1;), (
    add score, 10;
    say "Score:", score;
));

if!(eq(score, 50), (
    say "You win!";
));
```

Run your program:

```bash
lang run main.asm2
```

Output:

```text
Score: 10
Score: 20
Score: 30
Score: 40
Score: 50
You win!
```

You can also run your entire project directory.

```bash
lang run .
```

asm2 automatically looks for `main.asm2` inside the specified
directory.

## Using Multiple Libraries

Libraries can be combined within the same program.

### Control Flow and JSON

```asm2
import "codebase/control.asm2";
import "codebase/json.asm2";

var player, Document{};
var score, 0;

for!((var i, 0;), lt(i, 3), (add i, 1;), (
    add score, 10;
));

set player, score, "score";

catch!(output, jsonStringify(player), problem, (
    say problem;
    ret;
));

say output;
```

Output:

```json
{"score":30}
```

### Object-Oriented Programming

```asm2
import "codebase/kit.asm2";

class!(Player, (name, string; hp, int;), newPlayer, [string name], (
    push ret, Player{name:name, hp:100};
));

fn damage[Player p, int amount] -> Player (
    sub p.hp, amount;
    push ret, p;
)

var player, kit.New(newPlayer("Alex"));

method!(hit, player, @damage);

hit.Invoke(25);

var state, player.Get();
say state.hp;
```

### Asynchronous HTTP Requests

```asm2
import "codebase/http.asm2";

async!(pending, web.Get("https://example.com"));

say "Doing other work...";

await!(response, pending);

say response.Status();
say response.Body();
```

### Pointers and References

```asm2
import "codebase/pointers.asm2";

var number, 10;

addr!(ptr, int, number);

call storeAt(ptr, 100);

say number;
say deref(ptr);
```

### Unit Testing

```asm2
import "codebase/assert.asm2";

unitTest!("Addition", (
    var result, add(10, 20);
    assertEqual "10 + 20", result, 30;
));

finishTests;
```

## Recommended Project Structure

For larger projects, the following structure is recommended:

```text
my-project/
├── build/
│   └── main.asm2
├── codebase/
│   ├── control.asm2
│   ├── errors.asm2
│   ├── assert.asm2
│   ├── json.asm2
│   ├── http.asm2
│   ├── kit.asm2
│   ├── pointers.asm2
│   ├── extensions.asm2
│   ├── build.asm2
│   ├── kit/
│   ├── web/
│   ├── refs/
│   └── buildsys/
├── src/
│   ├── player.asm2
│   └── world.asm2
├── tests/
│   └── main.asm2
├── assets/
├── dist/
├── go.mod
├── go.sum
└── main.asm2
```

Import paths are relative to the file containing the import.

From `main.asm2`:

```asm2
import "codebase/control.asm2";
import "src/player.asm2";
```

From `src/player.asm2`:

```asm2
import "../codebase/control.asm2";
```

## Build System

The optional build system allows you to define your project's
build process using asm2 itself.

Create a `build/main.asm2` file.

```asm2
import "../codebase/build.asm2";

buildProject "..";

target!("check", (
    buildPlan.Lang("check", "main.asm2");
));

target!("test", (
    buildPlan.Lang("run", "tests/main.asm2");
));

program!("app", "main.asm2", "dist/app");

dependsOn "app", "check";

target!("release", (
    say "Release build completed!";
));

buildPlan.Depends("release", "test", "app");

buildDefault "app";
```

### Build Commands

| Command | Description |
|---|---|
| `lang run build` | Execute the default build target |
| `lang run build -- test` | Run the test target |
| `lang run build -- release` | Execute the release build |
| `lang run build -- --list` | List available targets |
| `lang run build -- --plan release` | Preview dependency resolution |

The build system supports:

- Custom build targets
- Dependency resolution
- Circular dependency detection
- External command execution
- Automated testing
- Multiple executable targets
- Build order previews

## asmx Command-Line Tooling

`asmx` is an optional companion CLI that provides build-script
discovery and extension macro generation.

With the asmx source installed under `cmd/asmx/`, compile it using:

```bash
go build -o asmx ./cmd/asmx
```

### Commands

```bash
# Display available commands
./asmx help

# Discover and execute the build script
./asmx build

# List build targets
./asmx build --list

# Preview a release build
./asmx build --plan release

# List macros and keywords
./asmx list codebase/control.asm2

# Generate a logging extension
./asmx wrap -mode trace codebase/control.asm2 while loggedWhile
```

## Compiling Your Program

You can compile an asm2 program directly into a native executable.

```bash
lang build -o my-program main.asm2
```

Run the executable:

```bash
./my-program
```

On Windows:

```powershell
lang build -o my-program.exe main.asm2
.\my-program.exe
```

## How It Works

asm2 transpiles its source code into Go and uses the Go toolchain
to produce native executables.

```text
Your asm2 program
        ↓
Library imports
        ↓
Macro and keyword expansion
        ↓
Generated Go source
        ↓
Go compilation
        ↓
Native executable
```

This allows these libraries to introduce additional language
abstractions, concurrency, networking and other functionality
without requiring modifications to the asm2 compiler.

Some libraries are implemented entirely in asm2, while others use
embedded Go or companion Go packages.

## Useful Commands

| Command | Purpose |
|---|---|
| `go mod init asm2` | Initialize a new project |
| `go mod tidy` | Resolve Go package dependencies |
| `lang run .` | Run the project |
| `lang check .` | Check the project for compilation errors |
| `lang transpile .` | Inspect generated Go source |
| `lang build -o app .` | Compile a native executable |
| `lang run build` | Run a custom build script |

## Project Philosophy

These libraries explore how far asm2 can be extended through
metaprogramming and interoperability.

The goal is to make building larger applications in asm2 easier
while retaining the flexibility to create your own abstractions,
syntax and programming patterns.
