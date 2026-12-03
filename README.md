# Guardian Pickup (VeliGeldi)

**At a kindergarten gate, a wrong handover is the failure that matters, so the system routes the evidence and the teacher makes the call. I built and run authorized pickup for a private kindergarten in Türkiye. It has been in daily use since August 2026, and the school logs [2,000+ classroom alerts sent each month](docs/operations.md#measured-field-results).**

A guardian identifies at the entrance kiosk and takes an arrival photo. The school server sends it over the LAN to the child's classroom, next to the registered portraits, and the pupil's name is read out once the audio is ready. I kept authorization on the school's own Windows PCs so registered families can still pick up during internet interruptions, which made remote maintenance part of the product: upgrades reach the server through the school's filtered connection as signed maintenance jobs, and a PostgreSQL checkpoint lets me restore the previous executable together with its database. Pickup credits are usage-based, and a single transaction lets only one of two competing enrollments spend the last one.

![Entrance kiosk keypad and classroom alert with the arrival photo and reference portraits](assets/door-to-classroom.png)

*The kiosk and classroom client running with an invented family. The teacher sees the arrival photo beside the registered portraits.*

<sub>The school and vendor applications are proprietary.</sub>

## At a glance

| Part | Responsibility |
| --- | --- |
| Entrance kiosk | Accepts a national ID number, phone number or ID-card scan, offers sibling selection and captures the arrival photo |
| School staff panel and server | Staff enroll families individually or from Excel, manage pickup permissions and room assignments, and see display acknowledgments. ASP.NET Core, EF Core, PostgreSQL 17 and SignalR |
| Classroom client | An Avalonia desktop agent paired to a physical room shows arrivals and plays prepared name audio |
| Vendor licensing and speech | Lets the vendor issue or correct credits, switch license plans, review school balances and prepare name audio through Azure Speech |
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

After the kiosk captures the arrival photo, the server checks active pickup permissions and room assignments again. For each pupil accepted at the photo step, the server saves one notification and sends it over SignalR to that pupil’s assigned room for the saved teaching period. The classroom client queues alerts and restores the day’s history after a reconnect without replaying earlier announcements.

A visit can span the switch from morning to afternoon groups, so the server keeps the teaching period from the first lookup and rechecks authorization and program at the photo step.

## Multi-tenant, usage-based licensing with a consistent credit ledger

On the metered plan, each new guardian-to-pupil authorization costs the school one credit. A PostgreSQL advisory lock serializes the balance check and the charge. In the integration test, one transaction spends the last credit while a second enrollment waits, and the waiting enrollment then declines without creating a link. Registered families can use the kiosk at zero balance.
Each school receives only its own grants and applies them by stable ID, so a retried sync cannot apply a grant twice. The vendor panel shows net credits issued next to the school's last reported balance.

## On-prem delivery and remote upgrades through a restricted school network

The school's filter allowed ordinary HTTPS and rejected a WebSocket support tunnel. I built a Windows agent that polls for signed, time-limited jobs over outbound HTTPS. In September 2026 I used it to install a server upgrade and accepted the release after a separate version and readiness check.
I cut the number of package files by about half. The smaller package completed a [school upgrade dry run in September 2026](docs/operations.md#measured-field-results).

## The school hosts its registry and pickup photos

The family registry, pickup history and photos live on the school server, and pickup decisions never wait for the internet. Credit sync sends aggregate counters and operational identifiers. For spoken names, the school sends the pupil's name and a request ID to the vendor broker, which holds the Azure Speech credentials, so no provider key sits on a school PC.

## Key decisions

- **Pair the device to the room.** Replacing a classroom PC keeps the room's identity, and a late disconnect from the old PC cannot mark its replacement offline.
- **Prepare speech before pickup.** The broker reserves quota before synthesis and a background worker prepares each clip, so a pickup alert never waits for the speech provider.
- **Roll back the database with the executable.** A verified PostgreSQL checkpoint preserves the schema the previous version expects, and recording each upgrade phase lets the operator resume even an interrupted rollback.

## Proof of quality

School CI checks EF Core model drift, applies migrations to an empty PostgreSQL database and runs the regression suite. For tagged releases, Windows checks cover hashes, version and commit, install and upgrade dry runs, and the embedded classroom setup before a draft release is created. [See the dated test results and scope.](docs/operations.md#measured-field-results)

## How I work

I own architecture, releases and field support. I work with school staff on workflows such as enrolling families before portraits arrive, rehearse recovery on school hardware and check the running service around acceptance. I use Claude Code and Codex under repository rules, review changes and own release decisions.

## Read more

- [Architecture and the path of one pickup](docs/architecture.md)
- [Design decisions and trade-offs](docs/decisions.md)
- [School installation, releases and field results](docs/operations.md)

More of my work is on [my profile](https://github.com/berkaybakac) and in its [VeliGeldi index entry](https://github.com/berkaybakac/berkaybakac/blob/main/case-studies.md#veligeldi). Other production case studies: [Turnstile](https://github.com/berkaybakac/turnstile-case-study), [Kadans](https://github.com/berkaybakac/kadans-case-study), [Tellal](https://github.com/berkaybakac/tellal-case-study) and [Retail Price Checker](https://github.com/berkaybakac/retail-price-checker-case-study).
