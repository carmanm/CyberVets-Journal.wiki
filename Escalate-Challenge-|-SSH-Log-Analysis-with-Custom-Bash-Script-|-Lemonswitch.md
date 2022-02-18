**Lessons Learned** - Knowing the tools of the Linux command line is essential for offensive operations in a variety of circumstances.  In this circumstance, a strong understanding of grep allows for more efficient analysis of directory file systems.  

**Situation** - Search a ssh log file for failed passwords, accepted passwords, and accepted public keys for individual ip addresses.

**Solution** - Use grep command 

1) Search for IP addresses:
```
grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' lemon 
```
-c is count

-o is read by line

-E indicates a regular expression

2) Find IP address with the most entries 
```
cat lemon | grep "Failed password" | grep "10.222.252.81" | wc -l
```

Grep for IP address:
https://www.putorius.net/grep-an-ip-address-from-a-file.html#:~:text=In%20Linux%20you%20can%20use,as%20a%20extended%20regular%20expression.

The following is a bash script I wrote to find it:
```bash
#!/bin/bash

read -p "Enter Log File Name:" LogFileName

read -p "Enter IP Address:" IPAddress;

#6e853fd6c9a3d0216aea061d1dc83290

echo "FAILED ATTEMPTS:"

grep -e "$IPAddress" $LogFileName | grep -c "Failed password"

echo "SUCCESS: "

grep -e "$IPAddress" $LogFileName | grep -c "Accepted password"

echo "ACCEPTED PUBLIC KEY:"

grep -e "$IPAddress" $LogFileName | grep -c "Accepted publickey"

echo "Total Logs: "

grep -c -e "$IPAddress" $LogFileName

```