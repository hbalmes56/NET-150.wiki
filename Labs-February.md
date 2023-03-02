Lab 3-1 (2.6.23)
- in this lab we used wireshark to interact with ARP protocols
- We needed to view and determine the source and destination of the MAC addresses sending and receiving the ARP broadcast.
- Commands used: arp -d, netsh interface ip delete arpcache

Lab 4-1 (2.9.23)
- In this lab we used packet tracer to set up a basic 4 PC and switch LAN system and had them interact with one another.
- We needed to find the MAC address of the PC's 
- show the MAC addresses of all the PC' connected to the switch
- Ping each of the PC's from PC0
- ensure that all MAC addresses of the PC's are viewable from the switch's CLI tab

Lab 4-2 (2.9.23) 
- In this lab I used packet tracer to analyze a simple routed network and how pinging looks through traffic
- I needed to set up default gateways and IP addresses
- I then pinged PC1 and PC2 from PC0
I observed the MAC addresses from the ping going across the network.

Lab 4-3 (2.11.23)
- In this lab we set up a simple network using a router, server, laptop, and two switches
- We used simulation mode to capture packets that were sent and received in the network
- To save a configuration on a router, you can go into the config tab, then his save under the NVRAM tab
- I struggled to find out how to turn on the ports on the router at first, so I will keep this in mind with future assignments. 

Lab 5-1 (2.17.23)
- In this lab we put together 3 different networks that were able to communicate with each other
- Unfortunately, my packet tracer would not let me ping one PC from one network to another PC from a different network (the packets failing at the router)
- The second half of the lab made us install a sniffer to analyze the packets being sent. 
- Since my pings were not working I installed the sniffer in a different spot
- Hopefully if I were to completely re-do the lab the pings would work
- We had to address what would be different if the sniffer was connected to a hub instead of a switch
- I had to do research on that since my sniffer would not connect to either of them
_ I attempted lots of troubleshooting but could not figure out why this was happening.

Lab 6-2 (3.2.23)
- In this lab we were creating a network with a subnet of /27 
- Each IP needed to have a subnetting mask of 255.255.255.224
- Although my ping was "host unreachable" it still went through
- I was told not to worry about this as we would be covering it in the next class
- I took pictures of the PDU table showing my pinging attempts.