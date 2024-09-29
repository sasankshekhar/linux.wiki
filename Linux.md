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
* -d: Display detailed data for each activity, useful for database
* -j: Display data in JSON format.
* -x: Display extended statistics.
* -P: Show statistics for a specific CPU.
* -u: Display data in an output format suitable for Unix pipe processing.

Couple of Examples to get the system activity using sadf,  
```
sadf -s 00:00:00 -e 23:59:59 /var/log/sa/sa29
sadf -s 00:00:00 -e 23:59:59 /var/log/sa/sa29 -- -u 2 5 #Using sar options with sadf
```




