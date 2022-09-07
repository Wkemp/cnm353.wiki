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
switch(config)# username <username> [privilege <privilege_level>] secret <password>
```
### Things to remember when creating users
* The privilege option is optional and if it is omitted, the privilege level defaults to level 1.  
* **When deciding what privilege level to use, the principle of least privilege should be used.**  
* **Using a privilege level of 15 causes a user to go immediately to privileged EXEC mode on login, which completely bypasses the secondary security given by the Privileged EXEC password prompt.**  
* It's better to go with the default level of 1 for the user, then require a user to use the Privileged EXEC password to move to privilege level 15.
* The username is sometimes case sensitive (that topic is dealt with in a later section).  
* The privilege level indicates what access the user has on login.  
* The lowest privilege level is 0 and the highest privilege level is 15, which gives the user access to everything.  

### Password Minimum Length Policies
To set a minimum password policy, use the following command:
```
Switch(config)# security passwords min-length <min-len>
```
The minimum length can be an integer from 0 to 16.
**It's recommended for a password to be at least 8 characters in length**

### Using Local Accounts on Lines
Once user accounts are created, they can be used on any of the access lines of the device.  
To use local accounts to login, enter the line sub-menu `Switch(config)# line <linetype> <line#>` for that particular line and use the following command:
```
Switch(config-line)# login local
```
**Remember** entering this command overrides any passwords that were specified for the line since the `login local` command replaces the `login` command. 
The password will continue to exist in the configuration file, but just know that **if `login local` is configured on a line, the local account and its password must be used to login to that particular line.**

Section 3: AAA Authentication
AAA or Authentication, Authorization and Accounting, is an improved model of access control over having simple user accounts on Cisco Devices.  AAA goes beyond simple authentication by providing mechanisms to control what commands a user can employ as well as accountability in logging what commands a user has entered.  For this lab, we will focus only on the authentication function of AAA.
Part 1: Enabling AAA
In order to use AAA, it must first be enabled on a Cisco device.  To enable AAA, use the following command:
Switch(config)# aaa new-model
One important note on this command.  Once AAA is enabled on a device, it takes over all local logins immediately.  If any of the lines (vty, cons, aux) were previously configured with ‘login’ or ‘login local’, then after enabling AAA, you will notice these commands are no longer there.  They are hidden while AAA is enabled because AAA takes over all the authentication for the device.  If AAA were disabled (with no aaa new-model), then these commands will re-appear.  However, before AAA will do any authentication, an authentication rule must be defined.
Part 2: Authentication Methods and Method Lists with AAA
AAA uses the same command to create local user accounts as has already been discussed:
	Switch(config)# username <username> [privilege <privilege_level>] secret <password>
The main difference with AAA, is alternative authentication methods can be specified, which can include using local user accounts, remote users accounts, and other options.  Authentication method lists are named lists that define what order of the device should attempt to use which authentication method.   To create an authentication method list for logging into a device, use the following command:
	Switch(config)# aaa authentication login <list_name> <method1> <method2>
The list name can be anything you choose.  There is also a built-in list named default that is used by the system as a fallback when no other method list is defined.  The methods are tried in the order that they are specified.  If one method is not available, the next one is attempted, and so on.  Below are some of the methods available:
•	enable – Uses the enable password for the device as the login authentication
•	group {radius|tacacs+} – Authenticates using a remote authentication server running the specified protocol.  This requires remote authentication servers to be defined as well.
•	local – Uses local usernames to authenticate
•	local-case – Uses local usernames to authenticate but enforces case sensitivity in the username
•	none –Prompts for authentication but allows a user in regardless of what username/password they supply.
Part 3: AAA Remote Authentication Servers
When specifying the group and Radius or Tacacs authentication methods, it’s necessary to configure the remote authentication servers as well.  With Radius and Tacacs, there are servers setup to handle the authentication requests which are configured to know what devices will be sending the authentication requests.  A password is configured on the Server for each device that will send authentication requests and this same password is configured on the device as well.
In Packet Tracer, we can setup a basic Radius or Tacacs server using the Server endpoint object.  To set up the sever in Packet Tracer, follow these steps:
•	Open the configuration menu of the Server and go to the Services tab
•	Click AAA on the left menu
•	Turn on the service using the radio button at the top
•	Fill in the following details in the ‘Network Configuration’ section:
o	Client Name: The name of the Cisco device that will connect
o	Client IP: The IP of the Cisco device that will connect
o	Secret: A password that is also configured on the device
o	ServerType: Choose Radius or Tacacs, as needed
o	Click Add to add this to the list of devices allowed to connect to this Server
•	In the ‘User Setup’ section, create a username and password that will be used to authenticate on the Cisco device and press ‘Add’.  
Once the server has been set up, the device must be configured to communicate with the server using one of the following commands:
	Switch(config)# radius-server host <server_IP> key <password>
