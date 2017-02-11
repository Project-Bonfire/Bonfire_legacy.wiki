The implementation of the allocator in the NoC router with credit-based flow control is illustrated in Fig. 1.

<img src = "https://cloud.githubusercontent.com/assets/7483294/21403995/cd651ac2-c7c7-11e6-953b-0c28da0c821e.png"  align="middle" alt="Figure3"> 

**Figure 1.** Overview of the allocator unit in NoC router with credit-based flow control

### Specifications

* **Allocator (including Arbiter_in and Arbiter_out modules) is a sub-set of router’s control part.** 

* Used for managing the following cases: 
	1. If adaptive routing is used, LBDR can request more than one output port. However, finally, one output port should be chosen as the candidate port for forwarding the packet (flits). This is handled by Arbiter_in module. Arbiter_in is instantiated per each input port. Arbiter_in is implemented using FSM. 
	2. If multiple inputs want to request the same output port, this should be handled in a fair way, in order to avoid contention. This is handled using Arbiter_out module, which implements an FSM-based prioritization mechanism, based on Round-Robin policy. Arbiter_out is instantiated per each output port. 

The round-robin prioritization mechanism in Allocator unit always considers the following order for serving the input requests: 
N-> E-> W-> S-> L ->N -> ... (in a circular manner)

* Allocator is also in charge of keeping track of the credit counter when giving grant to an input request. In addition it also checks the credit_in signals from the next router/NI (used for the flow control) to know when to update the credit counter: 
   1. If credit is given from next router/NI and Allocator has issued a grant to the corresponding output direction (to one of the inputs), that means one flit can leave the current router’s FIFO to be sent to the next router and also the next router has enough slots in FIFO, therefore, the credit counter value at the current router does not change. 
   2. If credit is given from next router/NI, but no grant is given from allocator to any inputs, then the credit counter is incremented (it is checked to make sure it does not overflow). 
   3. If grant is given from allocator to one of the inputs, but credit is not received from the next router/NI, that means the next router/NI’s FIFO has one less free slot, therefore, the credit counter at the current router is decremented (it is checked to avoid underflowing). 