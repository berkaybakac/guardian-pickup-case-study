# Operations

## Install and commission the school PCs

On the school server, the PowerShell installer checks the PostgreSQL target, installs versioned binaries and keeps configuration, logs and media outside the program directory. It registers the Windows service with restart recovery and checks readiness. Chrome starts in the interactive Windows session for camera access at the entrance kiosk.

The classroom setup embeds the agent and its runtime. A one-time pairing code binds the installation to its room. The agent runs at logon, and a watchdog restarts it if the process exits. I exercised headless classroom provisioning in the office and verified classroom alerts at the school.

## Build and verify a release

On pull requests and main, GitHub Actions builds the school solution, checks EF Core model drift, migrates an empty PostgreSQL 17 database and runs the school tests. The Windows job tests deployment helpers under Windows PowerShell 5.1 with Pester, exercises the checkpoint tool with stub executables, and dry-runs installation and upgrade with a synthetic package.

A release tag must match the project version and point to a commit in main's history. The tag workflow runs the school regression suite in Release mode with PostgreSQL, then builds the self-contained Windows server, classroom agent and classroom setup executable. The Windows job checks the SHA-256 manifest hashes and the server and classroom agent's reported version and commit. It dry-runs installation and upgrade and verifies the embedded setup payload. GitHub Actions then creates a draft release.

## Upgrade and recover over the maintenance channel

The school agent polls the relay over outbound HTTPS for signed, time-limited jobs. A release job authorizes a particular package digest. The agent checks the download source and digest and bounds reads so that a stalled transfer can return control to polling. It retains recent completion IDs after the relay acknowledges results so it can recognize a redelivered job.

Applying a release pauses writes, stops the service, takes a verified PostgreSQL checkpoint and switches the service to the candidate. After readiness and smoke checks, the candidate waits for explicit acceptance. Acceptance removes the temporary checkpoint. Rollback restores the previous executable and, when needed, the matching database. The operator can resume from the recorded phase after an interruption.

## Monitor health and measure usage

Core readiness checks the database and reports the running version. The staff panel shows classroom connections and display acknowledgments. The vendor panel shows when the school last reported its balance and inventory.

The school's read-only usage report counts kiosk lookups by outcome and notifications sent per pupil, with a monthly breakdown. A guardian selecting siblings can account for one lookup and several sends. The report uses the selected dates for activity and the inventory at report time for pupils, guardian links and devices. Display acknowledgments come from the classroom agent, and staff decide the physical handover.

## Measured field results

- **August 2026, commissioning.** Chrome, the server and PostgreSQL used about 250 MB together on the school PC. I rehearsed recovery there with a synthetic release and resumed an interrupted rollback after PostgreSQL came back online. In a separate run, I switched back to the previous executable and restored its database from a checkpoint.
- **September 2026, package delivery.** I removed development-only assets, reducing the server package from 736 files and 63 MB to 362 files and 54 MB. Earlier trials with a real package timed out at about 15 minutes. The smaller package completed the comparable school upgrade dry run in 14 to 21 seconds.
- **September 2026, release acceptance.** I upgraded the school server through the maintenance channel, checked the version and readiness in a separate status request, then accepted the release. The agent kept its maintenance enrollment.
- **September 2026, classroom delivery.** A real family's kiosk lookup matched its authorized pupil. The assigned classroom displayed the arrival and played the pupil's name.
- **November 2026, school inventory.** The school's credit sync reported more than 250 active pupils and more than 500 active guardian-to-pupil links.
