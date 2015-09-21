Welcome to the py-networkscan wiki!

This is my first project which will scan the network the local system is on every 10 minutes and when there is a new system found it will run a vuln scan against the new system.

The script will first import nmap, and then will run an OpenVAS scan against the target.

All info will be fed into a riak database and an alert will be sent to the admin.

At least, that's the goal...