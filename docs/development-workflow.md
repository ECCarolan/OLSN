# How we document OLSN development

The GitHub repository is our public learning journal. The private production OLSN records remain the authoritative place for operational facts and detailed machine evidence. We use the two repositories for different purposes: production records help us run the machines; GitHub explains what we learned in a form other beginners can follow.

## During a piece of work

1. **Check the current records first.** Use the production OLSN checkout and relevant machine notes before changing a system. For ABS work, consult the Victus reference where it applies.
2. **Record meaningful results in production.** Add the verified change, experiment, mistake, correction, or unresolved issue to the existing canonical record. Keep private paths, network details, and security facts there.
3. **Capture the lesson while it is fresh.** Note what we expected, what happened, how we found out, and what remains uncertain. Do not wait until the end to remember an awkward step.

## At work-session closeout

4. **Choose what can help other beginners.** Summarize meaningful configuration changes, experiments, and architecture developments. Routine details that teach nothing need not be published.
5. **Curate rather than copy.** ACA prepares a short public account from the authoritative records. Remove identifying machine and network details, credentials, private conversations, private transcripts, production history, logs, and other operational material that is not needed to explain the lesson.
6. **Get a real review of this exact draft.** Ahab reads the proposed files and changes against the source records; reviewing the procedure, an earlier draft, or ACA's summary is not a review of the current material. ACA waits for Ahab's findings and resolves factual or disclosure issues before asking for publication approval. If no review occurred, record it as missing and do not call the release reviewed or complete.
7. **Keep the story honest.** Label owner-reported, measured, implemented, developmental, and unresolved items accurately. Do not claim that a plan is implemented or that one small test proves general performance.
8. **Obtain the owner's publication decision.** The owner retains final publication authority. Approval applies to the proposed public material; it does not approve unrelated material or waive the security boundary.
9. **Commit and push approved material.** ACA updates the existing public files or adds a dated journal entry, checks the diff for accidental operational detail, commits the change, and pushes it. Avoid duplicate copies and preserve the chronology.
10. **Verify before closing.** Check that the public branch contains the intended commit and that links and repository visibility are correct. ACA reports the review performed, remaining gaps, and verification evidence. Do not declare the work complete before those checks finish.

This routine is part of normal operational closeout. It applies Operational Simplicity and Compute Efficiency: reuse verified records, avoid repeated tests, and make one useful public update instead of creating overlapping notes. A public journal entry does not replace the private production record.
