# agent-skills

Field-tested operating patterns for AI agents, learned running a real personal-agent deployment — day after day, against real inboxes, real files, real machines, and real failures.

These are not prompts. Each skill is a procedure earned from something that actually went wrong: a watcher that burned tokens polling an empty inbox, a bulk archive job that reported success while the index never moved, an approval prompt fired at a user who wasn't watching. The pattern survived; the biography didn't. Every skill here has been scrubbed to the transferable rule so you can drop it into your own agent setup.

**Author:** Nathan Beitelman

## Skills

| Skill | What it teaches |
|---|---|
| `background_watcher_supervision` | Build watchers as zero-token scripts that wake an agent only on a state transition — never as interval agent crons |
| `document_archive_ingestion` | Ingest a whole archive with a source census, per-format proof, and a drain verified by the indexed count, not the queue |
| `local-goal-archivist` | Keep every goal's memory in three files — mission plan, lessons learned, goal notes — recalled before and archived after every session |
| `cross-muse-coordination` | Coordinate with other people's agents: respect sharing scopes, attribute answers precisely, never confuse an agent's reply with the person's |
| `incoming_message_triage` | Identify who actually sent a relayed message — direction, contacts, and provenance — before reporting it |
| `remote_desktop_control_setup` | Set up and supervise agent control of a user's computer: host stays available, permissions mapped, sight and hands proven separately |
| `email_bulk_quota_guard` | Budget mailbox quota before bulk work so a priority watch never starves, and surface degradation the same turn |
| `email_send_approval_gate` | Fire approval-gated sends only while the user is watching, one verified send at a time, no retry loops on expired prompts |
| `multi_item_build_scoreboard` | Run any 5+ item build from a live plain-language scoreboard with volunteered updates before the user has to chase |
| `live_browser_session_recovery` | Recover jammed browser sessions: switch doors, restart intermittent prompts, use saved fills, click consent in your own flows |
| `saved_login_identity_verification` | Check which login is actually saved and verify the username matches the intended account before any fill or submit |
| `home_device_alternate_route` | Inventory every granted route to a home device and try them all before reporting blocked or asking for a physical fix |
| `image_edit_verification` | Verify a generated image edit against a keep / change / remove inventory before presenting it as done |
| `place_referent_disambiguation` | Resolve an ambiguous place pronoun by person and errand, not recency, before reporting hours |
| `appointment_confirmation_outcome` | Treat a provider confirmation as proof of the booking only — never of attendance or outcome |
| `voice_transcript_intake` | Process voice recordings end to end hands-off: watchdog, idempotent filing, speaker ID, holds, and coverage checks |
| `provider_credential_intake` | Intake portal credentials safely: full value via the copy button, shape check, validate before swapping in |

## How to use

Each folder contains one `SKILL.md`. Copy a folder into your agent's skills directory (or paste the file into your agent's instructions) and adapt names and paths to your setup. Skills are independent — take one or take all seventeen.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2027 Nathan Beitelman.
