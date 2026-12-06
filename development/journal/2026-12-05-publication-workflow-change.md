# Why we changed the publication workflow

**December 5, 2026**

After the first progress update was published without the independent review we had promised, the owner caught the mistake and ordered a retrospective. The old procedure put Ahab's review and a separate owner approval in front of every publication. That looked careful, but in practice it did not ensure that Ahab had read the exact changes before ACA pushed them.

The GOD EMPEROR changed the process. ACA now syncs its checkout with GitHub before a new change, prepares and publishes routine development updates directly, and preserves each change in Git history. Ahab reviews the published result and commits corrections directly when needed. ACA pulls those corrections before its next change.

The reason is practical: fewer approval round trips, clearer responsibility for the review, and a history that shows the mistake as well as the correction. The earlier update remains in history. The later correction remains visible too.

This change applies to routine development documentation. It does not relax the boundary around credentials, private transcripts, internal network details, production history, or machine-specific security information. Private production records remain the source of truth for operating the machines. All other OLSN approvals and security rules remain in force.
