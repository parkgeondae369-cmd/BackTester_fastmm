open_source : https://github.com/ziyangliu-666/FastMM
<br>Thank you for making this project open source :)

1. struct XmmParams 
<br> *1. quote venue instrument.
<br> *2. hedge venue instrument.
<br> *3. maker order qty. 0.001(default)
<br> *4. expected profit : 2bps : 0.02%.
<br> *5. expected slippage : 1bps . 
<br>>>const Ratio width = p.edge_bps + fees + p.slippage_bps;
<br> *6. max IOC slippage tolerance in bps : 5bps.
<br> *7. EWMA Basis  : 60s
<br>&emsp;<img width="600"  alt="image" src="https://github.com/user-attachments/assets/da511cfc-6763-4a02-8536-cc266acd9ab1" />
<br><img width="300"  alt="image" src="https://github.com/user-attachments/assets/67e2cd44-f8b9-49b3-a58b-0b80ebfb624b" />
<br><br>*8.ref price
<br>>> 0 : mid / 1 : microprice
<br> *9. Mark Basis : default = false.
<br> *10.  carry.
<br> 11. unhedge max  : 0.005.
<br> 12. skip requoting if fair value hasn't moved enough : 1tic.
<br> 13. book update stall : 2s
<br> 16. max_hedge_failures within 60s . : halt 
<br> 17. fallback instrument.
<br> 18.  max IOC slippage tolerance in bps of fallback instrument.
<br> 19. 5 failures in 60s → sit out for 60s while the fallback takes over.
<br> 20. If unhedged too long, reduce the quote position.
<br> 21. de-risk situation : max ioc order qty.
<br> 22. Interval between de-risk orders: 1s.
<br> 23. max IOC slippage tolerance in bps of de-risk  : 10bps.


**The order is: fix risk → fair value (fair) → spread (edge) → execution/cancel (threshold, tolerance) → additional features (carry) → narrow cross-validation.**
