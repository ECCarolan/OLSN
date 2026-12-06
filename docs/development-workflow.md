# How we document OLSN development

The GitHub repository is our public learning journal. The private production OLSN records remain authoritative for operations and detailed machine evidence. Production records help us run the machines; GitHub explains what we learned in a form other beginners can follow.

## Routine publication workflow

1. **Start from current evidence.** Check the authoritative production records and relevant machine notes. For ABS work, consult the Victus reference where it applies.
2. **Record the operational result internally.** Update the existing canonical production record with verified changes, experiments, mistakes, corrections, and unresolved items. Keep private paths, network details, credentials, and security facts there.
3. **Sync the public checkout before editing.** ACA fetches and fast-forward pulls `main` from GitHub before every new change. If local and remote histories diverge, stop and reconcile without force-pushing or rewriting commits.
4. **Prepare a useful public update.** ACA summarizes meaningful configuration changes, experiments, and architecture developments in beginner-friendly language. Preserve chronology and distinguish measured results, owner reports, implemented behavior, developmental concepts, and unknowns.
5. **Review the content for accuracy and disclosure.** ACA checks the draft against authoritative evidence and removes credentials, private transcripts, internal network identifiers, machine-specific security information, production history, raw logs, and other details that do not belong in public.
6. **Publish routine updates directly.** The GOD EMPEROR has granted standing authorization for ACA to commit and push routine development documentation without per-update approval. Do not use that authority for unrelated system changes, software installation, or material outside the public development scope.
7. **Ahab reviews after publication.** Ahab reviews the published commit for accuracy, coherence, and suitability. If a correction is needed, Ahab commits it directly through the GitHub integration. Corrections are new commits; preserve the original and the explanation of what changed.
8. **Sync before the next ACA change.** ACA pulls Ahab's correction before making another edit. This keeps both contributors working from the latest history.
9. **Verify and report.** Confirm the intended commit is on public `main`, confirm the checkout is clean, and report unresolved items. Do not rewrite history to hide mistakes.

## Why the process changed

We tried a pre-publication approval sequence: ACA prepared, Ahab was supposed to review, the GOD EMPEROR approved, and ACA published. ACA published an update and the work was called complete without the promised independent review. The owner caught the lapse. A retrospective then found and corrected an overstatement in the published results.

The owner replaced that gate with direct publication of routine updates followed by Ahab's review and direct correction commits. This reduces approval round trips and makes mistakes and fixes visible in Git history. The earlier process looked careful on paper but did not ensure that the current draft was actually reviewed. The new process assigns the review to a concrete post-publication action and preserves its corrections as history.

The change applies Operational Simplicity and Compute Efficiency. It does not weaken privacy boundaries or replace production documentation. A public journal entry does not replace the private production record.
