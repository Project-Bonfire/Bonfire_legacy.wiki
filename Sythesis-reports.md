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
| Arbiter       |             |
| FIFO Control part          |            |


Checkers synthesis results (checkers are fully combinational)

|               | err_LBDR_Req_onehot | err_LBDR_Req_allzero | err_LBDR_dst_addr_checker | err_LBDR_Req_Local | Total              |
|---------------|---------------|---------------|---------------|---------------|---------------|
| LBDR checkers       | 58            |               |               |               |               | 
| Arbiter checkers          | 32            |               |               |               |               | 
| FIFO control part checkers          | 255           |               |               |               |               |
