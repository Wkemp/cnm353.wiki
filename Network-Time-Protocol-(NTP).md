# Overview
**Network Time Protocol** is designed to allow devices to synchronize their clocks to a standardized time server.  

Ideally, this means synchronizing all clocks to the global time clock. When dealing with security, system logs must be as accurate as possible, where even a few seconds difference can delay or invalidate an investigation into a security incident.  For this reason, it is critical to ensure that all devices, even non-security devices, are properly synchronized.  NTP uses a client-server relationship, where the server is a trusted time source and the clients get their time information from it.  

Cisco Devices can be setup as both client and server.

# Check Current Date and Time
The current date and time of the device can be seen with this command:
```sh
Switch# show clock
```

# Manual Time Changes
To manually set the date and time on a Cisco device, use the following command:
```sh
Switch# clock set <hh:mm:ss MONTH DAY YEAR>
```

* Hours are specified in military time
* Months are specified by their name (full or 3 letter abbreviation)
* Years are specified in 4 digit format.

# Configuring an NTP server
If there is no existing NTP server, a Cisco Device can be configured to be the NTP server, but **in a production environment, you would want to make sure that the server is getting its time from another trusted NTP server, like the Government time servers.  **

## Server Configuration
To configure a Cisco device as an NTP server, simply use the following command
```sh
Switch(config)# ntp master <stratum>
```
The **stratum number** indicates the distance from the original source. 
When a device learns the time from an NTP source, its stratum number becomes one greater than the stratum number of its source. 

## Client Configuration
To configure a Cisco device as an NTP client, use the following commands:
1. Point the client toward the server
   ```sh
   Switch(config)# ntp server <server_IP>
   ```
2. Tell the device to also update it’s date using NTP as well as the time. 
   ```sh
   Switch(config)# ntp update-calendar
   ```
Once the client and server are configured, it will take a few minutes, but eventually the client will update it’s date and time.

## Securing NTP
A security threat could potentially use a Man in the Middle or other type of attack to inject incorrect time information into NTP clients, thus altering their local time and invalidating the logs.  Attackers may do this to hide their attacks by placing the logs further in the past, for instance.  

In order to secure NTP, authentication can be configured between the client and server such that the client will only receive updates through this authenticated connection.

### NTP Server Security Configuration
To configure NTP security on the server
1. Create a security key, choosing a key number and password:
   ```sh
   Switch(config)# ntp authentication-key <key#> md5 <password>
   ```
2. Tell NTP to trust the key number you just created:
   ```sh
   Switch(config)# ntp trusted-key <key#>
   ```
3. Tell NTP to use authentication:
   ```sh
   Switch(config)# ntp authenticate
   ```

### Client NTP Security Configuration
To configure the client to use authentication with NTP
1. Create a security key using the same number and password as configured on the server:
   ```sh
   Switch(config)# ntp authentication-key <key#> md5 <password>
   ```
2. Tell NTP to trust the key number you just created:
   ```sh
   Switch(config)# ntp trusted-key <key#>
   ```
3. Tell NTP to use authentication:
   ```sh
   Switch(config)# ntp authenticate
   ```

## NTP Verification & Troubleshooting
***If the time isn’t synchronizing on a client, make sure the devices can ping each other first***, then verify the configuration.  

### Check Peer relationship
The following command used on the client will check the peer relationship with the server:
```sh
Switch(config)# ntp authenticate
```
This output should list the IP address of the NTP server and should have an asterisk in front of it to denote it is successfully peered.  

***If it just shows a tilda (~) without an asterisk, then it is configured but can’t peer for some reason.***

### Debug Detailed Feedback
To get detailed feedback of what is going on with NTP, use this debug command ***(This command is not available on Packet Tracer).***
```sh  
Switch# debug ntp all
```
### Debug Packets (less information)
The command below doesn’t give as much information, but will at least show the client is trying to communicate with the server:
```sh
Switch# debug ntp packets
```
