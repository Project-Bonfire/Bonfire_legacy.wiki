All the results are based on AMS 0.18 um CMOS technology library

|               | Combinational | Sequential | Sum   |
|---------------|---------------|------------|-------|
| Arbiter       | 91            | 36         | 127   |
| LBDR          | 32            | 45         | 77    |
| XBAR          | 255           | 0          | 255   |
| FIFO          | 535           | 1197       | 1732  |
| Parity        | 109           | 0          | 109   |
| Router        | 41672.73          | 46174.46       | 42491.36 |
| Router with control part checkers| 47698.56 | 47148.19 | 94846.75 |
| Router_Parity | 5470          | 6345       | 11815 |
| NI            | 1296          | 2430       | 3726  |

Pseudo-combinational circuits synthesis results

|               | Area |
|---------------|---------------|
| LBDR          | 36            |
| Arbiter       | 117            |
| FIFO Control part *      | 42         |


Checkers synthesis results (checkers are fully combinational)

|               | Area |
|---------------|---------------|
| LBDR checkers         | 58            |
| Arbiter checkers *    | 57            |
| FIFO Control part checkers *      | 67         |