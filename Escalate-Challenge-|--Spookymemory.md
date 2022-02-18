**Lessons Learned** - Data exfiltration stealth is key for attackers not getting noticed.  Having a detailed understanding of the methods of steganography, ciphers, and exfiltration routes allows for the sight for anomalies with well-hidden exfiltration attempts and general offensive stealth. 

**Situation** - The challenge provides a pcap file which contains communication between 2 ip addresses through ICMP communication.

**Goal**- Discover the flag by figuring out how the flag was exfiltrated through these pings.

**Solution** - The exfiltration is being conducted through **time shift**.  This means that time between each ping can be represented as a binary digit, and capturing the time delta between all the pings will translate into binary data exfiltration.  

In Wireshark, change the time display to "**seconds since previously displayed packet**".  Now we can see that each captured packet has a time difference of either .5 or .0 (high and low).  So .5 = 1 and .0 = 0.  

We can export the csv, put it in excel, and find and replace each time difference to show the binary data being exfiltrated.  When converting this to ASCII characters, we are _delighted_ to find they are encrypted.  

We know that the flag is 39 characters, so we can skip the first 30 binary characters, since there are 342 binary characters in the excel file.

To decrypt, we must know that the binary is in XOR encryption and the first character is represented by the first 8 bits (byte).  XOR has a single key for each character in which a XOR operation is conducted.  XOR is done by determining whether the two compared values are different values.

For example: 
1 or 0 = 1
1 or 1 = 0

The following is how we find the key by knowing that the first character is "f".  

10110011 - encrypted binary

01100110 - ASCII "f"

11010101 - KEY

With the key we can take the concatenated binary and convert it with the key using the website:
https://www.dcode.fr/xor-cipher

This should return the flag . . . hopefully.



