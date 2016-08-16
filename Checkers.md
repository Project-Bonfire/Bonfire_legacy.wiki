## Online fault detection in NoC Router

**_(This page is outdated and needs to be updated.)_**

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
  * CTS_out (Clear To Send) (which is a pseudo-input, denoting the previous value of CTS)
  * read_pointer (Read pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-input, denoting the previous value of the read pointer)
  * write_pointer (Write pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-input, denoting the previous value of the write pointer)

* Outputs
  * CTS_in (Clear To Send) to previous router/NI (which is a pseudo-output, denoting the current value of CTS)
  * read_pointer_in (Read pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-output, denoting the current value of the read pointer)
  * write_pointer_in (Write pointer of FIFO) taken from internal signals of FIFO (which is a pseudo-output, denoting the current value of the write pointer)
  * empty_out (Empty signal) to routing logic
  * full_out (Empty signal) taken from internal signals of FIFO (taken to the interface for evaluating CEI and FC by checkers)
  * read_en_out (Empty signal) to routing logic (taken to the interface for evaluating CEI and FC by checkers)
  * write_en_out (Empty signal) to routing logic (taken to the interface for evaluating CEI and FC by checkers)

### 1.2. FIFO control part checkers

Based on the primary inputs/outputs and pseudo-inputs/outputs inferred from the logic of the control part of the FIFO, the following checkers are introduced (which correspond to the properties that must always hold). In other words, if the property in a checker does not hold, it becomes one, otherwise (if the logic is working properly), it becomes zero: 

1. **err_FIFO_control_part_DRTS_CTS**: When FIFO has not received a request, it can not send Clear to Send (When DRTS is zero, CTS must be zero).
2. **err_FIFO_read_pointer_update**: If there is a request for reading from the FIFO (one of the read_en signals is active) and the FIFO is not empty, read pointer must be updated.
3. **err_FIFO_read_pointer_not_update**: If there is no request for reading from the FIFO or the FIFO is empty, read pointer must not be updated (it must remain the previous value).
4. **err_FIFO_write_pointer_update**: If there is a request for writing to the FIFO and the FIFO is not full, write pointer must be updated.
5. **err_FIFO_write_pointer_not_update**: If there is no request for writing to the FIFO or the FIFO is full, write pointer must not be updated (it must remain the previous value). 
6. **err_FIFO_full_empty**: The FIFO cannot be full and empty at the same time.
7. **err_FIFO_empty**: If read_pointer and write_pointer are pointing to the same location, empty must be high (active).
8. **err_FIFO_full**: If read_pointer is pointing to one location after write_pointer (in a circular manner), full must be high (active).
9. **err_FIFO_write_pointer_onehot**: The read_pointer of FIFO must follow the one-hot fashion (both the previous value and the current value).
10. **err_FIFO_read_pointer_onehot**: The write_pointer of FIFO must follow the one-hot fashion (both the previous value and the current value).

### FIFO Control Part checkers' Detection Absolute Weights

| Checker name               | Checker Weight (no. of detections) |
|---------------|---------------|------------|-------|
| err_FIFO_write_pointer_onehot       | 4350            |
| err_FIFO_read_pointer_onehot          | 4160            |
| err_FIFO_write_pointer_not_update          | 3445           |
| err_FIFO_empty          | 1200           |
| err_FIFO_read_pointer_not_update          | 1120           |
| err_FIFO_read_pointer_update          | 560           |
| err_FIFO_control_part_DRTS_CTS          | 380           |
| err_FIFO_full          | 300           |
|err_FIFO_full_empty| 160  |
|err_FIFO_write_pointer_update| 135 |

<img src = "https://cloud.githubusercontent.com/assets/7483294/15654931/8fa0da94-2698-11e6-9d8d-aa852a06b038.png"  align="middle" alt="Figure1" width="500px"> 

***


### 1.3. Pseudo-combinational version of LBDR

The pseudo-combinational version of the routing logic (LBDR) has the following primary and pseudo- inputs and outputs at its interface: 

* Inputs 
  * empty, from the input FIFO
  * flit_type, encoded as one-hot, which is extracted from the data coming from FIFO and going to the crossbar switch (XBAR) (001: Header flit, 010: Body flit, 100: Tail flit)
  * dst_addr, which is extracted from the header flit of the packet coming from the FIFO and going to the crossbar switch (XBAR), and denotes the destination address ID of the packet. It is parameterized based on the network size (NoC_size). By default, it can be set to 4 bits, which can cover the address ID from 0 to 15 (0000 to 1111 in binary)
  * Req_N_FF, Req_E_FF, Req_W_FF, Req_S_FF, Req_L_FF, which store the previous values of the requests for output generated by the LBDR logic (because of using XY routing, they must follow the one-hot fashion).

* Outputs
  * Req_N_in, Req_E_in, Req_W_in, Req_S_in, Req_L_in, which store the current values of the requests for output generated by the LBDR logic (because of using XY routing, they must also follow the one-hot fashion).

### 1.4. LBDR checkers

Based on the primary inputs/outputs and pseudo-inputs/outputs inferred from the LBDR logic, the following checkers are introduced (which correspond to the properties that must always hold). Similar to the previous checkers, if the property in a checker does not hold, it becomes one, otherwise (if the logic is working properly), it becomes zero: 

1. **err_LBDR_Req_onehot**: If empty is zero (If FIFO is not empty), Request outputs of LBDR must be one-hot.
2. **err_LBDR_Req_allzero**: If empty is one (If FIFO is empty), all the Request outputs of LBDR must be zero.
3. **err_LBDR_dst_addr_checker**: Depending on the location of the destination node with respect to the current node, if wrong requests from LBDR go active, there is a fault.
4. **err_LBDR_Req_Local**: If the header flit has reached its destination node, the L output request of LBDR must go active and others must be zero

