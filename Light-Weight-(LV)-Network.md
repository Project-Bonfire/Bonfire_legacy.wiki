In order to transmit the classified information to a central System Health Monitoring Unit for fault management, different approaches can be taken. One way is using an additional network, which we name it in this work Light-Weight (LV) network. The LV network isolates the fault information propagation system from the main NoC through which the actual data (packet) is transmitted. 

Some of the features that make a router in the LV network light-weight compared to the main NoC, are as follows: 
    * Using a data-width of 11 bits (for transmitting classified fault information)
    * Using FIFOs with depth of one flit

Fig. 1 shows an overview of the same router architecture, but with credit-based flow control. 

<img src = "https://cloud.githubusercontent.com/assets/7483294/19738609/c29aa504-9bc0-11e6-8caf-ce54b9bedf02.png"  align="middle" alt="Figure1"> 

**Figure 1.** High level overview of the NoC router with credit-based flow control
