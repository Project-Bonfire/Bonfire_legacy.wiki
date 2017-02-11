## Logic-Based Distributed Routing (LBDR)

### Specifications

* **LBDR is a sub-set of the control part of the router.**

* Used for calculating the candidate output port(s) to forward the packet (flits). 
* Packet (flits) might be chosen to be forwarded to one of the output ports that are connected to the neighbor routers or to the local port (connected to NI and the PE). 
* LBDR does not pass the data through it, it only generates the request!
* Request(s) from LBDR goes (go) to allocator unit, which are then handled. 
* LBDR only goes active on the header flit of a packet. For body flit, it keeps the previous values of the output signals (requests). For tail flit, it deactivates all the requests, in order to show that the packet has ended. 
* LBDR uses 2 sets of configuration bits, (1) connectivity bits (4 bits per router) and (2) routing bits (8 bits per router). Connectivity bits describe the topology, while routing bits describe the set of allowed and prohibited turns (describing the routing algorithm). 
* Connectivity bits are sent to LBDR in its generic part, when instantiated in the router module (Cx_rst). Routing bits are fed into the logic via Rxy_reconf input, which is controlled by the Reconfig input (Reconfiguration command). 
* LBDR only needs the destination address of the packet, which is extracted from the header flit. It also uses the current address of the router. Based on these two addresses, it figures out on which quadrant or direction the destination is located. In the second phase, based on the values of Cx and Rxy bits, it generates the final Request outputs (ONLY for the header flit) (Req_N, Req_E, Req_W, Req_S, Req_L).
* LBDR is instantiated per each input port (similar to FIFO).
* U-turns are not allowed, therefore, for example, North LBDR cannot generated Req_N set as ‘1’. 
* If a Dimension-Ordered Routing (DOR) algorithm such as XY is chosen (Rxy is set to 00111100), The output Requests of LBDR must always follow the one-hot fashion. 
* Since LBDR uses minimal routing, more than two output Requests cannot go active at the same time. 
* If the packet (flit) has reached its destination, then only Req_L can go high and all other requests must be zero. Similarly, if the packet has not reached its destination, Req_L cannot go high. 
