# Transferring Files
## Trivial File Transfer Protocol (TFTP)
TFTP provides a simple (and insecurely unencrypted) method of transferring files from one device to another.

In order to transfer files via TFTP, **you must have a TFTP client on the end sending the files and a TFTP server on the end receiving the files.**  

Cisco devices already have a TFTP client installed by default, so copying a file via tftp is as simple as the command:
  ```sh
  Switch# copy <source> tftp:
  ```
After entering the command, you will be prompted for more details, such as: 
* The specific file if flash was specified 
* The destination address of the TFTP server 
* The destination filename.  
Once these items are filled in, the file will transfer.

### Packet Tracer TFTP
In Packet Tracer, a TFTP server can be setup using the Server Endpoint object.  
1. Connect a Server Endpoint to the network
2. Give it an IP address that your device can talk to

You should then be able to transmit files to it via TFTP.

#### Confirm File transfer
You can verify the files were received by: 
1. Going into the Server object's properties
2. Navigate to the Services tab
3. Look for the TFTP service on the left.  It will show a list of the files on the Server.

## Configuring Secure Copy (SCP)
Secure Copy, or SCP, is a protocol that utilizes SSL (via SSH configuration) to securely transfer files from one to device to another.  You can use SCP to quickly and easily send files from one device to another device, such as an IOS image.

In order to use SCP between Cisco devices, **one of the devices must be configured as an SCP 'server'** to be involved in the exchange.  

The SCP server can send or receive files, but these conditions must be met:
* SSH is configured and enabled for the VTY lines.
* User authentication (a username and password), is setup.
* The username that will be used to transfer files MUST have privilege level 15.
* The device has to be enabled as an SCP server.

Since SCP uses SSH, the first two requirements are expected.  The 3rd requirement about the privilege level is due to the fact that SCP tries to copy files immediately on login to the device.  

***If the user's initial login brings them to User Mode (where they normally would issue the enable command to go to Privileged EXEC mode), then SCP will fail because the user doesn't have permissions to read or write to the file system at the User Mode prompt.***  

This will produce errors such as `%Error opening scp://*****@xxx (No such file or directory)` or `%Error writing scp://*****@xxxx (Permission denied)`.

### ENABLE SCP SERVER
To enable a device as an SCP server, the following command is used:
  ```sh
  Switch(config)# ip scp server enable
  ```

***All commands to interact with the device setup as the SCP server should be issued from the other device.  These commands would NOT be issued from the SCP server itself.***  

Once one device is setup as an SCP server, then files can be copied to and from that server.  

### SCP COPY FROM LOCAL TO REMOTE 
To copy files from the flash of a device to a device setup as an SCP server, this command would be used:
  ```sh
  Switch# copy flash: scp:
  ```

This will prompt for:
* Source filename (found in the flash)
* Address of the SCP server
* Username to login to the SCP host (***the one that should have privilege level 15***)
* Name to give the file when it's copied to the SCP server 
* password of the username provided.  

**This command could also be used to copy the running or startup configuration of the source device to the SCP by replacing flash: with `startup-config` or `running-config`.**

### SCP COPY FROM REMOTE TO LOCAL
To copy a file from the SCP to a device's flash, then this command would be used:
  ```sh
  Switch# copy scp: flash:
  ```

You will receive similar prompts as the above command.
* Destination filename
* Address of the SCP server
* Username to login to the SCP host (***the one that should have privilege level 15***)
* Name and location of the remote file 
* Password of the username provided.  