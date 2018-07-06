### Passive monitoring
The process of collecting monitoring information from live traffic by cloning ([port mirroring](https://en.wikipedia.org/wiki/Port_mirroring)) traffic arriving at or departing from one or more switch interfaces (ports). Effectively, tapping into the network. Does not add overhead to the network. Cannot target specific network areas. 

- adhoc packet analysis: clone packets as they cross a switch and pass them trough a  <span title="A protocol analyzer, or “packet sniffer,” is a tool used to intercept traffic, store it, and present it in a decoded, human-readable state. "> _protocol analyser_ </span> such as Wireshark; intensive from operator perspective.
- [traffic monitoring tools](passiveTools): SNMP, NetFlow, sFlow, etc. 

Port mirroring (explained by Juniper): [technical documentation](https://www.juniper.net/documentation/en_US/junos/topics/concept/port-mirroring-qfx-series-understanding.html)\
Port mirroring on a switch [animated](https://www.miarec.com/files/MiaRec/Schemes/Managed_Switch.mp4) \
Packet parser: details on parsing are discussed in [Design Principles for Packet Parsers
](http://klamath.stanford.edu/~nickm/papers/ancs48-gibb.pdf) and [Leaping Multiple Headers in a Single Bound](https://ieeexplore.ieee.org/document/5462139/).

### Active monitoring 
The process of injecting traffic intro the network and observing its behaviour (through the collection of monitoring metrics) to determine observed performance of live traffic. Adds overhead to the network. Can target specific network areas. 


