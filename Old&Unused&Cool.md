## SafeLog

A **very good way** that I programmed to safely store data on the SD. Doesn't write as fast as writing the blocks sequentially, but writes the blocks in a way that if the power is cutted at any given time, no actual data will be lost. The code still present at extras/removedCodesButStillGreat/pmmSd/alloc . I will leave it there as I spent some weeks working on it and I refuse to delete it.

However, it was very **complex** as you can see in the sheet link below, and my coding on it wasn't the best. It made the PMM code A LOT faster (up to 5 times faster), as the writing on the SD is the bottleneck; but, it was hard to understand and mantain. To "Keep It Simple, Stupid" (https://en.wikipedia.org/wiki/KISS_principle), I removed it from the main code, so I won't have to explain to the new members of the team. Who cares if we have a log of 100000 or 500000 cycles?

https://docs.google.com/spreadsheets/d/1vbrBCPJ5dJP6Yq7RvuGx8oFh8h78LvzUr5uZzyJfAIE

***

## DataLog

The old best way to transmit the variables by telemetry.

![DataLog Package](https://i.imgur.com/hOwwVf5.png)

Designed to work with the DataLogInfo (below!)


***

## DataLogInfo

With this, the receiver didn't have to know by the code about what the transmitter would send. He would get to know at real time. Glorious times.

![DataLogInfo Package](https://i.imgur.com/So9gGm0.png)
