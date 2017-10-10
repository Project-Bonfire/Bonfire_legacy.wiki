1. Clone the repository
2. open a terminal and navigate to the Bonfire directory
3. make sure that your modelsim works properly from your terminal
4. use the simulate.py script to generate and simulate the system.
5. all the simulation files would be stored in Bonfire/tmp/simul_temp folder


***

### Examples
* `python simulate.py -D 4 -credit_based_FC -Rand 0.1 -PS 8 8 -sim 10000 -end 11000` generates a 4X4 mesh NoC with credit based flow control and connects it to random traffic pattern generators with injection rate of 0.1 and packet length of 8. the script finally will inject the packets until 10000 ns. and runs the simulation for 110000. 

* `python simulate.py -D 2 -credit_based_FC -packet_drop -FC -FI -NI_Test -SHMU -Rand 0.01 -PS 8 8 -sim 10000 -end 11000` generates a 2x2 credit based router with packet dropping FIFO and Fault injectors with SHMU mapped on processing elements. (the Testbench fakes the PEs).


***

### Detailed Example for running simulation of a 4x4 2D Mesh NoC
1. Go to https://github.com/Project-Bonfire/Bonfire
2. Click -> Clone or download
3. Copy the address and then in terminal on your computer type: 
git clone [paste the address]
4. Change your CAD environment to Mentor Graphics to be able to use ModelSim/QuestaSim: 
cad -> cad -> 2
5. Go to Bonfire folder
6. Make sure you have python installed. Type: 

`python simulate.py -D 4 -credit_based_FC -Rand 0.01 -PS 8 8 -sim 10000 -end 11000`

This will simulate a 4x4 2D Mesh NoC with credit-based flow control Bonfire router. You can of course change the packet injection rate and packet length and simulation time. 

7. Simulation will automatically run and show the waveform of the important signals. 
8. If simulation is successfull and all packets and flits are transmitted successfully, you should be able to see that the number of lines in received.txt and sent.txt files match. Also, the program shows the results after exiting ModelSim. You should see packet loss was 0.00% if everything went fine. 
