Welcome to the linux (RHEL 9.4) wiki!  

### Install Development tools for virtual box setup for seamless use of mouse and keyboard   
`dnf group install -y "Development tools"`  
`dnf install -y elfutils-libelf-devel`  
### Get System Statistics  
Use the below commands to install and enable sysstat  
```
dnf install -y sysstat <Install sysstat if not already there>  
systemctl start sysstat <Start the service sysstat>  
systemctl enable sysstat <To make the service sysstat persistent>  
```  
> [!Note]
> sysstat Log Directory /var/log/sa  
> By default data written frequency every 10 min  
> Configuration files  
>  - /usr/lib/systemd/system/sysstat-collect.timer  
>  - /etc/sysconfig/sysstat


