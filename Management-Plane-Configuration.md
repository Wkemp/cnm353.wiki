# Cisco Access Lines
## Configure Lines

To configure a line, use the following command:
```
Switch(config)# line <linetype> <line#> 
Switch(config-line)#
```
##### Console Lines
To configure the console line, the command is
```
Switch(config)# line console 0 
```
because there's only one physical serial line on a typical device.  
##### Auxiliary Lines
To configure an auxiliary line, the command
```
Switch(config)# line aux 0
```
##### VTY Lines
These are special because these lines are virtual and there are multiple lines that can be configured.  To configure VTY lines, use the following command format:
```
Switch(config)# line vty <range_start> <range_end>
Switch(config-line)#
```

### EXEC Timeout
The exec timeout will log a user out of that particular line after a set time has elapsed.  The default time-out is generally 10 minutes and 0 seconds, but **it's recommended to set that to something lower such as 5 minutes.**  This can be changed with the following command:
```
Switch(config-line)# exec-timeout <minutes> <seconds>
```

### Privilege Levels
Privilege levels on Cisco devices define a range of levels to which certain commands can be permitted or restricted.  **Privilege levels 0, 1 and 15 are predefined levels, while 2 through 14 can be customized**.  
 | Privilege level | Description  |
|---|---|
| 0 | Lowest privilege level and includes the bare minimum commands (enable, disable, exit, help and logout) |
| 1 | User EXEC mode. The default privilege level when logging into a device.  Includes some basic show commands as well as the commands from level 0. |
| 15 | Highest privilege level and includes full access to all commands.  By default, Privileged EXEC mode uses privilege level 15. |

The lines are configured to use privilege level 1 by default, but this can be changed so that a user logging into a particular line receives a different privilege level on login.  To change this, use the following command:
```
Switch(config-line)# privilege level <0-15>
```
For instance, setting this to 15 on the console line would remove the need to enter the 'enable' command, because the user would already be at privilege level 15.  It is best practice to leave this off, which will default to privilege level 1 and require users to enter the enable password as a secondary security measure.
