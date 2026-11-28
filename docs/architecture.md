# Architecture

## Parts and responsibilities

The school runs one ASP.NET Core Windows service for its kiosk pages, staff panel, SignalR connections and background workers. It uses EF Core with PostgreSQL 17. At commissioning, the entrance kiosk ran in Chrome on the same PC as the service and database.

A classroom PC runs an Avalonia desktop client that pairs to its physical room with a one-time code. The agent can find the server again after its LAN address changes. The kiosk checks readiness at its configured address and relaunches the browser when the server recovers.

On the vendor side, licensing and speech share an ASP.NET Core application in Docker with its own PostgreSQL database. A separate Linux service behind the same Nginx proxy queues maintenance jobs and collects results from the school's Windows maintenance agent.

## One pickup from gate to classroom

1. **Identify the guardian.** The guardian enters a phone number or national ID number, or scans an ID-card barcode. The server captures the teaching period at this first lookup and finds active guardian links to pupils with an eligible program.
2. **Choose pupils and take the photo.** A single match proceeds to capture. When several pupils match, the guardian can select siblings. The kiosk captures one live arrival photo, and the server checks the eligible pupils again using the period from the initial lookup.
3. **Record and route each alert.** For each accepted pupil the server saves the guardian relationship, pupil and destination as they stood at pickup. It publishes the alert to the SignalR group for the physical room of that pupil's program.
4. **Show the teacher who has arrived.** The desktop agent queues a foreground alert with the live photo and any available reference portraits. It plays the pupil's name if a clip is ready and reports when it displays the alert. Staff see the acknowledgment in their panel and make the handover decision.
5. **Reconnect quietly.** After a disconnect, the classroom client loads today's history without reopening old popups or announcing earlier arrivals.

## Trust and data boundaries

**At school.** Pickup authorization and room delivery use the local registry and LAN. A paired device joins its assigned room's group. Device changes and history removal require a separate technical credential.
The school can change the three-year default retention period for pickup history and photos. Cleanup protects active portraits and checks for surviving references before deleting a file, so siblings can share one arrival photo.

**Licensing.** An authenticated sync returns grants for the requesting tenant. The school reports aggregate inventory, credit counters and its software version. The vendor records its latest snapshot separately from grant delivery, so a failed snapshot write need not hold up credits.

**Speech.** A school worker sends the pupil's name with tenant and request identifiers to the vendor broker. The broker holds the provider credentials, sends the normalized name to Azure Speech and can reuse the resulting audio for up to 24 hours on retry. Before attaching the clip, the worker checks that the name and request still match the pupil's record. Classrooms play the prepared audio from the school LAN.

**Maintenance.** The school initiates HTTPS requests to the relay. Status results include version and readiness. The agent runs only an allowlisted set of typed jobs and rejects any other action.
