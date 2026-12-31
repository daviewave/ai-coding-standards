# C

## Keep the workflow at the bottom

Place includes and shared types first, followed by private helpers, major steps and finally `main`. Standard C has no nested function definitions. Use file-scope `static` functions directly above their owner and name them for the concept they check. Avoid compiler-specific nested functions.

This complete program accepts lowercase ASCII letters and digits in nonempty groups separated by single hyphens. The caller can read the rule without following the character-by-character checks.

```c
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static bool is_report_character(char ch)
{
    return (ch >= 'a' && ch <= 'z') || (ch >= '0' && ch <= '9');
}

static bool has_valid_characters(const char *name)
{
    for (; *name; ++name) {
        if (*name != '-' && !is_report_character(*name)) {
            return false;
        }
    }
    return true;
}

static bool has_valid_groups(const char *name)
{
    size_t length = strlen(name);
    return length > 0 && name[0] != '-' && name[length - 1] != '-'
        && strstr(name, "--") == NULL;
}

static bool is_valid_report_name(const char *name)
{
    return has_valid_groups(name) && has_valid_characters(name);
}

int main(int argc, char **argv)
{
    if (argc != 2) {
        fputs("Usage: check-report NAME\n", stderr);
        return EXIT_FAILURE;
    }

    const char *name = argv[1];
    if (!is_valid_report_name(name)) {
        fputs("Expected lowercase letters or digits separated by single hyphens.\n", stderr);
        return EXIT_FAILURE;
    }

    printf("Valid report name: %s\n", name);
    return EXIT_SUCCESS;
}
```

## Group operations by the data they own

- Keep a single-file feature together until another translation unit needs it. For a shared component, put public declarations in a self-contained header with an include guard. Include that header in the matching implementation file. Keep private types and helpers in the implementation.
- Group related state in a struct and pass it explicitly. Pair an opaque `struct report_archive` with operations such as `report_archive_open`, `report_archive_save` and `report_archive_close`. Keep unrelated program settings out of the struct.
- Use functions for steps that need names. Reserve macros for tasks that require the preprocessor. Avoid macros that conceal returns or evaluate arguments repeatedly.

## Make lifetime and errors visible

Use `const` for read-only inputs. Document whether a pointer may be null, whether it refers to a terminated string or a counted buffer, and who owns the storage. Pass a buffer's capacity alongside it and distinguish bytes from element counts.

Use `bool` for a yes-or-no question. Use a named status enum when callers must distinguish outcomes. Check return values before using outputs and state which outputs are valid on failure. Let the CLI choose diagnostics and exit status.

Release resources in the function that acquired them unless ownership explicitly transfers. For multiple acquisitions, initialize handles to safe values and use a shared cleanup path when it avoids duplicate releases. Release in reverse acquisition order and preserve the original error. Check final write or close errors when persistence matters.

Compile with the project's warning flags. Test empty input, leading and trailing separators, repeated separators and a valid single character. For resource-owning code, exercise failures after partial initialization.
