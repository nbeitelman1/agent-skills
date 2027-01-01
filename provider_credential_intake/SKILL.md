# Provider Credential Intake

## Prefer the registered route first

- Start with the registered connection flow in the Custom Connectors and MCPs skill when that flow can deliver the credential to the program that needs it.

- Use this intake only when a standalone program needs the raw value placed for it, such as a self hosted server reading its own credentials file, and only after the user approves that one time placement.

- State that limit before the user creates anything, because a surrogate issued for approved API requests is not a usable raw token for a standalone program.

- Keep the value out of skills, connector docs, logs and summaries, and delete any one time placement script once the value is placed.

## Get the full value, not the display

- Tell the user before they copy that portal dialogs often show only the first part of a new key followed by masking characters, and that selecting the visible text copies an incomplete value.

- Direct the user to the dialog copy button as the source of the full value, and say that a value copied by selecting displayed text should be treated as suspect.

- Ask which page and which named item the value came from when a provider offers look alike credentials, such as an API key on one page and a tunnel or access token on another.

- Warn that most portals never show a secret again after creation, so a lost or partly copied secret is recovered by creating a replacement, not by reopening the dialog.

## Check the shape before accepting it

- Compare the pasted value length, prefix and character set against the format the provider documents or the format a working credential from the same provider shows.

- Flag a value that is far shorter than that format, that matches the length of a different credential from the same provider, or that still contains masking characters, and ask for a fresh copy button copy instead of placing it.

- Count and report only the length and prefix when you discuss the check, and never repeat the value itself.

- Treat an exact match between a pasted value and what the user sent as proof only of faithful placement, not of completeness, because the paste itself may already be partial.

## Validate before you swap it in

- Run a harmless authenticated read against the provider with the new value before it replaces anything, such as listing the account numbers or keys the value can see.

- Keep the currently working credential, tunnel or configuration in place until the new value passes that read, and roll back to it when the read fails.

- Name exactly which providers a preflight or readiness check authenticated, and never report a provider as verified when the check only covered other providers and the first real authentication would happen at first use.

- Report a failed validation as a credential problem to fix by recreating and recopying the value, not as a failure of the service the credential unlocks.

## Alternatives for better results

- Create the credential inside a browser session you control when the provider allows it, so the copy step happens without a relay through chat.

- Create the replacement credential before revoking the old one, so validation can run side by side and a bad copy never takes a working service down.

- Ask the provider portal for the credential inventory after a failure, because the count, name, creation time and active state of the keys on the account often show whether the pasted value was ever the real one.
