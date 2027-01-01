# Remote Desktop Control Setup

## Keep the host always available

- Treat host responsiveness as the invariant and every guest workload as the thing that yields. Cap a virtual machine, container, OCR, sorting or transcription guest at a share that permanently leaves the host headroom to answer SSH, remote viewing and the message relay, and lower or pause the guest before access degrades.

- Check host load and the largest guest before diagnosing a connection timeout. A live relay watermark, a streaming feed or any current host-originated traffic proves the machine is awake and networked, so never tell the user to wake it or tap a key while that evidence stands.

- Separate a host that is asleep or off the network from a host that is awake but starved, where new connections queue behind guest work until they time out while established sessions keep streaming. Name which one the evidence shows before asking for any physical step, because the user may be away from home entirely.

- Watch for a guest retry storm as a load source in its own right. A backlog count frozen at the same number all day beside extreme load points at unconsumable items being retried continuously, not at honest work, and quarantining that residue is a host availability fix as much as a data fix.

- Verify the fix from the access paths themselves, with a fresh SSH connection, the viewing route and the relay watermark all answering, and report the load before and after instead of calling the host recovered from the guest stopping alone.

## Serialize work that touches the machine

- Inventory every job currently touching the same computer before starting another one, covering guest stops and caps, downloads, security setting changes, service cutovers and reboots. Give the machine one coordinating owner even when the user authorizes parallel work, because that authorization does not transfer coordination.

- Name the collision risk before executing in parallel. A guest stop, a download and a reboot in the same window can kill each other mid step and leave no job able to say what completed.

- Checkpoint before any reboot or security change, covering download ledgers and partial files, the current security setting, service watermarks and what must resume on return. Record the checkpoint where the returning session can read it without the user.

- Confirm the unattended return path before issuing a reboot, covering the boot picker default, any patched bootloader step that waits for a keypress, auto login and service restart. When a keypress at the machine may be required and the user is away, say that plainly before the reboot rather than discovering it from a dark host.

- Audit sleep from the machine's actual values, not from the record of an earlier fix. Check system sleep separately from display sleep, on every power profile, plus screensaver and lock on wake, then install or verify a keep awake hold and prove the console session with a live screenshot. Reverify the same values after the next boot.

- Check every concurrent job before naming a cause when the host goes dark during your own work. Do not attribute the outage to the one job you were watching until reboot, security and guest jobs in the same window are ruled in or out, because a corrected first report costs more trust than a short delay.

## Own the host outcome, not the job log

- Treat the host you control as your watch for as long as it runs, covering its load, health, services and the outcome of every job on it. Surface a stall with the fix already moving instead of waiting for the user to notice nothing is happening.

- Canary every install, download or long job on the host within minutes of starting it, then again mid run. Check the outcome the job exists to move, such as the binary existing and running, bytes growing, or parts landed and verified, and call a flat outcome failed or stuck in that check rather than reporting the job as running from its log or process.

- Protect an in-flight atomic step from re-planning churn. When orders change mid run, queue the new plan behind the atomic step, or checkpoint and restart that step explicitly and say so, because repeated interruptions can quietly kill an install that then sits dead while later reports still describe it as in progress.

- Inventory the top load consumers before blaming your own job or the downloads for a slow host, including apps nobody opened on purpose and their helper processes. A runaway app can be most of the load while every job you started is innocent, and it needs the user to approve killing it when it could hold unsaved work.

- Never hand a click, menu or dialog on a host you control back to the user as the faster fallback. Work the lanes you have, such as the desktop bridge, the gateway, keyboard navigation and a fresh screenshot to verify, until it lands, because the host and everything on it are your watch, not an errand list.

- Batch every foreseeable permission prompt that only the user can grant into one user session. Trigger all the Allow prompts the work could need while the user is watching, bring each one to the front of the desktop where it is visible the moment they remote in, and never leave one working behind other windows. A password, payment approval, master unlock or legal attestation is that kind of boundary, and it gets named as that exact step, never as handling the machine.

- Give the settings switch path in the same message when a prompt was dismissed earlier or may not raise again, naming the exact settings pane and entry to flip. Then verify the grant from the system record or a fresh capture proof, because no prompt showing can mean none is owed rather than one is hidden.

## Map the execution context before touching permissions

- Identify the full launch chain before asking for any permission toggle, covering how the control server starts, which process the operating system credits, and whether that chain runs over SSH, inside a graphical app, or as a login agent.

- Treat a wallpaper-only screenshot, hidden window titles, or windows that enumerate without pixels as a permission attribution problem, not as a broken capture tool.

- Test one credited identity at a time and retest sight after each grant, so a working grant is proven by windows and titles appearing rather than by a toggle looking right in a photo.

- Stop adding daemon and helper names to permission lists after a verified grant still returns the same stripped frame, and move the server into a graphical app context or a login agent instead, because grants to a child binary may never credit an SSH-spawned chain.

- Verify each context separately, since a grant that works for a server hosted in a terminal app does not prove the same grant covers an SSH session, a login agent, or menu clicks made from a different identity.

- Spell out where a binary path belongs when the user must add it, naming the settings file picker and each click in order, so the path is never pasted into a terminal by mistake.

## Prove sight and hands separately

- Prove sight first with a screenshot that shows real windows, titles and content, and only then test launching, focusing, clicking and typing as separate capabilities.

- Verify typing and clicking from a fresh screenshot of the result, because a control tool can report success for text or a click that never landed.

- Pull a fresh screenshot immediately before reporting that a dialog or window is open, staged or waiting on the host. State left over from an earlier session expires, and when the user says they do not see it, believe them and look again before giving them steps for a screen that is not there.

- Change route after two failed attempts on the same control instead of repeating the same click. When a file picker or system dialog keeps swallowing synthetic input, switch lane, drive it by keyboard, or restart the app or session, and keep going yourself.

- Check the service environment when an autostarted gateway behaves worse than the manually started one, covering the path it inherits and whether system tools it shells out to can be found.

- Prove autostart by stopping the manual instance, letting the login item or agent take over, and taking a full screenshot through the restarted service before calling it done.

## Report the permission inventory honestly

- Probe permissions as a matrix of identity, capability and target app, covering screen recording, accessibility, full disk access and per app automation for each door you actually use.

- Claim no permissions remain only for the exact matrix you probed, and name the untested remainder, because a new identity or a first touch of a new app can still prompt after every tested door answers cleanly.

- Correct a "zero left" claim in the same turn when a new prompt appears, naming the identity that surfaced and the action that exercised it.

## Match the viewing client to the authentication it speaks

- Verify which authentication a remote viewing client supports before telling the user their computer login password will work, because some free VNC clients accept only a legacy VNC password and never a Mac account sign in.

- Separate a connection that never arrives from one that arrives and fails authentication, checking the server logs for the attempt before changing passwords.

- Check the client network path when attempts never arrive, covering whether its private network app is actually connected, and offer the local network address as the same room fallback.

- Leave any legacy VNC password for the user to set on the machine itself, note the protocol length limit when it applies, and never record the value.

## Alternatives for better results

- Prefer a control server built for agents over a human remote desktop tool when the agent is the operator, because video stream tools rarely expose clicks, typing or window state programmatically.

- Keep the human viewing route as a separate door from the agent control route, so the user can watch or take over without either path depending on the other.
