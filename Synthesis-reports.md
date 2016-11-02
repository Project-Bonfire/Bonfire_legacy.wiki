All the results are based on AMS 0.18 um CMOS technology library.

**Synthesis results for router with Handshaking-based flow control:**

|               | Combinational | Sequential | Total   |
|---------------|---------------|------------|-------|
| Arbiter       | 601           | 259        | 860   |
| LBDR          | 211           | 324        | 536   |
| XBAR          | 2173          | 0          | 2173  |
| FIFO one-hot  | 5105          | 8893       | 13999 |
| Router 32-bit      | 42801         | 48361      | 91163 |
| Router 32-bit with full set of control part checkers | 61923  | 48361  | 110285  |
| Router 32-bit with full set of control part checkers with localization | 62375  | 48361  | 110736  |
| Router 32-bit with dominant control part checkers | 58875  | 48361  | 107237  |
| Router 32-bit with control part and Parity checkers * |   |       |  |
| Network Interface (NI)            | 22601          | 34438       | 57040  |
| Counter Threshold Module          | 897            | 1168        | 2065   |

**Synthesis results for router with Credit-based flow control:**

|               | Combinational | Sequential | Total   |
|---------------|---------------|------------|---------|
| Arbiter_in    | 646          | 194       | 841    |
| Arbiter_out   | 496          | 194       | 691    |
| Allocator     | 6677         | 2596      | 9274   |
| LBDR          | 237          | 324       | 561    |
| XBAR          | 2173         | 0         | 2173   |
| FIFO one-hot  | 5464         | 8893      | 14357  |
| FIFO one-hot with packet dropping and parity checker integrated  | 6762      | 9282   | 16045  |
| FIFO one-hot with packet dropping and flit saving and parity checker integrated  | 6759      | 9282   | 16042 |
| FIFO one-hot with packet dropping and fault classifier support and parity checker integrated  | 6768      | 9282   | 16050 |
| Router 32-bit | 45426        | 48686     | 94112  |
| Router 32-bit with packet dropping, counter threshold fault classifier and LV support | 75104        | 59981     | 135085 |
| Counter Threshold fault classifier | 903        | 1168     | 2071 |


**Synthesis results for Light-Weight (LV) router and LV network:**

|                  | Combinational | Sequential | Total   |
|------------------|---------------|------------|---------|
| Arbiter_out      | 462           | 194        | 657     |
| Allocator        | 2909          | 1298       | 4208    |
| LBDR             | 237           | 324        | 561     |
| XBAR             | 886           | 0          | 886     |
| FIFO             | 324           | 843        | 1168    |
| Router LV 11-bit | 10375         | 7140       | 17515   |
| LV Packetizer    | 2167          | 3505       | 5673   |

**Error Detection and correction units:**

|               | Combinational | Sequential | Total   |
|---------------|---------------|------------|-------|
| Hamming total |    8560       |    0       |  8560 |
| Hamming enc   |    1484       |      0     | 1484  |
| Hamming dec   |    7050       |    0       |  7050 |
| CRC           | 299           | 908        | 1207  |
| Parity (as a stand-alone module in router)       | 663           | 0          | 663   |
| Packet dropping mechanism + parity checker (in FIFO) * |         |      | |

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