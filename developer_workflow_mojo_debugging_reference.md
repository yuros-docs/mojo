---
date: 2026-12-24T09:00:00+07:00
title: "Mojo Debugging Reference"
group: "Developer Workflow"
sorts: 1
terms: "programming"
owner: "Lulu Sholihatul Haya"
description: "Comprehensive reference for debugging Mojo programs using mojo debug, LLDB, stack traces, VS Code integration, and platform-specific configurations."
---

## General

Mojo includes the LLDB debugger with a dedicated Mojo plugin, a `mojo debug` CLI command to launch debugging sessions, and built-in runtime support for stack traces. This reference outlines each debugging feature, its command-line options, runtime environment variables, and known limitations across platforms. For a guided introduction, refer to the official Debugging guide (examples referencing `histogram.mojo` use the sample program from that guide).

## Attribute

The `mojo debug` command operates in five primary modes:

| Command Mode | Description |
| :--- | :--- |
| `mojo debug [options] file.mojo [args]` | Builds the source file with `-O0` and full debug info, then starts a debugging session. |
| `mojo debug [options] program [args]` | Debugs an already compiled executable binary. |
| `mojo debug [options] --pid PID` | Attaches the debugger to a running process using its Process ID. |
| `mojo debug [options] --process-name NAME` | Attaches the debugger to a running process by name or file path. |
| `mojo debug` | Starts an interactive LLDB prompt without a target program. |

**Key Options:**
* `--X ARG`: Passes `ARG` directly to LLDB. Repeat the flag for each argument.
* `--vscode`: Launches the debugging session inside a running VS Code window via the Mojo extension.
* `--pid PID`: Attaches to the specified process ID.
* `--process-name NAME`: Attaches to the process matching the specified name or path.

Options must be placed **before** the file or program name; arguments placed **after** it are passed to the target program.

**Debug Information Levels (`mojo build`, `mojo run`, `mojo debug`):**
* `-g0`, `--debug-level=none` *(default for non-debug builds)*: No debug info; provides function names in crash traces for frames retained by the optimizer.
* `-g1`, `--debug-level=line-tables`: Line tables; provides file names and line numbers in crash traces.
* `-g`, `-g2`, `--debug-level=full` *(default for `mojo debug file.mojo`)*: Full debug info; provides line numbers, variable values, and types in the debugger.

**Environment Variables:**
* `MODULAR_DEBUG`: Comma-separated list enabling runtime debugging features (`stack-trace-on-error` [off by default], `stack-trace-on-crash` [on by default]).
* `MODULAR_CACHE_DIR`: Path to the compilation cache directory.
* `LLVM_SYMBOLIZER_PATH`: Path to `llvm-symbolizer` for resolving function names and line numbers in stack traces.

## Example

Below are practical code snippets demonstrating common Mojo debugging workflows.

### code snipet 1

Running LLDB commands non-interactively in batch mode using `--X` with `-b` and `-o` flags:

```bash
mojo debug --X -b --X -o --X "b histogram.mojo:25" --X -o --X run \
  --X -o --X "v pixels" --X -o --X kill histogram.mojo
```

### code snipet 2

Adding a programmatic breakpoint guarded by a compile-time define so normal production builds remain unaffected:

```mojo
from std.sys import is_defined

def bin_index(value: UInt8, bin_count: Int) -> Int:
    var index = Int(value) * bin_count // 256
    comptime if is_defined["BREAK_ON_BAD_BIN"]():
        if index >= bin_count:
            breakpoint()
    return index
```

```bash
mojo debug -D BREAK_ON_BAD_BIN histogram.mojo
```

### code snipet 3

Enabling stack traces for unhandled errors in `main()` using `MODULAR_DEBUG`:

```bash
MODULAR_DEBUG=stack-trace-on-error mojo run histogram.mojo
```

### code snipet 4

Setting a breakpoint with an ignore count and breaking on raised errors in LLDB:

```lldb
breakpoint set -f histogram.mojo -l 25 -i 4
breakpoint set -E mojo
```

### code snipet 5

Running a Docker container with the required privileges for LLDB launching and attaching, or disabling ASLR inside LLDB:

```bash
docker run --cap-add=SYS_PTRACE --security-opt seccomp=unconfined -it <image_name>
```

```lldb
settings set target.disable-aslr false
run
```

## Security and Privacy

* **Container Privileges & Kernel Security:** Attaching LLDB or launching processes inside Linux Docker containers triggers `personality set failed` or `ptrace_scope` errors by default due to kernel security restrictions. Granting `--cap-add=SYS_PTRACE` and `--security-opt seccomp=unconfined` lowers container isolation and should only be used in local development environments, never in production.
* **Disabling ASLR:** Running `settings set target.disable-aslr false` allows launching in restricted containers without relaxing `seccomp` or `ptrace` rules, while keeping Address Space Layout Randomization active.
* **Programmatic Breakpoints in Production:** Calling `breakpoint()` without an attached debugger crashes the program. Always guard programmatic breakpoints with `comptime if is_defined["..."]():` to prevent accidental crashes or denial-of-service in release builds.