OR
	Switch(config)# tacacs-server host <server_IP> key <password>
Once this is configured, the only thing left is to apply the authentication method list.
Part 4: Applying AAA Authentication Method Lists
If no default method list has been defined, then no authentication is performed on the lines.  Once the default authentication method list has been defined, it is automatically applied to all the access lines for the device.  
However, to override the default and use a custom-named list, enter the line sub-menu you wish to apply it to and use the following command:
	Switch(config-line)# login authentication <method_list>
Once this step is complete, the device should be using the authentication methods defined in the method list on the line that was configured.
Part 5: AAA Troubleshooting
The debug command provides some insight into what is happening with AAA on a device.  Use the following command to enable debugging for AA authentication:
	Switch# debug aaa authentication
This will display output whenever AAA attempts authentication showing which method list is being used along with some other output, as shown below:
Feb 20 08:45:49.383: AAA/BIND(0000000F): Bind i/f  
Feb 20 08:45:49.383: AAA/AUTHEN/LOGIN (0000000F): Pick method list 'TELNET_LINES'

Section 4: Role-based access
Remember that permissions limit the scope of commands a user has access to.  Roles (or views as they are called on Cisco devices) enable granular, per-command controls of user accounts.  There are many scenarios where a user may only need a subset of commands on the device and giving them access to all device commands or even a scope of commands would create a security risk.  Views give a greater degree of control because a user could be allowed access to commands from different scope levels, which would not be possible using permissions.
By default, there is only one view on the system, the root view.  This view allows for the use of every command on the device and is in effect automatically.  This is why the permission level 15, which gives access to the full scope of commands, allows access to all commands within those scopes.  
Part 1: View Setup
In order to configure views, the following conditions must be met:
•	AAA must be enabled on the system using the aaa new-model command
•	The enable secret password must be set
Once these conditions are met, you must activate the root view with the following command:
Switch# enable view
You will be prompted for the enable secret password, after which the root view will be set for the current session. 
More views can be created with the following command:
Switch(config)# parser view <view_name>
Note, if you get the error 'No view Active! Switch to View Context' when trying to issue the parser view command, then you forgot to issue the enable view command first.
The parser view command brings you into the view sub-menu for that particular view name.  Once in this sub-menu, you must set a password for the view, which will prompt users for this password when they try to switch to this view:
Switch(config-view)# secret <password>
Part 2: Command Assignment
From the view sub-menu, you can begin to configure commands that this view will have access to.  These commands are specified with the command keyword.  Entering the keyword command and pressing ? for the help menu will show you the major categories of commands, which on Packet Tracer are configure, exec, interface, line and router.  To begin selecting commands for the view, use the following format:
Switch(config-view)# commands {configure|exec|interface|line|router} include [all] <keyword_of_command>
The above command may be a little confusing, but basically what you do is choose the category of the command, specify 'include' and then specify part of, or the entire, command you want to allow for this view.  An example may help clarify this.  Suppose you want a user to be able to configure any of the lines on a device.  The command to allow this would be:
Switch(config-view)# commands configure include all line
Notice that 'configure' was selected, because this is a command that would be run from Global Configuration mode and not a sub-prompt of it.  The 'all' keyword specifies that a user may enter any command that begins with 'line', so a user could use the commands 'line vty 0 4', 'line cons 0', etc.  Notice that 'configure' was selected as the category of the command, since the line commands live in Global Config mode.  As long as the command they use begins with the allowed keyword 'line' at the beginning of the command, they will be able to run the command.
However, suppose you only want the user to be able to configure the VTY lines, but not any other lines.  Then the command below could be used instead:
Switch(config-view)# commands configure include all line vty
Like the previous command, we select the 'configure' category since that's where this command is used, then we use the 'all' keyword along with 'line vty' to specify that all commands beginning with 'line vty' may be used.
The other categories such as line, interface and router relate to the commands used within those sub-menus.  So, commands such as 'switchport mode access' would fall under the 'interface' category, for example.  
Remember that the user will ONLY be able to run the commands allowed within the view (except commands like exit, end and do, which are always allowed).  Therefore, you must be sure to allow the command string that leads the user to their necessary commands.  This would likely include the 'configure terminal' (from the EXEC category) command, for instance.  So, for our example above to be complete, we would need to allow all these commands for the user to successfully configure a line interface:
Switch(config-view)# commands exec include configure terminal
Switch(config-view)# commands configure include all line vty
After issuing the commands above, this is what will show up in the running configuration for the view:
commands configure include line
commands configure include all line vty
commands exec include configure
commands exec include configure terminal
Notice how a few extra lines were included, namely the first and third lines, which are highlighted above.  Those lines are automatically added because they are required partial commands for the full command that was actually requested.  For instance, you can't type the command 'line vty' without having access to the partial command 'line' first.  So, the device automatically gives you access to 'line' since you asked for 'line vty'. 
Part 3: Test Views
Views can be tested out by manually switching to them.  Once a view is configured, it can be switched to with the following command:
Switch# enable view <view_name>
You will be prompted for the password associated with that view and then switched to that view context.  From there, you can use ? to show the commands available and verify that you have limited the commands as expected.
Part 4: Assigning Views to Users
Unfortunately, this option for views is not available in Packet Tracer.  However, on a regular Cisco device, views can be assigned to users such that once a user logs in, they automatically enter that particular view along with its command restrictions.
To assign a view to a user, use the following command:
Switch(config)# username <username> privilege <level> view <view_name> secret <password>
This is the same command used to create a user, but it also includes the view keyword that points to a particular view name already created.
Section 5: Secure Remote Access
The VTY line can be configured to support either Telnet or SSH (Secure Shell) connection types.  Telnet is the older of the two technologies and sends all data plaintext.  Due to this, Telnet should NEVER be used on a device as a remote access protocol across a network.  Even if no other remote connection protocol is available, the dangers of using Telnet outweigh the benefits of being able to connect remotely.  SSH should always be the protocol of choice for remote connections to Cisco devices because it uses RSA encryption to create a secure, encrypted channel to the device.  
Part 1: Configuring SSH
Configuring SSH requires different pieces due to the nature of asymmetric encryption.  These pieces are:
1.	Hostname for the device
2.	Domain name for the device
3.	RSA Public/Private keypair
Hostnames and domain names have already been discussed, so this section will begin at step 3.  To a public and private keypair is generated using RSA asymmetric encryption algorithms.  These keys are created to be a certain size, measured in bits.  The larger the size of the key, the more complex and secure the keys are.
It's generally a good idea to delete any pre-existing keys if you are generating a new key.  This ensures the old keys will not longer function.  This is done with the following command:
Switch(config)# crypto key zeroize rsa
To create a new RSA keypair, the following command is used:
Switch(config)# crypto key generate rsa general-keys modulus <bitsize>
The bitsize can range from 360 to 4096 (as of this writing) and also as of this writing, the security recommendation is to use 2048 as the bit size for keys.  After entering the command above, the device may take a few seconds or minutes, depending on the speed of the device, and should confirm the creation of the keypair.  A log generally will also pop up showing that SSH has been enabled as well.
SSH on older devices uses version 1.99 by default, which uses vulnerable SSL algorithms, so security standards require version 2.0.  In order to change the SSH version to 2, use the command below:
Switch(config)# ip ssh version 2
Next, the timeout for authentication and the number of authentication retries before the user is disconnected can be configured.  By default, the authentication timeout is 120 seconds and the number of authentication retries is 3.  To change these defaults, use the commands below:
Switch(config)# ip ssh time-out <seconds>
Switch(config)# ip ssh authentication-retries <number_of_tries>
With this step, SSH is now enabled on the device, but is not necessarily in use.  You can verify that SSH is enabled on the device with the following command:
Switch# show ip ssh 
In order to use SSH for remote access, it must also be set on the VTY lines, as shown in the next section.
Part 2: Telnet vs SSH
Generally, Telnet is the default protocol used for the VTY lines.  To change this to SSH, enter the following command at the VTY sub-menu:
Switch(config-line)# transport input ssh
Once the input protocol has been set, the other option is disabled.  So, if the VTY line is set to use SSH, then Telnet will no longer work.  If there was some reason to switch back to telnet, simply specify telnet instead of SSH as shown below:
Switch(config-line)# transport input telnet
Part 3: SSH Authentication
By default, the VTY line is setup to use the password specified on the VTY line (although some Cisco devices block this behavior), but some will allow a user to remotely login like this.  If no password is specified on the VTY line, then a user could login without supplying a username or password.  However, once the user logs in, their privilege level will be 1 due to the default privilege levels for lines, so they can only do a few basic commands, but it's more access than you would want a stranger to have.
The secure method is to use local user accounts for authentication.  Once a user account has been created as specified in the previous sections, be sure to specify local authentication on the VTY line to require a username and password to login.
Part 4: Connecting via SSH
In the real world, SSH and Telnet connections can be made using any SSH/Telnet client.  The most popular client is PuTTY (shown to the left).  One would select the appropriate connection type, then enter the hostname or IP of the device to connect to.
Packet Tracer provides a rudimentary remote connection client for the PC endpoints (and servers) shown below.  To access this client, follow these steps:
Step 1. Click the endpoint to open the configuration screen for it.
Step 2. Under the 'Desktop' tab, find and select 'Telnet / SSH Client'.
Step 3. Verify that the 'SSH' is selected in the 'Connection Type' dropdown.
Step 4. Input the IP address in the 'Host Name (or IP address)' field.
Step 5. Enter the username in the 'Username' field.
Step 6. Click 'Connect'
 
