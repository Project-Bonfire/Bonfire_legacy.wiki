All the results are based on AMS 0.18 um CMOS technology library

|               | Combinational | Sequential | Sum   |
|---------------|---------------|------------|-------|
| Arbiter       | 601           | 259        | 860   |
| LBDR          | 211           | 324        | 536   |
| XBAR          | 2173          | 0          | 2173  |
| FIFO one-hot  | 5105          | 8893       | 13999 |
| Router *      | 40515         | 47388      | 87903 |
| Router with control part checkers *| 59414  | 48361  | 107775  |
| Router with Parity * |   43479 |    47388    |  90867 |
| NI            | 22601          | 34438       | 57040  |
| 2x2 Network   |                |             |        |
| 2x2 LV Network (Leight-weight) | 49993       | 40247      | 90240        |

Error Detection and correction units:

|               | Combinational | Sequential | Sum   |
|---------------|---------------|------------|-------|
| Hamming total |    8560       |    0       |  8560 |
| Hamming enc   |    1484       |      0     | 1484  |
| Hamming dec   |    7050       |    0       |  7050 |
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