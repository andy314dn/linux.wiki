Welcome to the linux wiki!

Install **uml-utilities**:  
`$ sudo apt-get install uml-utilities`

Install **kvm**:  
`$ sudo apt-get install qemu-kvm libvirt-bin virtinst bridge-utils cpu-checker`

From this page <https://docs.openstack.org/image-guide/obtain-images.html>, download CirrOS:  

    wget http://download.cirros-cloud.net/0.4.0/cirros-0.4.0-x86_64-disk.img  
    ## user: cirros (comment)  
    ## pass: gocubsgo

Usage:  
    
    # export PATH=$PATH:/usr/share/openvswitch/scripts #(command)  
    # mkdir /opt/vm/
    # cp vm_ovs/cirros-0.4.0-x86_64-disk.img /opt/vm/green.img
    # cp vm_ovs/cirros-0.4.0-x86_64-disk.img /opt/vm/blue.img

TODO