This will bring up a remote connection window to the device, similar to what one would see in PuTTY. 
 
Section 6: Remote Access for Switches
Since switches don’t generally need an IP address on interfaces, how would you connect to one remotely? There are three solutions to this.  
•	Some switches have a physical management port that can be configured with an IP address for remote management.  This is an ‘out of band’ port, meaning no data plane traffic flows through this port, only management plane.
•	If it is a multi-layer switch, one of the ports could be configured as a routed port and then used to manage the switch.  This is rarely used because it burns up a port just for management while the next solution accomplishes the same thing without using up a physical port.
•	Almost every switch, even if they aren’t multi-layer, supports SVI’s.  By creating an SVI on the switch, you give the switch an IP address within the VLAN that the SVI belongs to.  It is a good idea to have a VLAN set apart for management traffic only and to create SVI’s within this VLAN.  We have used SVI’s as gateways, but in this case, we are basically just giving the switch an IP address and virtually plugging it into the VLAN as if it were another end device.  Nothing would use this SVI’s IP address as a gateway, it is strictly for accessing the switch.  
The last option is probably the most common way of remotely managing switches, so we will cover how to configure this.
Part 1: Configuring Remote Access Using SVI’s
To configure remote management using an SVI, the following steps are performed:
•	Choose the VLAN you want to put your management interface in
•	Create an SVI using that VLAN number and assign your switch an IP address and mask within the subnet for that VLAN
•	Configure a default gateway for the switch.  Remember, the management interface for the switch is just another node in the network, so like all other nodes, it needs a default gateway to talk to other networks.
o	Remember that some SVI’s are created in a shutdown state, so the ‘no shutdown’ command just in case.
•	Configure the VTY lines for remote access using SSH (never use Telnet!)
There are two ways to configure a default gateway on a switch, and I’ve found that sometimes one or the other way won’t work (depending on if the device is setup in routing mode or not), so to be safe, I always configure my switches with both commands to save myself from having to walk back to a network closet later.  Configure the default gateway using both commands below:
Switch(config)# ip route 0.0.0.0 0.0.0.0 <gateway_IP>
Switch(config)# ip default-gateway <gateway_IP>
The ‘ip route’ command is technically a command for routers, but also works on non-routers as well.  The network ID of all zeros and mask of all zero is equivalent to saying, ‘any IP address’ and the third parameter tells it where to send traffic destined to any IP.  
The ‘ip default-gateway’ command relates specifically to the management plane of a device and tells it what the default gateway is for management traffic.
You can verify the default gateway is set using the following command:
Switch# show ip route
Depending on if the device is setup for routing or not, one of these two messages will be displayed if the default gateway is configured:
Non-Routing Device
Default gateway is 192.168.0.1
	Routing Device
Gateway of last resort is 192.168.0.1 to network 0.0.0.0

192.168.0.0/24 is subnetted, 1 subnets
C 192.168.0.0 is directly connected, Vlan1
S* 0.0.0.0/0 [1/0] via 192.168.0.1

