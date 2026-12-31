# General coding standards

Apply these rules to all new and changed code. Before editing, consult the guide index at the end of this file. Follow explicit project constraints, preserve behavior unless the task requires a change and keep unrelated cleanup out of the diff.

## Write the workflow first

Write the major function as a short sequence of actions in execution order. Use verb phrases from the problem domain and concrete names for the values passed between steps. A reader should be able to skim the function and explain the feature.

```text
publish_report(source, destination)
    records = read_records(source)
    validate_records(records)
    report = build_report(records)
    save_report(report, destination)
```

## Decide what stays inline

- Keep a direct assignment, obvious call, simple guard or return when it reads naturally at the current level. A clear call can span several lines.
- Extract a step as soon as the reader must decode implementation details. Common signals include compound conditions, loops with bookkeeping, retries, resource cleanup and several statements that accomplish one action.
- Keep a branch visible when it changes the workflow, such as choosing offline verification. Give a complicated decision a name such as `can_publish_report`.
- Name a predicate for the question it answers. Name a function that raises on failure with a verb such as `validate` or `require`. Make side effects clear at the call site.

## Make calls read like sentences

- Pair a precise verb with a concrete object. Split `process_report` into `validate_report` and `publish_report` when both actions matter to the caller.
- Give intermediate results names that describe their meaning. Include units where ambiguity matters, such as `timeout_seconds`. Replace unexplained limits with named constants near the rule they govern.
- If a reader must open a definition to interpret `export(records, true, false)`, use named arguments, a named mode or a small options type. Keep unrelated settings out of the function.
- Use early returns for exceptional cases. Keep the normal sequence of steps at one indentation level. Preserve the order of checks when later steps depend on earlier ones.

## Give each helper a home

1. Put major steps alongside the workflow in the same module unless they already belong to another component.
2. When a step needs its own breakdown, define those smaller functions inside that step. Put their calls together in reading order. Repeat at the next level if necessary.
3. If the language lacks local functions, use the narrowest available scope and group helpers with their owner. If a second caller needs the same behavior, move it to their nearest shared scope.
4. Group related operations around a named concept. Use a focused class when operations share context or enforce the same rules. Give an independently useful responsibility its own module.

Keep dependencies visible. Pass inputs explicitly across major steps. Local helpers may read their parent's inputs. Avoid hidden writes to outer state. Use comments to explain a constraint or a surprising decision.

## Organize files by responsibility

- Follow the project's naming, formatting and directory conventions. Use the same term for a concept in file names, functions and tests.
- Keep code close to the feature that owns it. Move reusable behavior into a shared module when multiple features need it. Name the module for the responsibility it owns.
- Keep public interfaces small. Expose the operations callers need and keep implementation details private.

## Separate decisions from effects

Make it easy to answer both “What should happen?” and “What changed?” For example, let `select_expired_reports` take the reports and a cutoff date and return the matches. Let `delete_reports` perform the deletion. A dry run can display the same matches without duplicating the selection rule.

Keep one authoritative implementation of each rule. Before extracting shared code, ask whether both callers should change together. Similar-looking operations with different reasons to change can stay separate.

## Handle failures explicitly

Validate external input at the boundary where it enters the program. Handle errors where the caller can recover or add useful context. Preserve the cause of a failure and release resources on both success and failure.

## Make tests tell the same story

Name each test for a behavior and its condition, such as `rejects_empty_report_before_upload`. Keep setup, action and expected outcome easy to distinguish. Hide repetitive setup in helpers while leaving the inputs that determine the outcome visible. Test local helpers through their owner. For a refactor, capture important existing behavior before moving code.

## Review the change

- Can you describe the workflow by reading its calls in order?
- Does each helper explain one action, and can you find it near its caller?
- Could a trivial wrapper be replaced by an equally clear direct call?
- Did the change preserve observable behavior, including operation order, failure paths, output and cleanup?
- For changed behavior, did you add or update tests for the expected outcome and relevant failure cases?

Run the relevant project checks and report anything you could not verify.

## Language-specific guides

Read every guide that applies to the files you will change. For languages without a guide, use the general standards above and the project's conventions.

| When working on | Read | Topics |
| --- | --- | --- |
| Python scripts or modules | [Python](language-specific/python.md) | Entry functions, argument parsing, nested helpers and classes |
| Bash or POSIX shell scripts | [Shell](language-specific/shell.md) | Execution order, progress messages and helper scope |
| React or frontend code | [Frontend](language-specific/frontend.md) | Page structure, shared code and separation of concerns |
| Rust binaries or libraries | [Rust](language-specific/rust.md) | Local functions, ownership, modules and error propagation |
| C programs or libraries | [C](language-specific/c.md) | File-local helpers, headers, resource ownership and status codes |
