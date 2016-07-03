The main Idea here is to go into details of the architecture and extract relevant checkers. To Do so, we need a systematic approach for checker selection. One way to do that is to extract the flow chart of the system and check all the paths and also extract higher level information about these parts.

## LBDR 
![](https://cloud.githubusercontent.com/assets/6337603/16544979/07ff2dc0-4123-11e6-84ca-ed43c0033a9b.png)

We can see that these cases are available for LBDR:
* if (flit = header and empty = 0) then requests should be one hot
* if (flit = header and empty = 1) then all request should keep the previous value
* if (flit = Tail) then all requests should be Zero
* if (flit /= Header and flit /= Tail) then all request should keep the previous value
* We can find 8 checkers that checks the properties of N1 to S1

## FIFO
![](https://cloud.githubusercontent.com/assets/6337603/16544870/637355be-411e-11e6-961b-6ab6f4e50eef.png)

## Arbiter
![](https://cloud.githubusercontent.com/assets/6337603/16544899/232e3266-411f-11e6-880e-b792cfc33385.png)