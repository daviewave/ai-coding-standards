# Bash and POSIX shell

## Make the execution order visible

Start with the interpreter declaration. Define argument validation and major steps above `main`. Define `main` last and finish an executable script with `main "$@"` to forward the original arguments. Bash's `exec` expects an external command and cannot invoke a shell function.

Use one call per step. Check failures before proceeding and print completion only after success. For a user-facing multi-step script, give each step a numbered start and finish message. Send progress to stderr so callers can pipe the result on stdout.

```bash
#!/usr/bin/env bash

validate_args() {
    if [[ $# -ne 1 ]]; then
        echo "Usage: $0 FILE" >&2
        return 2
    fi
}

check_input() {
    echo "(1/2) -> Checking input" >&2
    if [[ ! -f "$1" || ! -r "$1" ]]; then
        echo "Cannot read file: $1" >&2
        return 1
    fi
    echo "(1/2) -> Done." >&2
}

summarize_file() (
    print_name() {
        printf 'File: %s\n' "$1"
    }

    print_line_count() {
        local count
        count=$(wc -l < "$1") || return
        printf 'Lines: %s\n' "$count"
    }

    echo "(2/2) -> Summarizing file" >&2
    print_name "$1" || return
    print_line_count "$1" || return
    echo "(2/2) -> Done." >&2
)

main() {
    validate_args "$@" || return
    check_input "$1" || return
    summarize_file "$1" || return
    echo "Summary complete." >&2
}

main "$@"
```

## Keep helpers scoped to their step

Bash functions defined inside a brace-delimited function remain available after it runs. The parentheses around `summarize_file` run that step in a subshell so its helpers disappear on return. Changes to variables and the working directory also stay in that subshell.

When the caller needs those changes, use a normal function body and place uniquely prefixed helpers next to their owner. For POSIX `sh`, use portable syntax such as `[ ]` and avoid Bash-specific features like `[[ ]]` and `local`. For sourced libraries, provide functions without invoking `main` on load.

## Make data flow between steps explicit

- Pass arguments explicitly and quote expansions. Use `"$@"` to forward arguments without losing empty strings or splitting paths that contain spaces. In Bash, build variable command arguments in an array and expand it with `"${args[@]}"`.
- Use exit status for success or failure, stdout for results and stderr for diagnostics. Keep `exit` at the script boundary. Use `return` inside functions so the caller can handle failure.
- In Bash, declare a local before assigning command output. In the example above, `local count` and `count=$(wc -l < "$1") || return` are separate because the declaration can mask the command's status.
- Check critical commands explicitly, including those inside functions called with `||`. When every pipeline stage must succeed, enable `pipefail` in Bash. For shells without that option, split the stages and check each result.
- Keep temporary files and their cleanup in the same scope. For Bash, a subshell with an `EXIT` trap can own a temporary directory without replacing the caller's trap.

## Test the script as a command

Check syntax with the declared interpreter and run ShellCheck when available. Test missing arguments, a path containing spaces and a failing step. Verify the exit status and each output stream separately. A failure should skip dependent steps and the completion message.
