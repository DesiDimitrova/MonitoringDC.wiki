### Passive monitoring
The process of collecting monitoring information from live traffic by cloning (mirroring) traffic on switch ports. Effectively, tapping into the network. Does not add overhead to the network. Cannot target specific network areas. 

- adhoc packet analysis: clone packets as they cross a switch and pass them trough a protocol analyser such as Wireshark; intensive from operator perspective.
- [traffic collection tools](passiveTools): SNMP, NetFlow, sFlow, etc. 

### Active monitoring 
The process of injecting traffic intro the network and observing its behaviour (through the collection of monitoring metrics) to determine observed performance of live traffic. Adds overhead to the network. Can target specific network areas. 


