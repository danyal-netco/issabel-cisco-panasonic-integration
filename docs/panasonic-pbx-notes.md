# Panasonic PBX configuration notes

The engineer reports configuring Panasonic PRI card CO mode and clock synchronization, inbound DID-to-extension routing, and outbound trunk selection and dialing rules.

## Inbound

- Verify the PRI trunk is configured and in service.
- Assign the incoming DID to its intended extension or destination.
- Confirm the number format delivered by Cisco matches the configured DID.

## Outbound

- Configure/select the appropriate PRI trunk group and access permissions.
- Define the outside-line access code and outbound route to the PRI group.
- Review digit handling so Cisco receives the expected dialing pattern.
- Verify the selected PRI channel and the called digits during an authorized test call.

Exact Panasonic maintenance-console menu names, group numbers, digit stripping rules and model-specific parameters were not supplied. These notes describe the workflow, not an exact reproducible Panasonic backup. The engineer recalled a multi-stage access-code/trunk-selection sequence involving 9; the exact sequence remains unverified.

For the direct SIP scenario, the next SIP hop is the telecom SBC; for the Issabel scenario, it is Issabel. For the dual PRI deployment, the exact brand-to-port mapping is unknown.
