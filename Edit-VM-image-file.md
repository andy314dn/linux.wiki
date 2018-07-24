example file: 
+ ubuntu-16.04-server-cloudimg-amd64-disk1.img
+ xenial-server-cloudimg-amd64-disk1.img

install guestfish:  
`sudo apt-get install libguestfs-tools`

edit image file:  
`sudo guestfish --rw -a ubuntu-16.04-server-cloudimg-amd64-disk1.img`

inside guestfish, type:
    ><fs> run
    ><fs> list-filesystems
    /dev/sda1: ext4

