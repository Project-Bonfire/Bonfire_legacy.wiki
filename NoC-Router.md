Fig. 1 shows an overview of the architecture of the NoC router written in VHDL with simple design (without Virtual Channels (VCs)) and with CTS/RTS handshaking for flow control.

<img src = "https://cloud.githubusercontent.com/assets/7483294/14721466/29629d3c-080f-11e6-82b5-402e5311a1b6.png"  align="middle" alt="Figure1"> 

**Figure 1.** High level overview of the NoC router with CTS/RTS handshaking

Fig. 2 shows an overview of the same router architecture, but with credit-based flow control instead of CTS/RTS handshaking. 

<img src = "https://cloud.githubusercontent.com/assets/7483294/17666031/8fa4d6b4-6313-11e6-8b35-e1bce4ae5a78.png"  align="middle" alt="Figure2"> 

**Figure 2.** High level overview of the NoC router with credit-based flow control

The implementation of the allocator in the NoC router with credit-based flow control is illustrated in Fig. 3. 

<img src = "https://cloud.githubusercontent.com/assets/7483294/17631734/8b2078c2-60da-11e6-8ba7-651ce687b91f.png"  align="middle" alt="Figure3"> 

**Figure 3.** Overview of the allocator unit in NoC router with credit-based flow control
