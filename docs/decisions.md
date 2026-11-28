# Design decisions

## Keep the pickup decision at school

I chose a local registry over a hosted authorization service so that an internet interruption does not stop a registered family from using the school LAN. The school keeps the photos and runs the server, which makes remote maintenance part of operating the product.

## Capture the period at the gate and resolve the room at submission

A pupil can attend morning and afternoon programs in different rooms. A single room field on the pupil cannot represent both, and reading the clock again at the photo step could change a visit already in progress. The server keeps the initial period and resolves each accepted pupil's active program when sending the alert.

## Pair one classroom device to each physical room

I replaced a shared classroom credential with individual pairing so staff can replace a PC and retain its room record. Re-pairing changes the device identity, and a late disconnect from the old session leaves the new connection intact. Releasing the room's device slot requires explicit deletion.

## Enroll families before their portraits arrive

At the start of term, requiring reference portraits would have kept authorized families waiting to register. Staff can enroll them first. The kiosk still requires a live arrival photo and the server still checks the guardian link; the reference portraits join the teacher's view when they arrive.

## Charge for the new link and serialize the last spend

I derive the school's balance from an append-only ledger. A separately editable balance could drift from the entries that explain it. Creating a new metered link takes a PostgreSQL transaction advisory lock around the balance check and charge, so competing enrollments wait on that lock.
In the integration test, one transaction spends the final credit while a second enrollment waits. After the first commits, the second declines without creating a link. Existing families can use the pickup flow at zero balance.

## Correct vendor grants with a new entry

Editing an issued grant would erase the original accounting decision. The vendor appends a correction and locks the original grant row to cap the total corrected amount. The school applies a valid batch in one transaction and identifies each grant by a stable ID on retry.
A correction can take the school's balance below zero, and the history still shows why. The vendor panel shows net issuance alongside the last balance the school reported, which predates any grants returned in that reply.

## Prepare name audio outside the pickup request

Calling the speech provider from the kiosk would make the alert wait for the internet and require a provider credential at school. I put synthesis behind a tenant-scoped vendor broker and run the school request in the background. The broker reserves tenant and global quota before synthesis. A retry can reuse a completed clip within the cache window. A pickup alert never waits for audio: a new or renamed pupil's alerts are visual until the worker has prepared the clip.

## Limit remote support to signed operations

A persistent support tunnel passed an external test, but the school connection allowed ordinary HTTPS and rejected the WebSocket upgrade. I chose short outbound polls for signed, time-limited jobs. The operator can check health, request logs and manage upgrades without opening an inbound maintenance port. Adding another operation requires implementing a new job type.

## Recover the database and executable together

Copying the old binaries back cannot undo a database migration. I checkpoint PostgreSQL before switching versions and record the upgrade phase on disk so an interrupted rollback can resume. The checkpoint needs temporary disk space, and writes pause while the operator verifies the candidate and chooses whether to accept it or roll back.