### LBDR checkers' Detection Absolute Weights

| Checker name               | Checker Weight (no. of detections) |
|---------------|---------------|------------|-------|
| err_LBDR_Req_onehot       | 1276            |
| err_LBDR_Req_allzero          | 832            |
| err_LBDR_dst_addr_checker          | 436           |
| err_LBDR_Req_Local          | 46           |

<img src = "https://cloud.githubusercontent.com/assets/7483294/15372731/88637f4a-1d4a-11e6-90a0-a54d6ef6e946.png"  align="middle" alt="Figure2" width="500px"> 

***

### 1.5. Pseudo-combinational version of Arbiter

The pseudo-combinational version of the arbitration logic (Arbiter) has the following primary and pseudo- inputs and outputs at its interface: 

* Inputs 
  * Req_N, Req_E, Req_W, Req_S, Req_L, which denote the requests coming from the LBDR modules of different input ports (because of using XY routing, they must follow the one-hot fashion).
  * DCTS (Detect Clear To Send), which detects the CTS signal from the input FIFO of the next router/NI (for hand-shaking)
  * RTS_FF, which stores the previous value of the RTS signal (used for signaling the next router that the data on the output port is valid)
  * state, which is taken from the internal signal of the Arbiter, it shows previous value of the state of the arbiter (normally it is not encoded as one-hot, but for better detectability of faults, we can assume them as one-hot). State shows the arbiter has in which condition according to the grant given previously (maybe) to one of the requesting inputs. 

* Outputs 
  * Grant_N, Grant_E, Grant_W, Grant_S, Grant_L, which are the grant signals from the Arbiter sent to the corresponding FIFOs. Each grant is generated based on the request that comes from the LBDR of an input port. Only of the grant signals can go active at a time. 
  * Xbar_sel, which is encoded as one-hot, and controls the select line of the XBAR. The XBAR is implemented as a one-hot Multiplexer (MUX). The reason for choosing one-hop is better detectability of single stuck-at faults. 
  * RTS_FF_in, which stores the current value of the RTS signal (used for signaling the next router that the data on the output port is valid)
  * state_in, which is taken from the internal signal of the Arbiter, it shows the current value of the state of the arbiter (normally it is not encoded as one-hot, but for better detectability of faults, we can assume them as one-hot). State shows the arbiter has in which condition according to the grant given previously (maybe) to one of the requesting inputs. 

### 1.6. Arbiter checkers

Based on the primary inputs/outputs and pseudo-inputs/outputs inferred from the Arbiter logic, the following checkers are introduced (which correspond to the properties that must always hold). Similar to the previous checkers, if the property in a checker does not hold, it becomes one, otherwise (if the logic is working properly), it becomes zero: 

1. **err_Arbiter_Grants_onehot**: Arbiter Grants must be one-hot.
2. **err_Arbiter_Xbar_sel_onehot**: Arbiter select lines for Crossbar Switch must be one-hot.
3. **err_Arbiter_state_onehot**: If we make the state variable of the arbiter (state_in) one-hot, it must follow the one-hot fashion.
4. **err_Arbiter_no_req_Grant**: If there is no request for arbitration and the next router/NI is also not ready to receive any flits, the arbiter must not active any Grant signals in its output.

### Arbiter checkers' Detection Absolute Weights

| Checker name               | Checker Weight (no. of detections) |
|---------------|---------------|------------|-------|
| err_Arbiter_state_onehot       | 18239            |
| err_Arbiter_Xbar_sel_onehot          | 5084            |
| err_Arbiter_Grants_onehot          | 1891           |
| err_Arbiter_no_req_Grant          | 15           |

<img src = "https://cloud.githubusercontent.com/assets/7483294/15372276/6f40c39e-1d48-11e6-93c2-1e7e81785101.png"  align="middle" alt="Figure3" width="500px"> 

***

### Checkers Efficiency and Fault Coverage results

|               | Checkers' Efficiency Index (CEI) | Fault Coverage (FC) |
|---------------|---------------|---------------|
| LBDR checkers         | 98.985 %          | 99.755 %          |
| Arbiter checkers *    | 73.795 %          | 92.284 %          |
| FIFO Control part checkers *      | 90.901 %          | 96.157 %          |

***

## References

**[1]** B. Niazmand, R. Hariharan, V. Govind, G. Jervan, T. Hollstein and J. Raik, "Extended checkers for Logic-Based Distributed Routing in Network-on-Chips," 2014 14th Biennial Baltic Electronic Conference (BEC), Tallinn, 2014, pp. 77-80.

**[2]** P. Saltarelli, B. Niazmand, J. Raik, R. Hariharan, G. Jervan and T. Hollstein, "A Framework for Comprehensive Automated Evaluation of Concurrent Online Checkers," Digital System Design (DSD), 2015 Euromicro Conference on, Funchal, 2015, pp. 288-292.

**[3]** P. Saltarelli, B. Niazmand, R. Hariharan, J. Raik, G. Jervan and T. Hollstein, "Automated minimization of concurrent online checkers for Network-on-Chips," Reconfigurable Communication-centric Systems-on-Chip (ReCoSoC), 2015 10th International Symposium on, Bremen, 2015, pp. 1-8.

**[4]** Pietro Saltarelli, Behrad Niazmand, Jaan Raik, Vineeth Govind, Thomas Hollstein, Gert Jervan, and Ranganathan Hariharan. 2015. A Framework for Combining Concurrent Checking and On-Line Embedded Test for Low-Latency Fault Detection in NoC Routers. In Proceedings of the 9th International Symposium on Networks-on-Chip (NOCS '15). ACM, New York, NY, USA, , Article 6 , 8 pages.