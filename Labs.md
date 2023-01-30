NET-150 Labs:

Lab 1-1 (1.19.23):
- Part one went over the "ping" command and "ipconfig" having us find information based off of it. Part two had us use the "tracert" and "nslookup" command to find information. 
- some useful commands I will use in the future:
     - ipconfig
     - ipconfig/all
     - ping
     - tracert
     - nslookup
- Although I did not have any roadblocks, I think that memorizing these commands is essential to my work in this class and future classes. 

Lab 2-1 (1.23.23):
- For this lab we set up Packet Tracer and learned some of the basics. We needed to successfully set up a network inside packet tracer and then send a successful ping to one of the PC's
- To deploy workstations and switches, you must go to the bottom and select one of the many different options. In End Devices you will find PC's to drag and drop. Switches are located at the bottom.
- To find cables you can click on the small lightening bolt at the bottom.
- To access the command prompt you can go into the desktop part of the PC and select Command Prompt
- To display all ports, type in netstat to the CMD

Lab 2-2 (1.26.23)
- For this lab we worked on finding MAC addresses and using Wireshark. Honestly, I feel as though this lab was a little confusing for me for some reason, as I wasn't sure I was finding the right information. I definitely want to look more into that. 
- MAC addresses can be found using the command ipconfig /all
- MAC address stands for Media Access Control. 
- It identifies the NIC (Network Interface Card)
- Block ID is the first 6 characters, and Device ID is the last 6 characters
- Wireshark is a network monitoring tool that can be very helpful when opening certain packets
- You can search for different protocols in Wireshark using the search bar to narrow down results.

Lab 3-2 (1.30.23)
- In this lab we worked with a partner to ping each others computer and find the MAC address associated with the source and destination. 
- ARP (Address Resolution Protocol) maps a dynamic IP address to a permanent physical machine located in a LAN (Local Area Network).
- I figured out my errors in the last lab, as I did not select the Ethernet 3 option, therefor not allowing me to see the ICMP options. 
- When using Wireshark, be sure to start a capture, carry out your commands, and then stop the capture. 
- When done with this, you can locate the source and destination MAC addresses under the ethernet tab at the bottom.