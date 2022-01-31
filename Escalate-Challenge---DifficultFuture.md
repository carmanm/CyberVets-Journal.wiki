**Situation** - Traverse a SSH log file for failed passwords, public keys, and successful attempts.

**Solution** - The following is the bash script I wrote to find the number of each specified log entry.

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