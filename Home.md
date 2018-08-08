Welcome to the linux wiki!

Install **uml-utilities**:  
`$ sudo apt-get install uml-utilities`

Install **kvm**:  
`$ sudo apt-get install qemu-kvm libvirt-bin virtinst bridge-utils cpu-checker`

From this page <https://docs.openstack.org/image-guide/obtain-images.html>, download CirrOS:  

    $ wget http://download.cirros-cloud.net/0.4.0/cirros-0.4.0-x86_64-disk.img  
    ## user: cirros (comment)  
    ## pass: gocubsgo

Download Ubuntu cloud image (since we can install **netperf** in this image):  
    
    $ wget https://cloud-images.ubuntu.com/releases/16.04/release-20180703/ubuntu-16.04-server-cloudimg-amd64-disk1.img

Usage:  
    
    # export PATH=$PATH:/usr/share/openvswitch/scripts #(command)  

    ## execute once
    # mkdir /opt/vm/
    # cp vm_ovs/cirros-0.4.0-x86_64-disk.img /opt/vm/green.img         # (id = 2) green
    # cp vm_ovs/cirros-0.4.0-x86_64-disk.img /opt/vm/blue.img          # (id = 3) blue
    # cp ubuntu-16.04-server-cloudimg-amd64-disk1.img /opt/vm/red.img  # (id = 4) red

    ## in case of Ubuntu cloud image
    # cp ubuntu-16.04-server-cloudimg-amd64-disk1.img /opt/vm/green.img
    # cp ubuntu-16.04-server-cloudimg-amd64-disk1.img /opt/vm/blue.img
    # cp ubuntu-16.04-server-cloudimg-amd64-disk1.img /opt/vm/red.img

    # ovs-vsctl add-br ofc-bridge

    # ifconfig ofc-bridge up
    # ip addr add 192.168.147.1/24 broadcast 192.168.147.255 dev ofc-bridge
    # ifconfig ofc-bridge

    # ip tuntap add mode tap vport_green
    # ip tuntap add mode tap vport_blue
    # ip tuntap add mode tap vport_red

    # ifconfig vport_green up
    # ifconfig vport_blue up
    # ifconfig vport_red up

    # ovs-vsctl add-port ofc-bridge vport_green
    # ovs-vsctl add-port ofc-bridge vport_blue
    # ovs-vsctl add-port ofc-bridge vport_red
    # ifconfig
    # ovs-vsctl show

    # kvm /opt/vm/green.img  -vnc :2  -device virtio-net-pci,netdev=net0,mac='da:b3:e4:a7:34:29'  -netdev tap,id=net0,ifname=vport_green,script=no,downscript=no  -name greenvm  -daemonize
    # kvm /opt/vm/blue.img   -vnc :3  -device virtio-net-pci,netdev=net0,mac='86:1a:6c:30:34:28'  -netdev tap,id=net0,ifname=vport_blue,script=no,downscript=no   -name bluevm   -daemonize
    # kvm /opt/vm/red.img    -vnc :4  -device virtio-net-pci,netdev=net0,mac='e6:22:56:52:5d:27'  -netdev tap,id=net0,ifname=vport_red,script=no,downscript=no   -name redvm   -daemonize

    ## access the console for VMs
    # vinagre :2 [greenvm]
    # vinagre :3 [bluevm]
    # vinagre :4 [redvm]

    # ifconfig eth0 192.168.147.2 netmask 255.255.255.0 broadcast 192.168.147.255 #green
    # route add defaut gw 192.168.147.1 #green
    # ifconfig eth0 192.168.147.3 netmask 255.255.255.0 broadcast 192.168.147.255 #blue
    # route add defaut gw 192.168.147.1 #blue
    # ifconfig eth0 192.168.147.4 netmask 255.255.255.0 broadcast 192.168.147.255 #red
    # route add defaut gw 192.168.147.1 #red

    # ovs-appctl fdb/show ofc-bridge
    # ovs-ofctl dump-flows ofc-bridge
    # ovs-dpctl show

<https://networkengineering.stackexchange.com/questions/20591/how-can-i-route-traffic-between-an-ovs-port-and-a-physical-interface-on-a-linux>

Rate limit VM1 to 1Mbps:

    $ ovs-vsctl set interface vport_green ingress_policing_rate=1000
    $ ovs-vsctl set interface vport_green ingress_policing_burst=100

Rate limit VM2 to 10Mbps:

    $ ovs-vsctl set interface vport_blue ingress_policing_rate=10000
    $ ovs-vsctl set interface vport_blue ingress_policing_burst=1000

Rate limit VM3 to 100Mbps:

    $ ovs-vsctl set interface vport_red ingress_policing_rate=100000
    $ ovs-vsctl set interface vport_red ingress_policing_burst=10000

Clear the ingress policer configuration from the port:

    $ ovs-vsctl set interface vport_green ingress_policing_rate=0 -- set interface vport_green ingress_policing_burst=0

Examine the ingress policer configuration from the port:

    $ ovs-vsctl list interface vport_green

Start ONOS:

    $ /opt/onos/bin/onos-service start

Default location for log file:
```
## OVS:   
/var/log/openvswitch/ovs-vswitchd.log  
## ONOS:
/opt/onos/karaf/data/log/karaf.log
## view the ONOS log in the ONOS/karaf console
onos> log:display  
## show the last exception in the log
onos> log:exception-display
## show any errors in the log
onos> log:display | grep ERROR
```

Physical Ports vs. Logical Interfaces:  
<https://wiki.onosproject.org/display/ONOS/Interfaces+configuration>

Network Topology terminology (device, port, host, link, edgelink, path, topology):  
<https://wiki.onosproject.org/display/ONOS/Representing+Networks>

