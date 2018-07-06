### [SNMP](https://en.wikipedia.org/wiki/Simple_Network_Management_Protocol) (Simple Network Message Protocol)
A management information base (MIB) describes the structure of the management data of a device subsystem. It uses a hierarchical namespace containing object identifiers (OID). Each OID identifies a variable that can be read or set via SNMP.

[MIB-2](https://tools.ietf.org/html/rfc1213) defines SNMP variables (OID=1.3.6.1.2.1) and contains:
- System(1) [OIDs](https://tools.ietf.org/html/rfc1156#page-9)
- Interfaces(2) [OIDs](https://tools.ietf.org/html/rfc1156#page-11)
- IP(4) [OIDs](https://tools.ietf.org/html/rfc1156#page-26)
- ICMP(5) [OIDs](https://tools.ietf.org/html/rfc1156#page-43)
- TCP(6) [OIDs](https://tools.ietf.org/html/rfc1156#page-53)
- UDP(7) [OIDs](https://tools.ietf.org/html/rfc1156#page-62)
- Transmission(10) [OIDs](https://tools.ietf.org/html/rfc1213#page-8)
- SNMP(11) [OIDs](https://tools.ietf.org/html/rfc1213#page-8)

_(x)_ Number indicates extension of parent OID. Specific OIDs can be queried [here](http://www.oid-info.com/).

Build upon [MIB](https://tools.ietf.org/html/rfc1156#page-9) which contains the list of OIDs initially introduced. MIB-2 only comments on changes and new OIDs.