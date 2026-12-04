# pfSense Firewall, VLANs & DMZ Segmentation

**Focus:** Network segmentation, routing, and firewall policy

## Objective
Configure a simulated network with separate HR and Development VLANs, inter-VLAN routing, and an isolated DMZ to practice least-privilege access controls.

## Lab environment
- pfSense virtual firewall/router, two switches, and workstation VMs
- VLAN tagging using an **802.1Q trunk**
- HR: `172.30.0.0/24`; Development: `172.30.1.0/24` (training addresses)
- Separate DMZ/OPT1 interface in related exercises

## Work performed
1. Configured test workstation IP settings and default gateways.
2. Worked with pfSense VLAN interfaces and trunk-based inter-VLAN routing.
3. Applied and tested firewall policies between WAN, DMZ, and internal segments.
4. Compared allowed DMZ connectivity with restricted access to internal hosts.
5. Documented address assignments and observed firewall behavior.

## Skills
`pfSense` · `VLANs` · `802.1Q` · `Routing` · `Firewalls` · `Network segmentation`

## Additional evidence to add
- [ ] Sanitized topology diagram
- [ ] VLAN interface and firewall rule screenshots
- [ ] Connectivity test results with interpretation

> This is coursework in a virtual lab. No production firewall configuration is published.
