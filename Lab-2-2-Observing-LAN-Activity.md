How did you find the Ethernet interface to use for Wireshark?

I ran the "ipconfig" command and found my interface with the IP address assigned. 

Did you use any filters to find your ping packets?

I used the "icmp" filter to find my ping packets. 

Where did you find the MAC addresses within the network packets?

When I click the specific packet, the MAC addresses appear in the Src or "source" and Dst or "destination" which is the second line starting with "Ethernet II" 

I made use of the "getmac /v" command to find the MAC address of my NIC. I also used the "ipconfig /all" command throughout the lab. 