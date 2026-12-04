# VPN & Secure Remote Access

**Focus:** VPN protocols, remote access, and firewall controls

## Objective
Practice remote-access security using pfSense and understand the firewall rules required for VPN operation.

## Coursework and lab activities
- Studied IPsec remote access and MOBIKE client mobility.
- Worked through explicitly permitting IPsec traffic when automatic pfSense rules are disabled.
- Identified IKE (`UDP/500`), NAT traversal (`UDP/4500`), and ESP (`IP protocol 50`).
- Practiced OpenVPN split-tunnel concepts and network restrictions.
- Reviewed the importance of narrow permissions, logging, and change documentation.

## Key takeaways
- A VPN tunnel does not replace least-privilege internal firewall policies.
- Management and VPN traffic should be appropriately limited and logged.
- NAT traversal and client mobility affect remote connectivity.

## Skills
`pfSense` · `IPsec` · `IKE` · `NAT-T` · `ESP` · `OpenVPN` · `Remote access`

## Evidence to add
- [ ] Sanitized VPN and firewall settings
- [ ] Connectivity validation screenshots
- [ ] Approved configuration excerpts without keys or credentials

> Training-lab documentation only.
