The implementation of the FIFO (without packet dropping capability) in the NoC router with credit-based flow control is illustrated in Fig. 1. In this FIFO, the read and write pointers are both encoded as one-hot. The FIFO depth is assumed to be 4 slots and each slot can store one flit (which is 32 bits). 

<img src = "https://cloud.githubusercontent.com/assets/7483294/19738905/b4fd847e-9bc1-11e6-8654-2c3d33885485.png"  align="middle" alt="Figure1"> 

**Figure 1.** Overview of the FIFO (without packet dropping) in NoC router with credit-based flow control