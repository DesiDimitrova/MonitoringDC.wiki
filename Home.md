### Passive monitoring
The process of collecting monitoring information from live traffic by cloning ([port mirroring](https://en.wikipedia.org/wiki/Port_mirroring)) traffic arriving at or departing from one or more switch interfaces (ports). Effectively, tapping into the network. Does not add overhead to the network. Cannot target specific network areas. 

- adhoc packet analysis: clone packets as they cross a switch and pass them trough a <span title="A protocol analyzer is a tool (hardware or software) used to capture and analyze signals and data traffic over a communication channel." > protocol analyser </span> such as Wireshark; intensive from operator perspective.
- [traffic collection tools](passiveTools): SNMP, NetFlow, sFlow, etc. 

Port mirroring (explained by Juniper): [technical documentation](https://www.juniper.net/documentation/en_US/junos/topics/concept/port-mirroring-qfx-series-understanding.html)\
Port mirroring on a switch [animated](https://www.miarec.com/files/MiaRec/Schemes/Managed_Switch.mp4) 

### Active monitoring 
The process of injecting traffic intro the network and observing its behaviour (through the collection of monitoring metrics) to determine observed performance of live traffic. Adds overhead to the network. Can target specific network areas. 


