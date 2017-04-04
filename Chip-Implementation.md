## 1st chip

The Following figure shows an actual chip implementation (along with a high-level block diagram of the modules inside it) of a control part of a channel of the router with handshaking flow control along with the corresponding control part checkers (checkers for LBDR, Arbiter and control part of FIFO). Pre-layout Synthesis has been performed using AMS 0.18 um CMOS technology library.

<img width="650"   src="https://cloud.githubusercontent.com/assets/7483294/22196829/70b6c220-e14f-11e6-9fac-8790e7fd07d9.png">

<img width="650"   src="https://cloud.githubusercontent.com/assets/7483294/21045050/552718cc-be07-11e6-9ed8-ff2afa54f204.png">


***
## 2nd chip
2nd chip's block diagram can be found in the figure below:

<img width="750"   src="https://cloud.githubusercontent.com/assets/6337603/21461254/96301d12-c958-11e6-8860-efe689082bd7.png">

A more abstract version of the block diagram, including 4 processing elements, 4 Network Interfaces, and 4 routers is shown in the following figure: 

<img width="750"   src="https://cloud.githubusercontent.com/assets/7483294/24674273/8a487de8-1983-11e7-8307-5714dc78fc31.png">


For fault injectors, since we want to test the checkers in the second chip, we have located the FI modules in the inputs of checkers (which are fed from internal signals and pseudo- and functional outputs of the main circuit, but not the inputs of the circuit), The structure of the fault injector used and the chain between the router components used for feeding in the fault injection values, compatible with IJTAG interface are shown in the following figures: 

 <img width="750"   src="https://cloud.githubusercontent.com/assets/7483294/24674213/57ae5790-1983-11e7-9de1-d49d9b14d3c4.png">

<img width="750"   src="https://cloud.githubusercontent.com/assets/7483294/24656710/2a127410-194c-11e7-9851-f673124658f7.png">
