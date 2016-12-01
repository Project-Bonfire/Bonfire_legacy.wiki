Fig. 1 shows an overview of the architecture of the NoC router written in VHDL with simple design (without Virtual Channels (VCs)) and with CTS/RTS handshaking for flow control.

<img src = "https://cloud.githubusercontent.com/assets/7483294/14721466/29629d3c-080f-11e6-82b5-402e5311a1b6.png"  align="middle" alt="Figure1"> 

**Figure 1.** High level overview of the NoC router with CTS/RTS handshaking


* Checker Extraction Method: The main Idea here is to go into details of the architecture and extract relevant  checkers. To do so, we need a systematic approach for checker selection. One way to do that is to extract the flow chart of the system and check all the paths and also extract higher level information about these parts. This approach is rather expensive since we are checking every property of the circuit at the lowest level.
   * [[LBDR Checker Extraction]]
   * [[FIFO Checker Extraction]]
   * [[Arbiter Checker Extraction]]
   * [[Checkers supplementary results]] 
* [[Data-Path error detection/correction mechanisms]] 