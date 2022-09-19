Terminal banners have been used for years to provide informational messages to remote users.  It was originally somewhat of an announcement board.  

Today, login banners are used to warn would-be intruders that their presence is not welcome.  ***It is recommended to include a statement that unauthorized access is prohibited to a device to provide legal grounds to prosecute, should someone gain unauthorized access.***  Think of the concept of posting a 'No Trespassing' sign in your yard so that you can legally prosecute trespassers.  The line of thinking is that without the sign, a trespasser could claim they didn't realize they were trespassing.  Regardless of how the court views these things, it's still a good idea to include it just to be safe.

# Different Banners
There are actually three banners: 
<dl>
<dt>Login Banner</dt>
<dd>Displayed at Login prompt and seen by any user.  Typically this banner is used and the MotD banner is not used at all.  This is where to place the "No Trespassing" sign</dd>
<dt>Message of the Day (MotD) Banner</dt>
<dd>Shown to the user prior to login and is displayed before the login banner.  Typically only the login banner is used and MotD banner is left unused.</dd>
<dt>EXEC Banner</dt>
<dd>This banner is displayed after a successful login when the user enters EXEC mode.  This banner could be used to share information with admins since it is only shown after a successful login. ***Not Available in Packet Tracer***</dd>
</dl>

## Configuring a Banner
To configure a banner, the command is basically the same for all 3 types:
```sh
Switch(config)# banner {login|motd|exec} <delimiter><message><delimiter>
```
### Note
* There must be some type of delimiting character before the message, since the message could potentially span multiple lines and have carriage returns.  

* The first character entered after choosing the banner type becomes the delimiting character and the command searches for the second occurrence of that delimiter and ends the message there.  

* A good delimiting character to use is the `$`, assuming it doesn't need to be used in the message.

* Once the banner is stored in the running config, the delimiters will automatically change to ^C in the configuration file.
