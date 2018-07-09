[Comprehensive description](https://technet.microsoft.com/pt-pt/library/cc783142(v=ws.10).aspx)

#### Quick summary
- A _manager_ is a device responsible to periodically query the monitored systems. It runs a Network Management Station. 
- A monitored system (device) provides information about its configuration and performance. It runs an _agent_.
- A monitored devices specifies what information (exposed as variable) it can provide via the MIB: a hierarchical organization of management data expressed as OIDs. OIDs are defined by a global standard.
- Ports: when using UDP for transport, an agent receives requests on port 161 and returns responses to port 161; a manager receives requests by agents on port 162. Sending can occur on any port.

#### SNMP messages [IETF RFC1157](https://tools.ietf.org/html/rfc1157)
- _Trap_: from agents to manager; explanation [here](https://www.noction.com/blog/snmp_traps_explained)
- _GetRequest_: A manager-to-agent request to retrieve the value of a variable or list of variables. Agent is specified by an IP address passed in the message. Returns a Response.
- _GetNextRequest_: A manager-to-agent request to discover available variables and their values. Returns a Response.
- _GetBulkRequest_: A manager-to-agent request for multiple iterations of GetNextRequest. Returns a Response.
- _SetRequest_: A manager-to-agent request to change the value of a variable or list of variables. Returns a Response with newly set values.
- _InformRequest_: Acknowledged asynchronous notification between managers or a manager and an agent.
