All the results are based on AMS 0.18 um CMOS technology library

|               | Combinational | Sequential | Sum   |
|---------------|---------------|------------|-------|
| Arbiter       | 587           | 259        | 846   |
| LBDR          | 194           | 324        | 519   |
| XBAR          | 2173          | 0          | 2173  |
| FIFO          | 5077          | 8893       | 13970 |
| Parity        | 663           | 0          | 663   |
| Hamming       | 5323          | 73         | 5396  |
| CRC           | 299           | 908        | 1207  |
| Router *        | 41672         | 46174      | 87847 |
| Router with control part checkers *| 47698 | 47148 | 94846 |
| Router with Parity * | 44989          | 46174       | 91163 |
| NI            | 22601          | 34438       | 57040  |

Pseudo-combinational circuits synthesis results

|               | Area |
|---------------|---------------|
| LBDR          | 217            |
| Arbiter *      | 685           |
| FIFO Control part *      | 259        |


Checkers synthesis results (checkers are fully combinational)

|               | Area |
|---------------|---------------|
| LBDR checkers         | 338            |
| Arbiter checkers *    | 392           |
| FIFO Control part checkers *      | 381        |