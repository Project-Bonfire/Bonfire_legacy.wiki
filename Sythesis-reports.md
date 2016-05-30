All the results are based on AMS 0.18 um CMOS technology library

|               | Combinational | Sequential | Sum   |
|---------------|---------------|------------|-------|
| Arbiter       | 601           | 259        | 860   |
| LBDR          | 211           | 324        | 536   |
| XBAR          | 2173          | 0          | 2173  |
| FIFO one-hot  | 5105          | 8893       | 13999 |
| Router *      | 40515         | 47388      | 87903 |
| Router with control part checkers *| 47698 | 47148 | 94846 |
| Router with Parity * | 44989          | 46174       | 91163 |
| NI            | 22601          | 34438       | 57040  |

Error Detection and correction units:

|               | Combinational | Sequential | Sum   |
|---------------|---------------|------------|-------|
| Hamming enc   |               |            |       |
| Hamming dec   |               |            |       |
| CRC           | 299           | 908        | 1207  |
| Parity        | 663           | 0          | 663   |

Pseudo-combinational circuits synthesis results

|               | Area          |
|---------------|---------------|
| LBDR          | 217           |
| Arbiter       |    685        |
| FIFO Control part | 5582        |


Checkers synthesis results (checkers are fully combinational)

|               | Area          |
|---------------|---------------|
| LBDR checkers |  338         |
| Arbiter checkers    |     392      |
| FIFO Control part checkers      | 973        |