## Technical Summary

* **Optimization & Inlining:** Optimization levels `-O1` through `-O3` (default `-O3`) inline functions, causing breakpoints on inlined functions (e.g., `b bin_index`) to never resolve. Always compile with `-O0` when debugging pre-built binaries.
* **Crash & Error Traces:** Crash traces trigger automatically on `SIGSEGV`, `SIGABRT`, and `abort()`. Error traces are captured when the `Error` object is constructed: string literals (`Error("msg")`) and multi-argument calls (`Error("msg: ", line)`) collect traces, whereas concatenated strings (`Error("msg: " + line)`) do not.
* **`MODULAR_DEBUG` Behavior:** Only supports enabling features via comma-separated entries. It has no flag to disable features, and unrecognized spellings (such as underscore variants `stack_trace_on_error`) trigger a warning and are ignored.
* **LLDB Value Display & Lifetimes:** The Mojo plugin formats `Struct`, `List`, `Dict`, `String`, `SIMD`, and scalar types (`Int`, `Float64`, `Bool`). `Optional`, `Variant`, and `String` inside a `Tuple` expose internal storage fields. Mojo destroys values immediately after their last use; afterward, `v` reports `<variable not available>`.
* **Expression Evaluator Limits:** Both `v` (frame variable) and `p` (expression) support field paths (e.g., `hist.bins`), but do **not** support arithmetic, function calls, or subscripts (e.g., `pixels[1]`). Breakpoint conditions use the same evaluator and stop at the first hit if evaluation fails.
* **Stack Frame Details:** JIT-compiled `.mojo` files carry a `JIT(...)` prefix and include compiler-generated arguments (`__error__`, `__result__`). `bt` continues past `main()` into runtime frames; use `bt N` to limit output. `finish` does not display the return value.
* **VS Code Integration:** Commands prefixed with `:` in the Debug Console run directly as LLDB commands (e.g., `:v`, `:bt`). Two startup errors regarding `lldbDataFormatters.py` and `mlirDataFormatters.py` are expected and do not affect the session.
* **Compilation Cache:** The cache may reuse an earlier build if code differs only in blank lines or directory path, reporting outdated file paths and line numbers. Set `MODULAR_CACHE_DIR` to an empty directory to force a clean build.

## Spesifications

* **Underlying Debugger:** LLDB with Mojo plugin integration.
* **Symbolizer Requirement:** `llvm-symbolizer` (included in the Mojo environment and exposed on `PATH` via `pixi run`).
* **Default Build Mode for `mojo debug file.mojo`:** Optimization `-O0` with full debug information (`-g2` / `--debug-level=full`).
* **Default Build Mode for `mojo build` / `mojo run`:** Optimization `-O3` with no debug information (`-g0` / `--debug-level=none`).
* **Error Exit Code:** Unhandled errors in `main()` terminate the process with exit status `1`.
* **Linux Shared Library Dependency:** `mojo-lldb` requires `libncurses.so.6` (`libncurses6` package on Ubuntu).

## Compability

| Technology / Platform | Compatibility & Support Notes |
| :--- | :--- |
| **Linux (Bare Metal / VM)** | Full support for `mojo debug`, crash traces, and error traces from the error site to `main()`. Requires `libncurses6` (`libncurses.so.6`). |
| **Linux (Docker Container)** | Requires `--cap-add=SYS_PTRACE --security-opt seccomp=unconfined` for full LLDB launch/attach, or `settings set target.disable-aslr false` before `run`. |
| **macOS** | `mojo build` stores debug info in temporary files that are deleted post-build (source lines are missing); use `mojo debug file.mojo` instead. Error traces stop inside the standard library before reaching user code. |
| **VS Code (Mojo Extension)** | Supported via `mojo debug --vscode`. Uses the Debug Console with `:` prefix for LLDB commands. Subscripts in expressions may print a crash report without terminating the session. |
| **Mojo `Optional`, `Variant`, `Tuple(String)`** | Partial display support in LLDB; outputs internal storage fields instead of formatted values. |
| **Mojo `Struct`, `List`, `Dict`, `String`, `SIMD`** | Full formatted display support in LLDB `v` (`frame variable`) output. |

## Reference

- Modular. (2026). *Mojo debugging reference*. Modular Docs. https://docs.modular.com/mojo/tools/debugging-reference/
- Modular. (2026). *Debugging with Mojo*. Modular Docs. https://docs.modular.com/mojo/tools/debugging/