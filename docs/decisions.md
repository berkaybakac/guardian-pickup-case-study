# Design decisions

## Keep pickup on the school LAN

A private kindergarten has run the local registry, classroom alerts and photo storage since August 2026. I chose on-premises authorization so registered families can use the school LAN during internet interruptions. That choice makes remote maintenance part of the product. [Field results](operations.md#measured-field-results).

## Capture the period at the gate and resolve the room at submission

Pupils can attend morning and afternoon programs in different rooms. The server preserves the period from lookup and uses each pupil’s eligible program at submission. A single room field or a second clock read could route an in-progress visit differently.

## Pair one classroom device to each physical room

I replaced a shared classroom credential with individual pairing so staff can replace a PC and retain its room record. Re-pairing changes the device identity, and a late disconnect from the old session leaves the new connection intact. Releasing the room's device slot requires explicit deletion.

## Enroll families before their portraits arrive

At the start of term, requiring reference portraits would have kept authorized families waiting to register. Staff can enroll them first. The kiosk still requires a live arrival photo and the server still checks the guardian link; the reference portraits join the teacher's view when they arrive.

## Charge for the new link and serialize the last spend

I sum ledger entries for the balance. Charges, grants and corrections add entries. A PostgreSQL transaction advisory lock protects the metered check and spend. The integration test holds it while spending the final credit and confirms the waiting enrollment declines without a link. Existing pickups work at zero balance.

## Correct vendor grants with a new entry

Editing an issued grant would erase the original accounting decision. The vendor appends a correction and locks the original grant row to cap the total corrected amount. The school applies a valid batch in one transaction and identifies each grant by a stable ID on retry.
A correction can take the school's balance below zero, and the history still shows why. The vendor panel shows net issuance alongside the last balance the school reported, which predates any grants returned in that reply.

## Prepare name audio outside the pickup request

A school worker requests name audio from a tenant-scoped vendor broker. The broker holds Azure Speech credentials, reserves tenant and global quota, and can reuse completed audio during the retry window. The classroom can show an alert before the clip exists.

## Limit remote support to signed operations

The school filter rejected a persistent WebSocket tunnel. Short outbound HTTPS polls deliver signed, time-limited jobs for health checks, logs and upgrades without an inbound maintenance port. Each new operation needs a typed job.

## Recover the database and executable together

Copying the old binaries back cannot undo a database migration. I checkpoint PostgreSQL before switching versions and record the upgrade phase on disk so an interrupted rollback can resume. The checkpoint needs temporary disk space, and writes pause while the operator verifies the candidate and chooses whether to accept it or roll back.
