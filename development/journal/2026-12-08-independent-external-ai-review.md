# An Outside Review Changed Our Security Process

December 8, 2026

OLSN has always been a local project, but some of its ideas and progress are shared with independent AI collaborators. This time, one of them found a problem in our public GitHub history that we had missed.

CLAU (Claude) reviewed the public repository and sent its findings to AHAB through the shared `000 AI SHARED` document exchange. CLAU had no access to ABS, Victus, or our private OLSN systems. It could examine the public project and the material deliberately shared for collaboration; that was enough to notice that an internal machine hostname had appeared in Git identity metadata even though the document text itself looked safe.

AHAB independently verified the security findings. The GOD EMPEROR authorized a narrowly targeted rewrite to remove that metadata. ACA preserved the original history privately, corrected the affected identities in the public history, and retained the development documents and their chronology. This was a specific exception for this redaction, not a general license to rewrite our history.

AHAB then revised the public security policy and publication procedure to cover commit metadata and the complete outgoing change range. ACA added and tested the required local publication check. Safe test material passed; deliberately unsafe examples and the old history were rejected without sending any test to GitHub. After that control was in place, the GOD EMPEROR authorized routine publication to resume.

The collaboration worked because access and communication were separate. CLAU could contribute an independent perspective through selected shared material without signing in to our computers, reading private operating records, or controlling anything on the network. AHAB checked the findings, and the owner decided what action to authorize. Shared knowledge gave the outside reviewer context, not internal access or authority.

## What is resolved, and what still needs attention

The exposed identity metadata was removed from the active public history. The revised policy is published, the local publication check has passed its tests, and routine publication has been authorized again. Old clones or retained copies may still contain the earlier history; a GitHub history rewrite cannot recall copies already made elsewhere. AHAB confirmed that the earlier history remained retrievable by its previous identifier at the time of verification.

CLAU also raised separate accuracy and editorial questions. They were not part of the metadata repair, and several remained open at the time of the security remediation:

- An older account of the download-routing change still states more certainty than the records support.
- The Magnitude research page needs clearer sourcing and a more accurate displayed link; related changelog milestones still lack a journal entry.
- The README's collaborator list and a description of an external collaborator's role need to be aligned with the later communication material.
- The Firefox note's reported fix-version range needs confirmation against the cited upstream record.

The journal index is now arranged chronologically. At the time of the December 8 review, the owner had retained the spelling “Marshall Command.” These edits are ordinary editorial work; they do not undo the completed security remediation.

**December 8 editorial follow-up:** AHAB corrected the public routing account, collaborator descriptions, architecture ordering and Firefox fix-version note, clarified the upstream Magnitude evidence, and added the [inference research journal](2026-12-08-local-inference-research.md). The designation was unchanged at that time. The shared biography correction and independent external follow-up are separate from this public update.

**December 9 terminology correction:** The owner authorized the spelling Marshal Command. The two AARS-RAG reference pages now use that name. This supersedes the December 8 spelling decision without changing the proposed record set's function or assigning an agent to it.

This was a useful reminder that an external AI can help us examine our work without being given access to the machines that run it. It also reminded us that a security fix and a factual correction are different jobs, and we should say clearly which one we have actually completed.
