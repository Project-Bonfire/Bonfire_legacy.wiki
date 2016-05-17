## Online fault detection in NoC Router

In this project, we have utilized the concept of online fault detection. To this end, we introduce additional circuitry, in form of modules called as **_concurrent online checkers_**, in order to detect single stuck-at faults (stuck-at 0 (SA0) and stuck-at 1 (SA1)) during the operation of the system. In general, we exploit two types of checkers, one group for the data-path of the router and the links connecting the routers, and the other group for the control part of the NoC router. 

### NoC Router control part checkers

The control part of the NoC router in this project (which can also apply to most NoC routers in general) consists of the following components: 
* FIFO control part
* Routing Logic (LBDR)
* Arbitration logic (Arbiter)



The rest ...