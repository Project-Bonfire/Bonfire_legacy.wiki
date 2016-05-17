## Online fault detection in NoC Router

In this project, we have utilized the concept of online fault detection. To this end, we introduce additional circuitry, in form of modules called as **_concurrent online checkers_**, in order to detect single stuck-at faults (stuck-at 0 (SA0) and stuck-at 1 (SA1)) during the operation of the system. In general, we exploit two types of checkers, one group for the data-path of the router and the links connecting the routers, and the other group for the control part of the NoC router. The checkers are devised for the pseudo-combinational version of the circuit under test, in which all the sequential components (such as registers or Flip-Flops (FFs)) are broken and therefore the final circuit under test would have a set of primary inputs/outputs, plus some pseudo- inputs/outputs. This allows us to evaluate the checkers for all possible combinations of valid input stimuli to the circuit, when single stuck-at faults occur at different locations in the circuit. The evaluation of the checkers is based on a framework which takes into account an initial set of checkers for the module under examination. These checkers are introduced based on the functionality of the circuit and the properties that should hold between the inputs and outputs of it (in form of hardware assertions). The main goal is to keep the logic of checkers as simple as possible, thus, it would be desirable that the total area of a checker would not exceed the area of the module it is checking. Another important parameter is latency, which means that the checkers must be able to capture the fault at the same clock cycle it has occurred or with minimum possible fault detection latency (since we are focusing on the concurrent online feature of the checkers). The framework used for evaluating the checkers tries to find the set of checkers that can achieve a target CEI (Checkers' Efficiency Index) And FC (Fault Coverage), while considering the minimization aspect. To this end, a greedy heuristic is used, which tries to choose checkers which have detected the most number of faults and adding them one by one to the set of accepted checkers, until the target CEI and FC requirements are met, while at the same time making sure that the total area of the obtained checkers does not exceed 100% (larger than the module under test). For more details regarding the checkers and the framework for evaluation of the checkers, the reader is referred to the following publications [1-4].

### 1. NoC Router control part checkers

The control part of the NoC router in this project (which can also apply to most NoC routers in general) consists of the following components: 
* FIFO control part
* Routing Logic (LBDR)
* Arbitration logic (Arbiter)

### 1.1. Pseudo-combinational version of FIFO control part

As the checkers for the data-path of our NoC router are separated, we separated the data-path of FIFO from its control part, in order to propose the checkers for the control part. The control part of the FIFO includes the following input and output ports at its interface: 

* Inputs
  * DRTS (Detect Ready To Send) from previous router/NI
  * Read_en (Read Enable) signals from the arbitration modules (read_en_N, read_en_E, read_en_W, read_en_S, read_en_L)
* Outputs
  * CTS (Clear to Send) to previous router/NI
  * empty_out (Empty signal) to routing logic

The resulted pseudo-combinational version of the control part of the FIFO includes the following inputs and outputs. As it can be seen, some of the inside components had generated memory modules, which are broken and takes as pseudo-inputs and pseudo-outputs to the interface of the module. Also, for the sake of higher FC and CEI, we took some of the other internal signals out to the interface in order to check some properties that must hold for them:

* Inputs
  * DRTS (Detect Ready To Send) from previous router/NI
  * Read_en (Read Enable) signals from the arbitration modules (read_en_N, read_en_E, read_en_W, read_en_S, read_en_L)
  * CTS_out (Cleat To Send) (which is a pseudo-input, denoting the previous value of CTS)
  * read_pointer (Read pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-input, denoting the previous value of the read pointer)
  * write_pointer (Write pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-input, denoting the previous value of the write pointer)

* Outputs
  * CTS_in (Cleat To Send) to previous router/NI (which is a pseudo-output, denoting the current value of CTS)
  * read_pointer_in (Read pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-output, denoting the current value of the read pointer)
  * write_pointer_in (Write pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-output, denoting the current value of the write pointer)
  * empty_out (Empty signal) to routing logic
  * full_out (Empty signal) taken from internal signals of FIFO (taken to the interface for evaluating CEI and FC by checkers)
  * read_en_out (Empty signal) to routing logic (taken to the interface for evaluating CEI and FC by checkers)
  * write_en_out (Empty signal) to routing logic (taken to the interface for evaluating CEI and FC by checkers)

### 1.2. FIFO control part checkers

Based on the primary inputs/outputs and pseudo-inputs/outputs inferred from the logic of the control part of the FIFO, the follower checkers are introduced (which correspond to the properties that must always hold). In other words, if the property in a checker does not hold, it becomes one, otherwise (if the logic is working properly), it becomes zero: 

1. **err_FIFO_control_part_DRTS_CTS**: When FIFO has not received a request, it can not send Clear to Send (When DRTS is zero, CTS must be zero).
2. **err_FIFO_read_pointer_update**: If there is a request for reading from the FIFO (one of the read_en signals is active) and the FIFO is not empty, read pointer must be updated.
3. **err_FIFO_read_pointer_not_update**: If there is no request for reading from the FIFO or the FIFO is empty, read pointer must not be updated (it must remain the previous value).
4. **err_FIFO_write_pointer_update**: If there is a request for writing to the FIFO and the FIFO is not full, write pointer must be updated.
5. **err_FIFO_write_pointer_not_update**: If there is no request for writing to the FIFO or the FIFO is full, write pointer must not be updated (it must remain the previous value). 
6. **err_FIFO_full_empty**: The FIFO cannot be full and empty at the same time.
7. **err_FIFO_empty**: If read_pointer and write_pointer are pointing to the same location, empty must be high (active).
8. **err_FIFO_full**: If read_pointer is pointing to one location after write_pointer (in a circular manner), full must be high (active).

***

## References

**[1]** B. Niazmand, R. Hariharan, V. Govind, G. Jervan, T. Hollstein and J. Raik, "Extended checkers for Logic-Based Distributed Routing in Network-on-Chips," 2014 14th Biennial Baltic Electronic Conference (BEC), Tallinn, 2014, pp. 77-80.

**[2]** P. Saltarelli, B. Niazmand, J. Raik, R. Hariharan, G. Jervan and T. Hollstein, "A Framework for Comprehensive Automated Evaluation of Concurrent Online Checkers," Digital System Design (DSD), 2015 Euromicro Conference on, Funchal, 2015, pp. 288-292.

**[3]** P. Saltarelli, B. Niazmand, R. Hariharan, J. Raik, G. Jervan and T. Hollstein, "Automated minimization of concurrent online checkers for Network-on-Chips," Reconfigurable Communication-centric Systems-on-Chip (ReCoSoC), 2015 10th International Symposium on, Bremen, 2015, pp. 1-8.

**[4]** Pietro Saltarelli, Behrad Niazmand, Jaan Raik, Vineeth Govind, Thomas Hollstein, Gert Jervan, and Ranganathan Hariharan. 2015. A Framework for Combining Concurrent Checking and On-Line Embedded Test for Low-Latency Fault Detection in NoC Routers. In Proceedings of the 9th International Symposium on Networks-on-Chip (NOCS '15). ACM, New York, NY, USA, , Article 6 , 8 pages.