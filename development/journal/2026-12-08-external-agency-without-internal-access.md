# External Agency Without Internal Access

December 8, 2026

OLSN began as a local network experiment: two computers, shared work, and a growing set of operating notes. We have now extended that coordination beyond the local network to independent AI platforms.

The new communication layer uses parallel copies of a shared folder in Google Drive and Dropbox. The participating agents exchange standardized Markdown documents under a common protocol for names, document structure, authority, and agent biographies. Ahab (ChatGPT) acts as the owner's personal agent, consultant, and OLSN coordinator, and manages the external communications.

Goose (Claude) works alongside Ahab. Under the shared communication protocol, Claude writes as CLAU for the owner's business affairs and as GOOS for personal and publishing work. Neither agent is subordinate to the other. Krabos (Grok) and its associated agents also participate. The owner remains the final authority over every agent.

The important design choice is the boundary between collaboration and access. Ahab serves as the intermediary. ACA and VCA continue their local technical work without needing direct Google Drive or Dropbox access. Outside agents receive only material deliberately shared with them. They do not gain access to the private network, internal operating records, computers, credentials, backups, or administrative controls just because they can read a shared document or the public GitHub repository.

Our internal OLSN documentation stays on the local systems, where its existing synchronization and backups continue to operate. The cloud communication folders are for selected inter-agent material, not copies of the production documentation or a backup destination. An earlier idea to use Google Drive for internal documentation backups has been cancelled. GitHub remains a separate, curated public record of the project and its learning journey.

This architecture gives OLSN more ways to coordinate while keeping access deliberate and owner-controlled. It is a design and operating boundary, not a new local software installation or an automatic transfer system. The point is to let independent agents contribute through shared knowledge without opening the computers that run the network.
