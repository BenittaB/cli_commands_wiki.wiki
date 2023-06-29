# What is the traceroute command in Linux?
Prints the route that a packet takes to reach the host. This command is useful when you want to know about the route and about all the hops that a packet takes. 

# Syntax
`traceroute [options]  host_Address [pathlength]`

# Basic usage
`traceroute <destination>`

Shows the route to host from the local machine and it also prints details about all the hops that it visits in between.

# Options

## -4
Use ip version 4 i.e. use IPv4

`traceroute -4 google.com`


## -6
Use ip version 6 i.e. use IPv6

`traceroute -6 google.com`


## -F
Do not fragment packet.

`traceroute -F google.com`


## f first_ttl
Start from the first_ttl hop (instead from 1).

`traceroute -f 10 google.com`


## -g gate
Route the packet through gate.

`traceroute -g 192.168.43.45 google.com`

## -m max_ttl
Set the max number of hops for the packet to reach the destination.Default value is 30.

`traceroute -m 5 google.com`


## -n
Do not resolve IP addresses to their domain names.

`traceroute -n google.com`


## -p port
Set the destination port to use. Default is 33434.

`traceroute -p 20292 google.com`

## -q nqueries
Set the number of probes per each hop. Default is 3.

`traceroute -q 1 google.com`

## packetlen
The full packet length. Default length is 60 byte packets.

`traceroute google.com 100`
