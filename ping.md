# Introduction
In world of networking, the ability to check if a network device is reachable or not is a basic requirement. One of the tools that can help achieve this is the ping command. The ping command is a tool that sends a signal to a specified network device and waits for a response. It is available in almost all operating systems, including Linux. In this article, we will explore Linux ping command in detail, including its syntax, options and examples.

# What is ping command in Linux?
The ping command in Linux is a utility that helps to test connectivity between two devices on a network. The ping command sends a request to a specified device and waits for a response. The response from the device helps us determine whether the device is available or not. The ping command uses ICMP (Internet Control Message Protocol) packets to communicate with the target device.

# Syntax
`ping [options] [destination]`
* _Options_ − options are arguments that can be passed to ping command to modify its behavior. There are many options available for the ping command, which we will explore in detail later in article.
* _Destination_ − destination is IP address or hostname of device that we want to test connectivity with.

# Basic usage
`ping <destination>`
This command will send ICMP packets to specified destination, and then wait for a response. ping command will continue to send ICMP packets until it receives a response or until it is stopped manually.

# Ping command options
The ping command has many options that can be used to modify its behavior. Some of the commonly used options are −


## -c
Number of ICMP packets that ping command should send.

`ping -c <count> <destination>`

To send five ICMP packets to IP address 192.168.0.1:

`ping -c 5 192.168.0.1`


## -i
Specifies interval between sending ICMP packets.

`ping -i <interval> <destination>`

To send ICMP packets every 5 seconds to IP address 192.168.0.1:

`ping -i 5 192.168.0.1`


## -t
Specifies TTL (Time To Live) value for ICMP packets. The TTL value determines how many network hops ICMP packets can make before they expire. 

`ping -t <ttl> <destination>`

To set TTL value to 64 for ICMP packets sent to IP address 192.168.0.1:

`ping -t 64 192.168.0.1`


## -s
Specifies the size of ICMP packets that the ping command should send. Default size of ICMP packets is 64 bytes. 

`ping -s <packetsize> <destination>`

To send ICMP packets of size 100 bytes to IP address 192.168.0.1:

`ping -s 100 192.168.0.1`

## -v
Enables verbose mode. When verbose mode is enabled, the ping command will display more information about ICMP packets being sent and received.

`ping -v <destination>`

## -f
Enables "flood" mode. When flood mode is enabled, ping command will send ICMP packets as fast as possible, without waiting for a response.

`ping -f <destination>`

> **Note**: `-f option` should be used with caution, as it can cause network congestion.


## -q
Enables quiet mode. When quiet mode is enabled, the ping command will not display ICMP packets being sent and received.

`ping -q <destination>`

# Examples

##To test connectivity to a specific device
`ping 192.168.0.1`

This command will send ICMP packets to IP address 192.168.0.1 and wait for a response.

## To test connectivity and limit number of ICMP packets
`ping -c 5 192.168.0.1`

This command will send 5 ICMP packets to IP address 192.168.0.1 and then stop.


## To test connectivity and change interval between ICMP packets
`ping -i 5 192.168.0.1`

This command will send ICMP packets to IP address 192.168.0.1 every 5 seconds.


## To test connectivity and set TTL value for ICMP packets.
`ping -t 64 192.168.0.1`

This command will set TTL value to 64 for ICMP packets sent to IP address 192.168.0.1.


## To test connectivity and change size of ICMP packets
`ping -s 100 192.168.0.1`

This command will send ICMP packets of size 100 bytes to IP address 192.168.0.1.


## To test connectivity and enable verbose mode
`ping -v 192.168.0.1`

This command will enable verbose mode and display more information about ICMP packets being sent and received.


## To test connectivity and enable flood mode
`ping -f 192.168.0.1`

This command will enable flood mode and send ICMP packets as fast as possible.