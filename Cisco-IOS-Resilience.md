***This feature is only available on certain devices, such as the 2911 Routers, in Packet Tracer.***

The Cisco IOS resilient configuration feature enables a router to secure the running image and maintain a working copy of the configuration. This ensures that those files can withstand malicious attempts to erase the contents of persistent storage (NVRAM and flash). 

This feature secures the smallest working set of files to preserve persistent storage space. No extra space is required to secure the primary Cisco IOS image file. 

### SECURE CURRENT IOS IMAGE
To secure the current IOS image for the device, use the following command:
```sh
Router(config)# secure boot-image
```
This will hide the current IOS image from view in the flash, stopping it from being deleted.

### SECURE CURRENT CONFIGURATION  
To secure the current running configuration for the device, use the following command:
```sh
Router(config)# secure boot-config
```

### VERIFY IMAGE AND CONFIG SECURE
To verify that the image and config have been securely stored, use the following command:
```sh
Router# show secure bootset
```

### DISABLE SECURE IMAGE AND CONFIG
#### DISABLE SECURE IMAGE
```sh
Router(config)# no secure boot-image
```
#### DISABLE SECURE CONFIG
```sh
Router(config)# no secure boot-config
```

Running both commands will return the IOS image to view in the flash config and remove the secured copy of the configuration.
