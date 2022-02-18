**Lessons Learned** - Analysis of massive PCAP files in Wireshark can be effectively parsed with custom scripts.  While Wireshark has extensive tools for summary and discovery, repetitive targeted analysis can be conducted through custom scripts and used in the future as well.  Data analysis capability is a key part of effective network monitoring.

**Situation** - A large PCAP file is provided with many ip addresses and services running. 

**Goal** - Find all the services, mac addresses, and ip addresses running over the interface.  Specify 10 hosts with their ip, mac, and port.  

**Solution** - Download to a CSV file.  Run the following python script for identifying IP addresses with multiple connections over the interface.  Name the CSV file: 'pcapMAC'

Addresses with multiple entries in the resulting list are the target addresses.

pcapDissector.py
__________

```python

import csv

pcapMAC = open("pcapMAC", "r")
pcapMACwrite = open("pacpMACsumm", "w")

IpPortList = []


with open('pcapMAC') as file:
        reader = csv.reader(file, delimiter=',')
        lineCount = 0
        
        for row in file:
                rowItems = row.split(",")
                SrcIP = rowItems[2]
                SrcMac = rowItems[3]
                
                DestIP = rowItems[4]
                DestMac = rowItems[5]
                
                SrcPort = rowItems[7]
                DestPort = rowItems[8]
                
                IpPortList.append((SrcIP,SrcMac,SrcPort))
              
IpPortList_set = set(IpPortList)

Unique_IpPortList = (list(IpPortList_set))

Unique_IpPortList.sort()



for item in Unique_IpPortList:
        print(item[0] + '   ' + item[1] + '   ' + item[2])
       

```
        
                

