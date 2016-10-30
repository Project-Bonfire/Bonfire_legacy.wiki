The implementation of the FIFO with packet dopping capability in the NoC router with credit-based flow control is illustrated in Fig. 1. In this FIFO, the read and write pointers are both encoded as one-hot. The FIFO depth is assumed to be 4 slots and each slot can store one flit (which is 32 bits). The flip dropping is handled by an FSM which is integrated into the FIFO and the single bit error is detected by the integrated parity checker. 

<img src = "https://cloud.githubusercontent.com/assets/7483294/19838526/f32c9c42-9ed9-11e6-8bb7-c63a777ca979.png"  align="middle" alt="Figure1"> 

**Figure 1.** Overview of the FIFO with packet dropping in NoC router with credit-based flow control