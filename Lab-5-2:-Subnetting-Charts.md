Special Items To Include In Your Tech Journal:

What steps would you take to subnet a network?

First, I would have to determine how many subnetworks I needed. This would determine my subnet mask and how many hosts would be usable on each subnet. I would then determine the subnetwork address of each subnetwork, which would incrementally go up based on the number of hosts. For example, the increment for /27 would be .32 because there are 32 valid hosts. After this, I would get the broadcast address of each subnet. This is simply one below the subnetwork address increment. After this, I determine the lowest and highest host address. The lowest of the first would start at .1, and I would add the increment to the lowest host address of the previous subnet. I do the converse for the highest. 

Given a subnet network address, how would you determine...

The broadcast address?

This is simply one below the subnetwork address increment.

The range of usable IP addresses?

The range can be calculated with the formula "2h - 2". H is equal to the number of host bits. 
