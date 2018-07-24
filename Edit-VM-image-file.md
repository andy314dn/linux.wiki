example file: 
+ ubuntu-16.04-server-cloudimg-amd64-disk1.img
+ xenial-server-cloudimg-amd64-disk1.img

install guestfish:  
`sudo apt-get install libguestfs-tools`

edit image file:  
`sudo guestfish --rw -a ubuntu-16.04-server-cloudimg-amd64-disk1.img`

inside guestfish, type:  
```
    \>\<fs> run  
    \>\<fs> list-filesystems
    /dev/sda1: ext4
    ><fs> mount /dev/sda1 /
```

edit /etc/cloud/cloud.cfg:
```
     default_user:
     name: ubuntu
     plain_text_passwd: '1'
     home: /home/ubuntu
     #lock_passwd: True
     lock_passwd: Fale
     gecos: Ubuntu

```

open /etc/shadow, remove '!' after 'ubuntu:'  
now, you can log in into the image using **Virtual Machine Manager** with user: ubuntu  

install netperf:  
`sudo apt-get install -y netperf`  

