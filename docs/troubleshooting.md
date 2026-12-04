# Troubleshooting and verification

The incidents below are based on the engineer's account of the deployments. Exact historical commands, logs, menu paths and before/after outputs were not retained in the supplied backups. The CLI commands are suggested diagnostic checks, not recorded test results.

## PRI physical and signaling checks

1. Check the physical E1 connection, card state, framing and clock synchronization at both ends.
2. Verify the intended network/user roles and the ISDN switch type. Confirm Layer 1 is active and Layer 2 is established before testing calls.
3. On Panasonic, review the PRI card CO mode, synchronization settings and compatibility with the Cisco network-side interface. Do not assume identical menu paths or clock settings across PBX models.

```text
show controllers e1
show isdn status
show voice port summary
show dial-peer voice summary
```

## Inbound and outbound call routing

- Inbound: verify the called number received on the relevant trunk, the DID assignment and the destination extension.
- Outbound: check trunk access codes, trunk group selection, routing permissions and the digits actually sent by the PBX. Compare those digits with the Cisco dial-peer destination pattern and the far-end routing policy.
- Trace calls one hop at a time; a healthy PRI link alone does not establish correct call routing.
- Check SIP responses, SDP/codec negotiation and media path if signaling works but audio or DTMF fails. These are recommended checks, not claims that these additional faults occurred.

```text
show call active voice brief
show sip-ua status
```

For controlled troubleshooting, when authorized and supported by the installed IOS:

```text
debug isdn q921
debug isdn q931
debug ccsip messages
debug voip ccapi inout
undebug all
```

Debugging can generate substantial load and expose telephone numbers or signaling data. Use a maintenance window, limit the duration, and redact any collected traces before publication.

## Issabel-specific checks

Check the provider trunk registration separately from the IP-based Cisco peer. In chan_sip environments, `sip show registry` and `sip show peers` may assist. Check outbound route pattern and prefix handling, trunk sequence and inbound routing. Exact menu screenshots and registration credentials are not included.
