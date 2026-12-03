# Architecture

Since August 2026, a private kindergarten has run pickup on its Windows PCs. [Field results](operations.md#measured-field-results).

On the school LAN, ASP.NET Core hosts the kiosk, staff panel, SignalR and workers as one Windows service with EF Core and PostgreSQL 17. Staff enroll families and assign programs. At commissioning, Chrome, the service and the database shared the entrance PC.

A one-time code pairs each Avalonia client to a room. The desktop client rediscovers the server after a LAN address change. The kiosk monitors its configured readiness URL and relaunches Chrome when the server recovers.

Docker hosts the vendor ASP.NET Core licensing and speech service with PostgreSQL. A separate Linux relay behind the same Nginx proxy queues jobs and collects Windows agent results.

## One pickup from gate to classroom

1. **Identify the guardian.** The kiosk accepts phone, national ID or card barcode. The server saves the teaching period and checks active links and eligible programs.
2. **Choose pupils and take the photo.** One match opens the camera directly. Multiple matches offer sibling selection. At photo submission the server rechecks eligibility for the saved period. In v1.5.2, if the rematch finds a single eligible sibling, that pupil can replace the previously selected pupil. From v1.5.3 the saved selection is kept, and the flow returns to selection when a pupil in that set loses eligibility.
3. **Save and route.** For each accepted pupil, the server snapshots the guardian relationship and destination and publishes to the physical room’s SignalR group.
4. **Show the arrival.** The classroom client queues the photo, available reference portraits and prepared name audio. It acknowledges display to the school panel. Staff decide the handover.
5. **Reconnect quietly.** The client reloads today’s saved arrivals without reopening old popups. History can include arrivals whose live alert was missed.

## Trust and data boundaries

**At school.** The registry and room delivery use the LAN. Each paired device joins its room’s SignalR group. Device discovery and media access rely on the school LAN. A separate technical credential controls device administration and manual purges.
The school can change the three-year default retention for pickup history and photos. Cleanup protects active portraits and shared photos with surviving references.

**Licensing.** An authenticated sync returns grants for the requesting tenant. The school reports aggregate inventory, credit counters and its software version. The vendor records its latest snapshot separately from grant delivery, so a failed snapshot write need not hold up credits.

**Speech.** A school worker sends the pupil's name with tenant and request identifiers to the vendor broker. The broker holds the provider credentials, sends the normalized name to Azure Speech and can reuse the resulting audio for up to 24 hours on retry. Before attaching the clip, the worker checks that the name and request still match the pupil's record. Classrooms play the prepared audio from the school LAN.

**Maintenance.** The school initiates HTTPS requests to the relay. Status results include version and readiness. The agent runs only an allowlisted set of typed jobs and rejects any other action.
