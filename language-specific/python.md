# Python

## Executable scripts

Name the entry function after the script. Drop the `.py` extension if present and replace hyphens with underscores. For example, both `attest-signing-keys` and `attest-signing-keys.py` use `attest_signing_keys`. Choose script names that yield valid Python identifiers.

Keep the entry function near the bottom. In the final module guard, parse any arguments with `argparse` and pass the resulting values to the entry function. When there are no arguments, call it directly. Keep imports free of CLI side effects.

This example assumes the verification functions are defined above it.

```python
import argparse


def attest_signing_keys(is_offline):
    if is_offline:
        return verify_saved_evidence()
    return verify_attached_token()


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Verify signing key evidence.")
    parser.add_argument(
        "--offline",
        action="store_true",
        help="Check saved evidence without the token",
    )
    args = parser.parse_args()
    attest_signing_keys(args.offline)
```

## Break down a complicated step

Keep a group of checks behind one descriptive call. Define the individual checks inside their owner. This excerpt uses the caller's token library and preserves the order and short-circuit behavior of the checks.

```python
def validate_9c_keyslot_is_usable(session, slot, meta, cert):
    def check_key():
        return meta.generated and meta.key_type == KEY_TYPE.RSA4096

    def check_policies():
        return (
            meta.pin_policy == PIN_POLICY.ALWAYS
            and meta.touch_policy == TOUCH_POLICY.ALWAYS
        )

    def check_certificate():
        return meta.public_key == cert.public_key() and session.get_certificate(slot) == cert

    if not (check_key() and check_policies() and check_certificate()):
        raise SystemExit("Unexpected slot 9C key, certificate or policies.")
```

Keep the whole user interaction together, including the final instruction. Leave direct signing and verification calls visible in the workflow.

```python
def get_pin(session):
    pin = getpass.getpass("Slot 9C PIV PIN: ")
    if not pin:
        raise SystemExit("Cancelled.")
    try:
        session.verify_pin(pin)
    except InvalidPinError:
        raise SystemExit("PIN rejected. Stopping without a retry.") from None
    finally:
        del pin
    print("Touch the YubiKey when it flashes.", flush=True)


def sign_data(session, slot, meta, cert, data):
    validate_9c_keyslot_is_usable(session, slot, meta, cert)
    get_pin(session)
    signature = session.sign(slot, meta.key_type, data, hashes.SHA256(), padding.PKCS1v15())
    cert.public_key().verify(signature, data, padding.PKCS1v15(), hashes.SHA256())
    return signature
```

## Group related operations

When several functions handle one small part of the project and repeatedly pass the same context, give that responsibility a class. For example, a `ReportArchive` can hold the archive directory and expose `save_report`, `list_reports` and `remove_report`. Keep checks used by only one method inside that method. Promote checks shared by methods to private methods. Leave independent transformations as module functions.

## Make the call site explain the inputs

Use keyword-only parameters for switches whose meaning disappears at the call site. For example, define `def export_reports(reports, *, overwrite=False)` and call it with `export_reports(reports, overwrite=True)`. Keep the argparse namespace at the CLI boundary. Pass each step only the values it needs.

Use a dataclass when a group of values travels together as one concept. Give public functions type hints that tell the reader what to supply and what comes back. A name such as `ReportSummary` is easier to navigate than a tuple whose fields must be remembered by position.

## Keep iteration and cleanup local

Keep a comprehension inline when its transformation and filter are immediately clear. Give a multi-part selection rule a local name. This example treats the cutoff as exclusive and keeps the reason for excluding a report next to the selection.

```python
def select_expired_reports(reports, cutoff):
    def is_expired(report):
        return report.archived_at is not None and report.archived_at < cutoff

    return [report for report in reports if is_expired(report)]
```

Test the selection with an unarchived report and dates before, on and after the cutoff. Keep deletion in a separate step so selection tests need no filesystem.

Use `with` for resources that support context management. Catch specific exceptions around the operation that can raise them. In reusable modules, raise meaningful exceptions and let the CLI translate them into an exit message. Keep direct `SystemExit` calls like those above confined to CLI-only code.
