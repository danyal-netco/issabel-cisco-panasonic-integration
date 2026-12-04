# Issabel & Panasonic PBX Integration via Cisco Voice Gateway

## Overview

Real-world integration of an Issabel IP-PBX with an existing Panasonic PBX through a Cisco 2811 voice gateway. The telecom SIP trunk was registered on Issabel, while Cisco bridged SIP signaling/media and E1 ISDN PRI. The objective was to retain the legacy telephony infrastructure while enabling inbound and outbound calling through the IP-based service.

## Topology

```mermaid
flowchart LR
    A[Telecom SIP service] <-->|Registered SIP trunk| B[Issabel IP-PBX]
    B <-->|SIP / RTP| C[Cisco 2811]
    C <-->|E1 PRI / NET5| D[Panasonic PBX]
    D <--> E[Extensions]
```

Topology is reconstructed from the Cisco backup and the engineer's description. Provider registration and PBX routing settings were not included as full exports.

## Configuration highlights

| Component | Observed configuration |
|---|---|
| Cisco | IOS 15.1, E1 0/0/0, NO-CRC4, PRI timeslots 1–31 |
| ISDN | NET5, network-side emulation, T310 1200, overlap receiving T302 5000 with # terminator |
| SIP | UDP, early offer, G.711 μ-law / A-law, RTP-NTE payload 98 on VoIP dial peer |
| Additional | T.38 fax configuration present; fax interoperability not verified |
| Cisco to Issabel | VoIP dial peer 1, destination pattern `9.T` |
| Cisco to Panasonic | POTS dial peer 11, destination pattern `[1-4]..`, forward all digits |

## Call flow

**Outbound:** Panasonic extension → PRI trunk group → Cisco → Issabel → registered telecom SIP trunk. Cisco's `9.T` pattern selects the Issabel peer for matching numbers. The engineer recalls access code 9; exact PBX digit handling and Issabel prefix stripping are not available.

**Inbound:** Telecom SIP trunk → Issabel → Cisco → Panasonic over PRI → mapped extension. Cisco's `[1-4]..` pattern covers three-digit destinations 100–499. Actual assigned extensions and inbound DID mappings were not supplied.

## Issabel SIP trunk configuration

The supplied peer details are included in [configs/issabel-sip-trunk.conf](configs/issabel-sip-trunk.conf). This is the Cisco-facing peer, not the telecom registration configuration. The Cisco and Issabel example IPs are 192.0.2.20 and 192.0.2.10. The original `contex` spelling has been normalized to `context`; the original `insecure=yes` value is retained as historical information, and its validity depends on the Asterisk version. Review authentication and dial-plan permissions before use.

## Engineering work and challenges resolved

- Diagnosed PRI interconnection issues between Panasonic and Cisco, and end-to-end connectivity with Issabel.
- Reviewed PRI CO mode and clock synchronization on the Panasonic side.
- Investigated inbound and outbound call routing failures across all three systems.
- Corrected Issabel outbound route selection and Panasonic trunk group/access-code routing.
- Configured inbound DID routing and extension destinations.

The above activities are reported by the engineer; precise historical fault logs and acceptance-test records were not supplied.

## Repository files

- [Cisco configuration](configs/cisco-2811.cfg) — sanitized historical IOS backup.
- [Panasonic PBX configuration notes](docs/panasonic-pbx-notes.md) — reported workflow, not a full export.
- [Troubleshooting](docs/troubleshooting.md) — reported fault categories and suggested diagnostic checks.
- [Security notes](docs/security-notes.md) — limitations and hardening considerations.
- [Issabel SIP peer details](configs/issabel-sip-trunk.conf) — sanitized peer settings.

## Security and publication notes

This is a sanitized historical configuration, not a production-ready template. The Cisco 2811 / IOS 15.1 platform is legacy. Original management and voice settings are preserved for technical discussion, not endorsed as a secure baseline. Credentials, serial numbers and identifying addresses have been removed or replaced. Obtain permission to publish customer-derived material before making the repository public.

- Disable unencrypted management services where feasible, restrict management access, use SSH and appropriate authentication, and disable IP source routing. Validate compatibility with the deployed IOS version.
- Restrict SIP signaling and RTP to approved peers; review inbound dial-peer selection and broad dialing patterns to mitigate toll fraud.
- Use supported hardware/software for new production deployments. Do not copy these configurations into live equipment.

- Review `context=from-internal` for excessive outbound dialing permissions and `insecure=yes` for version compatibility and authentication implications. Use a restricted context and validated authentication/ACL policy for new deployments.

## References

- [Cisco IOS Voice Command Reference — destination-pattern](https://www.cisco.com/c/en/us/td/docs/ios/voice/command/reference/vr_book/vr_d1.html)
- [Cisco — Understand Matching Inbound/Outbound Dial Peers](https://www.cisco.com/c/en/us/support/docs/voice/call-routing-dial-plans/14074-in-dial-peer-match.html)
