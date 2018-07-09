### [SNMP](https://en.wikipedia.org/wiki/Simple_Network_Management_Protocol) (Simple Network Message Protocol)
A management information base (MIB) describes the structure of the management data of a device subsystem. It uses a hierarchical namespace containing object identifiers (OID). Each OID identifies a variable that can be read or set via SNMP.

#### Setting up SNMP monitoring [link](./SNMP).
#### [MIB-2](https://tools.ietf.org/html/rfc1213) 
Defines SNMP variables (OID=1.3.6.1.2.1) and builds upon [MIB](https://tools.ietf.org/html/rfc1156#page-9) which contains the list of initially introduced OIDs. MIB-2 comments on changes and new OIDs. List of OIDs:
- System(1) [OIDs](https://tools.ietf.org/html/rfc1156#page-9)
- Interfaces(2) [OIDs](https://tools.ietf.org/html/rfc1156#page-11)
- IP(4) [OIDs](https://tools.ietf.org/html/rfc1156#page-26)
- ICMP(5) [OIDs](https://tools.ietf.org/html/rfc1156#page-43)
- TCP(6) [OIDs](https://tools.ietf.org/html/rfc1156#page-53)
- UDP(7) [OIDs](https://tools.ietf.org/html/rfc1156#page-62)
- Transmission(10) [OIDs](https://tools.ietf.org/html/rfc1213#page-8)
- SNMP(11) [OIDs](https://tools.ietf.org/html/rfc1213#page-8)

_(x)_ Number indicates extension of parent OID. Specific OIDs can be queried [here](http://www.oid-info.com/).

### [NetFlow](https://www.cisco.com/c/en/us/products/collateral/ios-nx-os-software/ios-netflow/prod_white_paper0900aecd80406232.html)
A tool which mirrors all traffic (5 tuples) and analyses it on per flow level. Intensive on the switches but high accuracy for IP traffic. Supported by only a subset of switches. 

### Flexible NetFlow
An improvement atop of NetFlow which allows specifying which headers should be extracted. Allows for lower CPU overhead by decreasing the content volume to extract. 

### [sFlow](https://sflow.org/sFlowOverview.pdf)
Tool for sampling traffic on per-packet or per-flow base. Per-packet sampling suffers from non-representative view of the traffic: heavy hitters (flow of high volume) will contribute more to the samples. Per-flow sampling correct for this by sampling the same amount of packets independently of the size of the flow. 

Lower CPU overhead due to hardware implementation in ASIC including by Broadcom, Mellanox, Intel, Marvell, Barefoot Networks, Cavium, and Innovium. Further detail aboutsupport by [Broadcom](https://blog.sflow.com/2015/02/broadcom-asic-table-utilization-metrics.html), [Mellanox](https://community.mellanox.com/docs/DOC-1433) and in [Linux](https://blog.sflow.com/2017/07/). Full list of supporting network equipment appears [here](https://sflow.org/products/network.php). 

### IPFIX
An [IETF standard](https://tools.ietf.org/html/rfc7011) developed on the basis of Cisco NetFlow Version 9. Supports structured **streaming ** telemetry: metrics are collected by Metering Processors and aggregated by an Exporter which streams them to a Collector. Integrated more diverse monitoring information compared to NetFlow and supports variable length fields.