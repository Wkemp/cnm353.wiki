# Cisco Access Lines
## Configure Lines

To configure a line, use the following command:
```
Switch(config)# line <linetype> <line#> 
```
Prompt will change to show you are in (config-line)
```
Switch(config-line)#
```

#### Console Lines
To configure the console line, the command is
```
Switch(config)# line console 0 
```
because there's only one physical serial line on a typical device.  
#### Auxiliary Lines
To configure an auxiliary line, the command
```
Switch(config)# line aux 0
```
#### VTY Lines
These are special because these lines are virtual and there are multiple lines that can be configured.  To configure VTY lines, use the following command format:
```
Switch(config)# line vty <range_start> <range_end>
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

## Password Encryption Service (NOT SECURE)
**The password encryption service has been replaced by 'secrets', which are stored as MD5 hashes and are not reversible to gain the password.**
**This encryption algorithm has already been cracked, so anyone who gains access to these encrypted passwords can easily reverse them.** 
***
Passwords are stored in plaintext inside the configuration files on Cisco devices so a method of 'encrypting' these passwords called Password Encryption Service has been made available.  
Encrypting passwords is still a good idea as it prevents someone from eyeing a config file and gaining credentials they may not otherwise have.
To enable the password encryption service, use the following command:
```
Switch(config)# service password-encryption
```
All existing plain-text passwords in the config file will be encrypted and all future passwords that would have been stored plain-text will be encrypted.  
In the configuration file, all encrypted passwords will show a number **7** before the encrypted password to indicate they are using the weak Cisco encryption, as shown below:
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

## Securing Privileged EXEC Mode
When privileged EXEC mode has a password set, the user will be prompted for this password whenever they use the `enable` command.  
**It is recommended best practice to use the 'secret' option rather than the 'password' option, due to reasons stated in the previous section.**  
To set a password for privileged EXEC mode, use the following command:
```
Switch(config)# enable secret <password>
```
This will store the password as an MD5 hash and require the password to be entered when a user issues the `enable` command.
By default, entering the command 'enable' requests Privileged EXEC mode at privilege level 15, meaning the user has access to all commands on the system.  
If multiple privilege levels are in use on the system, then the command '
```
Switch> enable <privilege_level>
``` 
will specify which level to request.

### Set a secret/password for privilege levels
You must specify the level while setting the enable secret using the 'level' option as shown below:
```
Switch(config)# enable secret [level <privilege_level>] <password>
```
**If no privilege level is specified, the default level of 15 is used.**
For instance, if the commands below were used:
|command|Result|
|:---:|:---|
|`enable secret kittens15`| user types `enable` and enters password `kittens15` to gain highest privilege level  |
|`enable secret level 10 kittens10`| user types `enable 10` and enters password 'kittens10' to gain privilege level 10 |
|`enable secret level 5 kittens5`| `enable 5` and enters password `kittens5` to gain privilege level 5 |

# User Accounts
## Creating Local User Accounts
While it's not necessary to have a username and password to access a network device via console, you will want to have a username and password if you plan to remotely access a device.  As with the privileged EXEC mode password, it's recommended to use the 'secret' option when storing passwords for user accounts.
The following command will create a user account:
```
	Switch(config)# username <username> [privilege <privilege_level>] secret <password>
```
### Notes on this command  
* The username is sometimes case sensitive (that topic is dealt with in a later section).  
* The privilege level indicates what access the user has on login.  
* The lowest privilege level is 0 and the highest privilege level is 15, which gives the user access to everything.  
* The privilege option is optional and if it is omitted, the privilege level defaults to level 1.  
* **When deciding what privilege level to use, the principle of least privilege should be used.**  
* **Using a privilege level of 15 causes a user to go immediately to privileged EXEC mode on login, which completely bypasses the secondary security given by the Privileged EXEC password prompt.**  It's better to go with the default level of 1 for the user, then require a user to use the Privileged EXEC password to move to privilege level 15.
## Password Minimum Length Policies
It is possible to require a minimum length of passwords on a device.  This prevents users from setting short passwords that fail your organizations security standards.  To set a minimum password policy, use the following command:
Switch(config)# security passwords min-length <min-len>
The minimum length can be an integer from 0 to 16.  It's recommended for a password to be at least 8 characters in length, but this is up to the organization's standards.
Part 3: Using Local Accounts on Lines
Once user accounts are created, they can be used on any of the access lines of the device.  To use local accounts to login, enter the line sub-menu for that particular line and use the following command:
Switch(config-line)# login local
Note that entering this command overrides any passwords that were specified for the line since the 'login local' command replaces the 'login' command..  The password will continue to exist in the configuration file, but just know that if login local is configured on a line, the local account and its password must be used to login to that particular line.
