I access SQL Server via an extension in VS Code.
I have have setup this profile

![[Pasted image 20260731114125.png|742]]

If it suddenly just stops working.

  To fix this:

  1. Open VS Code on your Windows 11 virtual machine.
  2. Go to your MSSQL extension and edit the connection named Localhost-Windws.
  3. Change the Server IP from 192.168.4.89 to the new IP.
  4. Save the connection and try connecting again.

  (Note: Because the Ubuntu machine is getting its IP address dynamically from your router (DHCP), this address might change occasionally, especially after a reboot or network disconnection. If this happens again in the future, you can check
  your current IP by opening an Ubuntu terminal and running ip addr.)

![[Pasted image 20260731114700.png]]
