# IT-Service-Desk-

## Recurring VPN connection failures

Use this guidance when the VPN client cannot connect or disconnects soon after connecting, especially when multiple users report the same symptoms.

### Information to collect

Ask each affected user to provide:

- Device name and operating system
- VPN client version and profile name
- Exact error message and the time of each failed attempt, including time zone
- Whether the failure occurred during connection or after connecting
- Confirmation that ordinary internet access works
- Confirmation that the current IT-provided profile and server address are in use, and that sign-in and MFA completed

Do not request passwords, MFA codes, or other authentication secrets.

### Safe troubleshooting and escalation

- Keep endpoint protection and firewall controls enabled. Do not ask users to bypass or disable them.
- Avoid repeated profile changes or certificate workarounds; refer certificate errors to IT.
- Escalate recurring reports to the VPN/network team with the collected details and timestamps. Correlate reports across users and devices.
- Have IT investigate VPN service health and logs around the reported times, including certificate validity, server reachability, connection timeouts, and disconnect reasons. Check for common patterns across affected users before making configuration changes.
- Keep users updated while the investigation is in progress. If connectivity is needed urgently, direct them to their approved IT support channel.
