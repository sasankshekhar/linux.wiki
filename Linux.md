Welcome to the linux (RHEL 9.4) wiki!  

### Install Development tools for virtual box setup for seamless use of mouse and keyboard   
`dnf group install -y "Development tools"`  
`dnf install -y elfutils-libelf-devel`  
### Get System Statistics  
Use the below commands to install and enable sysstat  
```
dnf install -y sysstat #Install sysstat if not already there    
systemctl start sysstat #Start the service sysstat  
systemctl enable sysstat #To make the service sysstat persistent  
```  
> [!Note]
> sysstat Log Directory /var/log/sa  
> By default data written frequency every 10 min  
> Configuration files  
>  - /usr/lib/systemd/system/sysstat-collect.timer  
>  - /etc/sysconfig/sysstat  

* Use of the sadf command to get systemstatics  
sadf : System Activity Data Formatter  
Syntax :  
`sadf [options] [data-file]`  
Most frequently used options are as below,  
-d: Display detailed data for each activity, useful for database  
-j: Display data in JSON format.  
-x: Display extended statistics.  
-P: Show statistics for a specific CPU.  
-u: Display data in an output format suitable for Unix pipe processing.  

Couple of Examples to get the system activity using sadf,  
```
sadf -s 00:00:00 -e 23:59:59 /var/log/sa/sa29
sadf -s 00:00:00 -e 23:59:59 /var/log/sa/sa29 -- -u 2 5 #Using sar options with sadf
```

### Network Services  
**Consistent Network Device Naming**  
In enterprise Linux network device naming is handled by udev, which by default assigns names based on   
> Firmware  
> Topology  
> Location  

Examples: enp0s3 or wlp3s0  
 
udev Name Override Process Manually  

> /usr/lib/udev/rules.d/60-net.rules  
> /etc/sysconfig/network-scripts/ifcfg-suffix  

Systemd Network Types  
* en = Ethernet
* wl = Wireless
* ww = Wireless Wide Area Network  
 
Systemd Network Locations  
* o = onboard device
* s = PCI hotplug
* x = MAC address
* P = PCI domain
* p = PCI bus Number
* s = Slot number  

Example : enp0s3 = en(Ethernet device), p0(PCI bus 0), s3(slot 3)  

**Network Tools**  
![image](https://github.com/user-attachments/assets/af500df7-4854-40ec-8aa5-53b01e6a31a7)

Use the below command to install the legacy network tools  
`sudo dnf install -y net-tools`  
`sudo dnf install -y iproute`  


**System Hostname**  
Below are the 3 types of hostname used in Linux  
1. Static: Host name stored in /etc/hostname file  
2. Transient: Host name is a dynamic name used by kernel. By default it is set to /etc/hostname value during the system startup , but can be changed manually by any user or service like DHCP or DNS.  
3. Pretty: Free form UTF string presented to the user  

To reload the network static configuration, after making any changes use the below command,  
`nmcli connection reload`


