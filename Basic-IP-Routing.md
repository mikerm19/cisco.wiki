This config works, but there are problems. A lot of services on the ethernet side won't work like SMB and FTP, presumably due to weird assymetrical routing problems around multiple ports. As long as the far side internet router understands where 172.20.0.x is, and a rule for nat-ting that network is put in, you will get internet on the token ring side. Ping will work, provided that the clients will respond to pings.

Note: The default gateway of the ethernet clients must have a static route defined to the token ring's network. For example, the route would be:
```ip route 172.20.0.0 255.255.255.0 192.168.10.95``` in this case. If the default route is the router that the token ring network is attached to, then you don't need the extra step.

```
!
interface FastEthernet1/0
 ip address 192.168.10.95 255.255.255.0
 duplex auto
 speed auto
!
interface TokenRing1/0
 ip address 172.20.0.1 255.255.255.0
 ring-speed 16
!
ip route 0.0.0.0 0.0.0.0 192.168.10.1
!
```