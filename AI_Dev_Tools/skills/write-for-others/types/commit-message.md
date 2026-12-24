# Commit message

**Job.** Tell someone reading `git log` or a PR's commit list, months later and without this session, what this
commit changes and why, so they can review it or find it again.

## Shape

- **Subject:** the project's convention first (e.g. a ticket-id prefix, or conventional commits), then one plain
  sentence of what changes for the code's user or caller. Under ~72 characters.
- **Description:** one to three short bullets, after a blank line. Why the change was needed, and anything a
  reviewer would otherwise have to work out (a behaviour that changes, a case it now covers, a deliberate limit).
- A one-line change whose subject says it all may have no description.

## Rules

- What and why, never a file-by-file list: the diff shows the files.
- No session words (the incident, the audit, the grill, option names, test ids) and no history of how we got there.
- Real names the reader can grep (function, setting, endpoint) are fine; coined labels are not.
- The co-author trailer the project uses goes last.

## Example

Before: `PROJ-412 Read back the rule's fixed extra updates too, so a record not marked for reprocessing fails`

After:
```
PROJ-412 Also verify the rule's fixed extra updates after writing

- The writer already read back each edited field to confirm the write landed. It now also reads
  back the fixed extra fields the rule sets (for example, a status flag).
- Without that, a record whose status flag didn't change, so it was never marked for
  reprocessing, still counted as written.
```
