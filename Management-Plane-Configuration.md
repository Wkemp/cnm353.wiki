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

### Line Passwords
A password can also be applied to a line, which will require any user to supply the password before accessing the line that the password is set on.  Therefore, each line type can have its own password.
```  
Switch(config-line)# login
Switch(config-line)# password <password>
```
Notes: 
***
+ **These line passwords are displayed in clear text in the configuration by default unless the password encryption service is used.**
+ Even when using another authentication method besides line passwords, it's still a good idea to go ahead and configure a secure one, just in case a configuration error causes the device to fall back to this authentication method.

## Password Encryption Service
**The password encryption service has been replaced by 'secrets', which are stored as MD5 hashes and are not reversible to gain the password.**
***
Typically, device passwords are stored in plaintext inside the configuration files, so Cisco supplies a method of 'encrypting' these passwords called Password Encryption Service.  **This encryption algorithm has already been cracked, so anyone who gains access to these encrypted passwords can easily reverse them.**  Nevertheless, encrypting passwords is good practice because it prevents someone from eyeing a config file, such as while watching over an admin's shoulder.  Even weak security is still security.  To enable the password encryption service, use the following command:
```
Switch(config)# service password-encryption
```
Once this command is entered, all existing plain-text passwords in the config file will be encrypted and all future passwords that would have been stored plain-text will be encrypted as well.  In the configuration file, all encrypted passwords will show a number 7 before the encrypted password, which indicates these are using the weak Cisco encryption, as shown below:

```
enable password 7 082A455A1D1C0B04425C
```

## Passwords vs Secrets
Cisco sometimes supplies the 'secret' option in place of the 'password' (but not always, as with line passwords, for example).  
The secret option will store the password as an MD5 hash, which cannot be reversed back to the password.  This is much preferred rather than using passwords, when it is available as an option.
Any password encrypted as a secret will have a number 5 before the password hash, as shown below:
```sh
enable secret 5 $1$aEas$JWnT5M6924R4D8MwEthaq.
```

### Components of a secret
The secret has is actually composed of 3 components, separated by a $ delimiter.  
+ The first section (`$1` in the example above) is the hashing algorithm.
+ The second section (`$aEas` in the example above) is the cleartext salt, a 4 character randomized string used to further randomize the hash.
+ The third section (`$JWnT5M6924R4D8MwEthaq` in the example above) is the salted password hash.
#### Notes:  
* The purpose of the salt is not to give the password flavor, it's to make sure the same password doesn't generate the same hash on multiple devices.  
* The salt randomizes the hash so that on each device the hash would likely be something totally different because the salt used to generate the hash is different.  
* Whenever a password hash is generated with a salt, it's called a _salted hash_.  If no salt is used, it's called an _unsalted hash_.

