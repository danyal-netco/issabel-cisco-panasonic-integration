# Security notes
## Scope

This is a sanitized historical configuration, not a production-ready template. The Cisco 2811 / IOS 15.1 platform is legacy. Original management and voice settings are preserved for technical discussion, not endorsed as a secure baseline. Credentials, serial numbers and identifying addresses have been removed or replaced. Obtain permission to publish customer-derived material before making the repository public.

- Disable unencrypted management services where feasible, restrict management access, use SSH and appropriate authentication, and disable IP source routing. Validate compatibility with the deployed IOS version.
- Restrict SIP signaling and RTP to approved peers; review inbound dial-peer selection and broad dialing patterns to mitigate toll fraud.
- Use supported hardware/software for new production deployments. Do not copy these configurations into live equipment.

- Review `context=from-internal` for excessive outbound dialing permissions and `insecure=yes` for version compatibility and authentication implications. Use a restricted context and validated authentication/ACL policy for new deployments.
