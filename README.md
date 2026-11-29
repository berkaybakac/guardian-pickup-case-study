# Guardian Pickup (VeliGeldi)

**Authorized pickup for a kindergarten: a guardian identifies at the entrance kiosk, and the child's classroom screen shows a real-time alert with the arrival photo and, once its clip is ready, the child's spoken name. It is an on-premises .NET system on the school's Windows PCs, with vendor services for usage-based licensing and speech. As the sole software engineer, I designed and built it and have run it end to end in production at a private kindergarten in Türkiye since August 2026.**

In November 2026 the school's registry held **more than 250 active pupils and more than 500 active guardian-to-pupil links**.

![Entrance kiosk keypad and classroom alert with the arrival photo and reference portraits](assets/door-to-classroom.png)

*The real kiosk and classroom client, rendered with invented test data: the guardian enters an identifier at the door, and the teacher sees the arrival photo next to the registered portraits.*

<sub>The source is private company property; this repository holds no production code or customer data.</sub>

## At a glance

| Part | Responsibility |
| --- | --- |
| Entrance kiosk | Accepts a national ID number, phone number or ID-card scan, offers sibling selection and captures the arrival photo |
| School server | C# and ASP.NET Core on .NET 10, EF Core with PostgreSQL 17 for the registry, SignalR for room delivery |
| Classroom client | An Avalonia desktop agent paired to a physical room shows arrivals and plays prepared name audio |
| Vendor licensing and speech | Issues credits by tenant, reconciles school balances and brokers Azure Speech requests |
| Maintenance | A Windows agent polls a separate Linux relay for signed jobs and returns the results |
| Product website | Explains pickup to schools in Turkish, with CI checks on generated pages and handover wording |

```mermaid
%%{init: {"flowchart": {"diagramPadding": 40}}}%%
flowchart TB
    subgraph School["School LAN"]
        K["Entrance kiosk"]
        S["School server"]
        C["Classroom client"]
        M["Maintenance agent"]
        K -->|Identifier and live photo| S
        S -->|SignalR alert for the room| C
        C -->|Display acknowledgment| S
        M -->|Check or upgrade| S
    end
    subgraph Vendor["Vendor services"]
        V["Licensing and speech"]
        R["Maintenance relay"]
    end
    S --->|Sync credits or request name audio| V
    M -->|Poll for signed jobs over HTTPS| R
    K ~~~ M
```

## Real-time pickup notifications from the gate to the classroom

The guardian identifies at the kiosk and takes a live photo. The server checks each selected child against the guardian's authorized pickup links, stores one notification per child and sends it over SignalR to the physical room of the program the child attends in that teaching period. The classroom client shows alerts in order, plays the child's name when its clip is ready and silently restores the day's history after a reconnect. Staff see when a screen acknowledged an alert and decide when to hand the child over.

A visit can span the switch from morning to afternoon groups, so the server keeps the teaching period from the first lookup and rechecks authorization and program at the photo step.

## Multi-tenant, usage-based licensing with a consistent credit ledger

On the metered plan, each new guardian-to-pupil authorization costs the school one credit. A PostgreSQL advisory lock serializes the balance check and the charge: in the integration test, one transaction spends the last credit while a second enrollment waits, and the waiting enrollment then declines without creating a link. Billing never blocks a pickup: registered families keep using the kiosk at zero balance.
Each school receives only its own grants and applies them by stable ID, so a retried sync cannot apply a grant twice. The vendor panel shows net credits issued next to the school's last reported balance.

## On-prem delivery and remote upgrades through a restricted school network

I deliver server upgrades to the school through its filtered internet connection: the maintenance agent polls over short outbound HTTPS for signed, time-limited jobs, so the school opens no inbound port. I chose this after the school's filter rejected a WebSocket support tunnel that ordinary HTTPS got through. Through that channel I delivered a real server upgrade and accepted it after a separate check of the installed version and readiness.
Removing development-only assets cut the server package from 736 files to 362, and in September 2026 the smaller package completed a [school upgrade dry run](docs/operations.md#measured-field-results) in 14 to 21 seconds.

## The school hosts its registry and pickup photos

The family registry, pickup history and photos live on the school server, and pickup decisions never wait for the internet. Credit sync sends aggregate counters and operational identifiers. For spoken names, the school sends the pupil's name and a request ID to the vendor broker, which holds the Azure Speech credentials, so no provider key sits on a school PC.

## Key decisions

- **Pair the device to the room.** Replacing a classroom PC keeps the room's identity, and a late disconnect from the old PC cannot mark its replacement offline.
- **Prepare speech before pickup.** The broker reserves quota before synthesis and a background worker prepares each clip, so a pickup alert never waits for the speech provider.
- **Roll back the database with the executable.** A verified PostgreSQL checkpoint preserves the schema the previous version expects, and recording each upgrade phase lets the operator resume even an interrupted rollback.

## Proof of quality

In November 2026, **842 automated .NET tests passed** across the school and licensing suites, with PostgreSQL 17 available for the database-backed tests.
School CI checks EF Core model drift, applies migrations to an empty PostgreSQL 17 database and runs the school suite. Its Windows job tests deployment helpers with Pester and rehearses deployment with a synthetic package.
For tagged releases, the Windows job checks SHA-256 hashes, verifies the server and classroom agent version and commit, dry-runs installation and upgrade, and checks the embedded classroom setup payload before GitHub Actions creates a draft release.

## How I work

I own the architecture, the releases and the field support, and I work directly with school staff and my employer on requirements, such as how to enroll a family before its reference portraits arrive. I rehearse database recovery on school hardware and check the running service before I accept an upgrade. I use Claude Code and Codex daily as coding agents under repository rules, review each change and own the release decision.

## Read more

- [Architecture and the path of one pickup](docs/architecture.md)
- [Design decisions and trade-offs](docs/decisions.md)
- [School installation, releases and field results](docs/operations.md)
- [Product website (Turkish)](https://veligeldi.com)

More of my work is on [my profile](https://github.com/berkaybakac). Other production case studies: [Turnstile](https://github.com/berkaybakac/turnstile-case-study), [Kadans](https://github.com/berkaybakac/kadans-case-study), [Tellal](https://github.com/berkaybakac/tellal-case-study) and [Retail Price Checker](https://github.com/berkaybakac/retail-price-checker-case-study).
