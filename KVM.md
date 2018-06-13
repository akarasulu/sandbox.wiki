Two KVM Peers
-------------

Both peers are virtual peers using the libvirt provider boxes with vagrant. One peer is in KG Bishkek and another in the US New York:  

* [kg-kvm-edge-asus](https://bazaar.subutai.io/peers/6425)
* [ny-edge-kvm-demo](https://bazaar.subutai.io/peers/6424)

I created a single environment [kvm-test-kg-ny](https://bazaar.subutai.io/users/180/environments/40893) with the default debian-stretch base template with a container on each peer.

* c1-ny
* c2-kg

Nested SSH invocations between peers worked perfectly.

```
Linux c2-kg 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:30:49 2018 from 172.30.216.4
root@c2-kg:~# ssh c1-ny
Linux c1-ny 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:31:05 2018 from 172.30.216.251
root@c1-ny:~# ssh c2-kg
Linux c2-kg 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:31:04 2018 from 172.30.216.252
root@c2-kg:~# ssh c1-ny
Linux c1-ny 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:31:16 2018 from 172.30.216.3
root@c1-ny:~# ssh c2-kg
Linux c2-kg 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:31:24 2018 from 172.30.216.4
root@c2-kg:~# ssh c1-ny
Linux c1-ny 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:31:33 2018 from 172.30.216.3
root@c1-ny:~# logout
Connection to c1-ny closed.
root@c2-kg:~# logout
Connection to c2-kg closed.
root@c1-ny:~# logout
Connection to c1-ny closed.
root@c2-kg:~# logout
Connection to c2-kg closed.
root@c1-ny:~# logout
Connection to c1-ny closed.
root@c2-kg:~# logout
Connection to 10.209.161.1 closed.
akarasulu@acer:~$ 
```
