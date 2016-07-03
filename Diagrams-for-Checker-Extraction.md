The main Idea here is to go into details of the architecture and extract relevant checkers. To Do so, we need a systematic approach for checker selection. One way to do that is to extract the flow chart of the system and check all the paths and also extract higher level information about these parts.

This approach is rather expensive since we are checking every property of the circuit at the lowest level.

## LBDR 
![](https://cloud.githubusercontent.com/assets/6337603/16546124/c18fcecc-4149-11e6-9c78-e3a4d9dd29de.png)

We can see that these cases are available for LBDR:
* if (flit = header and empty = 0) then requests should be one hot
* if (flit = header and empty = 1) then all request should keep the previous value
* if (flit = Tail) then all requests should be Zero
* if (flit /= Header and flit /= Tail) then all request should keep the previous value
* We can find 8 checkers that checks the properties of N1, E1, W1 and S1 (shown with arrows)
    * if dst_addr(NoC_size-1 downto NoC_size/2) < cur_addr(NoC_size-1 downto NoC_size/2) then N1 should be 1
    * if dst_addr(NoC_size-1 downto NoC_size/2) >= cur_addr(NoC_size-1 downto NoC_size/2) then N1 should be 0
    * if cur_addr((NoC_size/2)-1 downto 0) < dst_addr((NoC_size/2)-1 downto 0) then E should be 1
    * if cur_addr((NoC_size/2)-1 downto 0) >= dst_addr((NoC_size/2)-1 downto 0) then E should be 0
    * if dst_addr((NoC_size/2)-1 downto 0) < cur_addr((NoC_size/2)-1 downto 0) then W should be 1
    * if dst_addr((NoC_size/2)-1 downto 0) >= cur_addr((NoC_size/2)-1 downto 0) then W should be 0
    * if cur_addr(NoC_size-1 downto NoC_size/2) < dst_addr(NoC_size-1 downto NoC_size/2) then S1 should be 1
    * if cur_addr(NoC_size-1 downto NoC_size/2) >= dst_addr(NoC_size-1 downto NoC_size/2) then S1 should be 0

with these checkers, we can reach 97.0 % coverage already. the only part that is not covered is if the request inputs are generated correctly based on the X1 signals. To check that, we can build the following checkers:

* if flit_type = "001" and empty = '0' then Req_N_in should be equal to (N1_out and not E1_out and not W1_out)
* if flit_type = "001" and empty = '0' then Req_E_in should be equal to ((E1_out and not N1_out and not S1_out) or (E1_out and N1_out) or (E1_out and S1_out)))
* if flit_type = "001" and empty = '0' then Req_W_in should be equal to ((W1_out and not N1_out and not S1_out) or (W1_out and N1_out) or (W1_out and S1_out)) )
* if flit_type = "001" and empty = '0' then Req_S_in should be equal to (S1_out and not E1_out and not W1_out)
* if ( flit_type = "001" and empty = '0' then Req_L_in should be equal to (not N1_out and not E1_out and not W1_out and not S1_out) )

as an extension, we can have a higher level checker that checks Req_L_in as well:
* if flit_type is header and empty is 0 and cur_addr = dst_addr then Req_L_in should be '1'

With these checkers, we get to 100% coverage.

## FIFO
![](https://cloud.githubusercontent.com/assets/6337603/16546111/0556ae60-4149-11e6-90b8-45caa2b213fe.png)

## Arbiter
![](https://cloud.githubusercontent.com/assets/6337603/16544899/232e3266-411f-11e6-880e-b792cfc33385.png)