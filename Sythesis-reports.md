All the results are gate counts

|               | Combinational | Sequential | Sum   |
|---------------|---------------|------------|-------|
| Arbiter       | 91            | 36         | 127   |
| LBDR          | 32            | 45         | 77    |
| XBAR          | 255           | 0          | 255   |
| FIFO          | 535           | 1197       | 1732  |
| Parity        | 109           | 0          | 109   |
| Router        | 5025          | 6390       | 11415 |
| Router_Parity | 5470          | 6345       | 11815 |
| NI            | 1296          | 2430       | 3726  |

Pseudo-combinational circuits synthesis results

|               | Area |
|---------------|---------------|
| LBDR          | 36            |
| Arbiter       | 117            |
| FIFO Control part  (not finalized)      | 42         |


Checkers synthesis results (checkers are fully combinational)

|               | Area | Checkers' Efficiency Index (CEI) | Fault Coverage (FC) |
|---------------|---------------|---------------|---------------|
| LBDR checkers         | 58            | 98.985 %          | 99.755 %          |
| Arbiter checkers (not finalized)    | 57            | 73.795 %          | 92.284 %          |
| FIFO Control part checkers  (not finalized)      | 67         | 61.266 %          | 80.875 %          |