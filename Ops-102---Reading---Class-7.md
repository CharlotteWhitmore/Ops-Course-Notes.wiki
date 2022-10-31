# [SSH Academy](https://www.ssh.com/academy/ssh/protocol) & [RDP](https://www.comparitech.com/net-admin/what-is-rdp/)

## SSH
SSH or secure shell, is a way to securely remote login to another computer.  This is a superior method of remote login to insecure options such as tenet or FTP.  SSH login is commonly used in a corporate setting.  
### How SSH Work
The SSH Client and Server Talk by sending keys.
1. The Client first initiates and sends a key to the server.
2. The Server then sends back a public key
3. Open and secure channel is made
4. User login to server host OS

### SSH Security
* Strong authentication options, two types are passwords and public key authentication
* In some cases, companies have issued way more SSH keys then needed and up to 90% are unused.  This presents a security risk.
* SSH provides strong encryption and integrity protection

## RDP
RDP is an ability to connect remotely to another computer on a network using Microsoft's platform.  When using RDP, you can control the keyboard, mouse and all tools and software on the remote machine.   RDP is a Windows only product and only work on machines running Windows, not all versions of Windows support RDP.  
### Securing RDP
* Turn it on
* Use a VPN or RD Gateway if connecting over the internet
* Ensure a NLA connection
* Limit password attempts and require complex, secure passwords
* Set RDP for maximum encryption

### Alternatives
* Solarwinds Dameware
* ISL Online

### Port Number
Most importantly, RDP works only on port 3389