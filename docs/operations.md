# Operations

A private kindergarten has run pickup on Windows since August 2026. I commissioned the school PCs and delivered server upgrades through its restricted network. [Measured field results](#measured-field-results).

## Commission the Windows PCs

The PowerShell installer checks PostgreSQL, separates versioned binaries from configuration, logs and media, and registers a Windows service with recovery and readiness checks. Chrome runs interactively for kiosk camera access.

The classroom setup embeds its runtime, pairs at commissioning and runs at logon with a restart watchdog. I rehearsed headless provisioning in the office and verified classroom alerts at school.

## Build and verify a release

On pull requests and main, GitHub Actions builds, checks EF Core model drift, migrates empty PostgreSQL 17 and tests the school solution. Windows uses PowerShell 5.1 and Pester, runs checkpoint tests with stubs and rehearses install and upgrade with a synthetic package.

A tag must match the project version and point into main’s history. The release workflow runs the PostgreSQL-backed regression suite, builds self-contained Windows binaries and checks manifest hashes, binary version and commit, install and upgrade dry runs, and the embedded classroom setup payload before creating a draft.

## Upgrade and recover over the maintenance channel

The agent polls over outbound HTTPS for signed, time-limited jobs. It verifies the package source and digest, limits total download time, and retains recent completed IDs after relay acknowledgment to recognize redelivery.

Apply pauses writes, stops the service, takes a verified PostgreSQL checkpoint and switches binaries. The operator checks readiness and smoke results before acceptance. Accept removes the checkpoint. Rollback restores the previous executable and matching database as needed. The saved phase supports recovery after interruption.

## Monitor health and measure usage

Readiness checks PostgreSQL and reports version. The staff panel shows room connections and display acknowledgments. The vendor panel shows the school’s last reported balance and inventory. The read-only report groups lookup attempts and per-pupil send events. Siblings can yield several sends per lookup. Display acknowledgment and physical handover are separate from sends.

## Measured field results

- **School use, September through November 2026 UTC buckets.** One school recorded 7,568 per-pupil notification send events (2,092, 2,935 and 2,541). Of 7,826 kiosk lookups, 7,450 matched (95.2%). The earliest retained dispatch log entry is dated 9 September 2026. A 1 December counts-only read confirmed the same send total.
- **Inventory.** The 27 November 2026 sync reported 251 active pupils and 506 active guardian-to-pupil links. On 1 December 2026 the local registry held 251 active pupils, 496 active authorized adults and seven rooms.
- **18 August 2026 commissioning.** Chrome, server and PostgreSQL used about 250 MB on the school PC.
- **19 August 2026 rollback drills.** Separate synthetic drills resumed an interrupted rollback and restored the old executable and database.
- **9 September 2026 package dry run.** Removing development assets cut the server package from 736 files (about 63 MB) to 362 (about 54 MB). The smaller package completed the school dry run in 14 to 21 seconds. Earlier trials timed out around 15 minutes.
- **September 2026 acceptance.** By 1 September, the school had accepted a server upgrade after a separate status check, with the maintenance agent still enrolled. By 12 September, a real guardian lookup had produced a classroom alert and name playback. On 16 September, the school accepted version 1.5.0 after smoke and independent health checks.
- **1 December 2026 acceptance.** I ran smoke checks, accepted the upgrade and confirmed version and readiness in a separate request.
- **27 November 2026 test run.** 842 .NET tests passed (689 school and 153 vendor) with PostgreSQL 17 available for the database-backed tests. There were zero failures or skips.
