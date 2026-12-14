# Consequential actions and recovery

Choose recovery that preserves intent. A request to reorganize a collection leaves room for undo. A request to erase every copy can rule out a backup.

- **Move or rename.** Detect collisions. A reversible mapping can replace hundreds of file confirmations.
- **Replace.** Apply the chosen overwrite or conflict policy to the intended target. If a concurrent edit leaves a material conflict unresolved, ask about that item alone.
- **Erase.** Honor deliberate permanent deletion within scope. Apply exclusions at execution. Avoid hidden backups that defeat the requested retention policy.
- **Publish, pay or send.** Automatically check the destination, payload and effect against the authorization before execution. In an interactive flow, show the material details at the point of action. A clear initiating action or valid grant can suffice. Require a separate confirmation only when a distinct requirement calls for it. Local rollback cannot reliably recall distributed copies or reverse a settled payment.

## Retention example

An operator requests daily deletion of logs older than 30 days, preserving records on hold. Verification is dry-run only. Check the cutoff, holds and overlapping runs without deleting live logs.

The production job applies the rules automatically. If hold status is unavailable for one collection, leave that collection intact and report the gap. Continue independent collections whose eligibility is known. Report outcomes without reproducing the deleted content.
