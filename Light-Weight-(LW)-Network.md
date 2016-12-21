In order to transmit the classified information to a central System Health Monitoring Unit for fault management, different approaches can be taken. One way is using an additional network, which we name it in this work Light-Weight (LW) network. The LW network isolates the fault information propagation system from the main NoC through which the actual data (packet) is transmitted. 

Some of the features that make a router in the LW network light-weight compared to the main NoC, are as follows: 
* Using a data-width of 11 bits (for transmitting classified fault information)
* Using FIFOs with depth of one flit

It should be noted that in the LW router, the local port is divided to two parts: it accepts the packets ejected from the local port of the main NoC router, but when it wants to send data, packets can only be ejected to the Processing Element (PE). Fig. 1 shows an overview of the LW network along with the main NoC. For simplicity, details are not illustrated. 


<img src = "https://cloud.githubusercontent.com/assets/7483294/20517394/8c58ec4c-b0a3-11e6-9d54-d2c57beb2344.png"  align="middle" alt="Figure1"> 

**Figure 1.** High level overview of the LW network along with the main NoC

The general assumption is that LW network is fault free; or rather the probability for errors to be on a smaller area in comparison to the actual On-chip interconnect is low.