# Rust

## Keep the entry point small

In a binary, let `main` translate the workflow result into a diagnostic and exit status. Give the workflow a name that describes the command. Parse arguments once and pass typed values into the domain code. Keep reusable operations in the library or a feature module.

This complete example checks one report name. A valid name consists of lowercase ASCII letters and digits in nonempty groups separated by single hyphens.

```rust
use std::{env, process::ExitCode};

fn validate_report_name(name: &str) -> Result<(), &'static str> {
    fn is_report_character(byte: u8) -> bool {
        byte.is_ascii_lowercase() || byte.is_ascii_digit()
    }

    fn is_valid_group(group: &str) -> bool {
        !group.is_empty() && group.bytes().all(is_report_character)
    }

    if !name.split('-').all(is_valid_group) {
        return Err("Expected lowercase letters or digits separated by single hyphens.");
    }
    Ok(())
}

fn read_report_name() -> Result<String, &'static str> {
    let mut args = env::args_os().skip(1);
    let usage = "Usage: check-report NAME";
    let name = args.next().ok_or(usage)?;
    if args.next().is_some() {
        return Err(usage);
    }
    name.into_string().map_err(|_| "Expected a UTF-8 name.")
}

fn check_report() -> Result<(), &'static str> {
    let name = read_report_name()?;
    validate_report_name(&name)?;
    println!("Valid report name: {name}");
    Ok(())
}

fn main() -> ExitCode {
    match check_report() {
        Ok(()) => ExitCode::SUCCESS,
        Err(message) => {
            eprintln!("{message}");
            ExitCode::FAILURE
        }
    }
}
```

## Choose the smallest useful scope

- Use a nested `fn` for a local step with explicit inputs. It cannot capture the enclosing function's variables. Use a short closure when capturing a nearby value makes the rule easier to read.
- Keep simple iterator chains inline. Extract a named predicate when a filter encodes a business rule. Use a loop when several side effects or early exits would be hard to follow in a chain.
- When multiple operations maintain the same rules, group their data in a struct with private fields and put the operations in its `impl`. If many callers need validated names, use a `ReportName` type with a fallible constructor so validation happens once.
- Keep helpers private. Use `pub(crate)` for operations needed throughout the crate and `pub` for the intended external API. Group related types and operations in a module named for the feature.

## Show ownership and failure in signatures

Borrow for inspection (`&str`, `&[T]`), use `&mut` for in-place updates and take ownership when storing or consuming a value. Keep clones near the reason a second owner needs the data. Represent mutually exclusive states with an enum and use `match` when the alternatives are part of the workflow.

Use `Option` for ordinary absence and `Result` for failure. Propagate errors with `?` and attach context where the operation is known. The example uses fixed messages for a small CLI. Use structured errors when callers need to distinguish failures. Avoid panics for expected input errors.

Keep unit tests beside their module under `#[cfg(test)]`. Test the validator with `q4-2026`, an empty string, repeated separators and uppercase input. Exercise argument handling and exit status through the binary.
