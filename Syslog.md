# Overview
Syslog is a standardized protocol for sending logs from a device to a log collection server.  ***It is not a good idea to only store logs on the device***, because in the event of a device failure or some security incident, it may be impossible to recover the logs from the device.  Therefore, it is always a good idea to keep a log collection server to aggregate these logs.
##### Syslogs are Unencrypted
Remember that Syslogs are unencrypted, so if there is any sensitive information found in the logs, it could be intercepted unless a secure channel is used.

# Syslog Servers
There are free Syslog server solutions (typically with limitations) such as Kiwi, which limits logs to five devices, or Splunk Light, which limits you to 500MB per day of raw data logs.

## Verify Syslog Server Running 
In Packet Tracer, there is a simulated Syslog server found in the Server endpoint.  
***Syslog is usually enabled by default in Packet Tracer***, but to verify:
1. Open the configuration window for a Server endpoint
2. Go to the 'Services' tab
3. Click the Syslog service
4. Ensure that 'On' is selected with the radio button

* In this same configuration window, Syslog messages are displayed.  They do not automatically refresh, you will need to close the window and reopen it to see new messages displayed.

# Configure Syslog Clients
## Enabling Syslog
To configure a Cisco device to send Syslogs, use the following commands:
```sh
Switch(config)# service timestamps log datetime msec
```
This command tells causes the logs to have timestamps with date and time down to the millisecond.  

### About Logs
Each logs is associated with a severity level.  You can specify the maximum level to send to Syslog, which means only logs of that severity level and lower (more severe) are sent to the Syslog server.  This is good for avoiding petty alarms and making logs more meaningful.  For instance, specifying severity level 3 would cause syslog to receive all logs of severity levels 3, 2, and 1.  

***The lower the level, the more severe the log.***
  
#### Severity Levels
| Severity Level| Keyword | Meaning |
| :--: | :--: | :-- |
| 0 | emergencies | System is unusable |
| 1 | alerts | Immediate action required |
| 2 | critical | Critical conditions |
| 3 | errors | Error conditions |
| 4 | warnings | Warning conditions |
| 5 | notifications | Normal but significant condition |
| 6 | informational | Informational messages |
| 7 | debugging | Debugging messages |


## Configure Severity Levels
To configure the severity level, use the following command, specifying the keyword of the level number:
```sh
Switch(config)# logging trap <keyword>
```
## Send Logs to Syslog Server
Point the client to the Syslogs server, use the following command:
```sh
Switch(config)# logging host <Server_IP>
```
With that command, the client will begin sending logs to the server as it generates them.

# Syslog Verification & Troubleshooting
To verify that the syslog server has been setup properly, use the following command:
```sh
Switch# show logging
```sh
This will display output as shown below:
```
```
    Trap logging: level warnings, 54 message lines logged
        Logging to 192.168.1.13  (udp port 514, audit disabled,
              link up),
              3 message lines logged,
              0 message lines rate-limited,
              0 message lines dropped-by-MD,
              xml disabled, sequence number disabled
              filtering disabled
```
* The line that states `Logging to:` shows the IP address of the Syslog server.
* The `lines logged` reports how many logs have been sent to the Syslog server.  
  + If this is showing `0`, then the device likely has not generated any logs of your threshold.  
  + If it is showing logs have been sent but they are not showing up on the Syslog server, verify the Syslog server is configured to receive logs.
