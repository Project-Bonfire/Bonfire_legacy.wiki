## Online fault detection in NoC Router

In this project, we have utilized the concept of online fault detection. To this end, we introduce additional circuitry, in form of modules called as **_concurrent online checkers_**, in order to detect single stuck-at faults (stuck-at 0 (SA0) and stuck-at 1 (SA1)) during the operation of the system. In general, we exploit two types of checkers, one group for the data-path of the router and the links connecting the routers, and the other group for the control part of the NoC router. The checkers are devised for the pseudo-combinational version of the circuit under test, in which all the sequential components (such as registers or Flip-Flops (FFs)) are broken and therefore the final circuit under test would have a set of primary inputs/outputs, plus some pseudo- inputs/outputs. This allows us to evaluate the checkers for all possible combinations of valid input stimuli to the circuit, when single stuck-at faults occur at different locations in the circuit. The evaluation of the checkers is based on a framework which takes into account an initial set of checkers for the module under examination. These checkers are introduced based on the functionality of the circuit and the properties that should hold between the inputs and outputs of it (in form of hardware assertions). The main goal is to keep the logic of checkers as simple as possible, thus, it would be desirable that the total area of a checker would not exceed the area of the module it is checking. Another important parameter is latency, which means that the checkers must be able to capture the fault at the same clock cycle it has occurred or with minimum possible fault detection latency (since we are focusing on the concurrent online feature of the checkers). The framework used for evaluating the checkers tries to find the set of checkers that can achieve a target CEI (Checkers' Efficiency Index) And FC (Fault Coverage), while considering the minimization aspect. To this end, a greedy heuristic is used, which tries to choose checkers which have detected the most number of faults and adding them one by one to the set of accepted checkers, until the target CEI and FC requirements are met, while at the same time making sure that the total area of the obtained checkers does not exceed 100% (larger than the module under test). For more details regarding the checkers and the framework for evaluation of the checkers, the reader is referred to the following publications [1,2,3].

### NoC Router control part checkers

The control part of the NoC router in this project (which can also apply to most NoC routers in general) consists of the following components: 
* FIFO control part
* Routing Logic (LBDR)
* Arbitration logic (Arbiter)

### 1.1 FIFO control part Checkers



***

## References