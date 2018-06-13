Two Mixed
---------

I used the two US based KVM and Bare Metal peers:

* [ny-edge-kvm-demo](https://bazaar.subutai.io/peers/6424)
* [prod-demo-us-1](https://bazaar.subutai.io/peers/6412)

I created an environment named [kvm-bare-metal-test](https://bazaar.subutai.io/users/180/environments/40897) and ran the same nested SSH tests with containers:

* c1-bare
* c2-kvm

Everything worked perfectly as seen below.

```
Linux c1-bare 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:39:46 2018 from 172.26.99.251
root@c1-bare:~# ssh c2-kvm
Warning: Permanently added 'c2-kvm' (ECDSA) to the list of known hosts.
Linux c2-kvm 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:41:51 2018 from 172.26.99.252
root@c2-kvm:~# ssh c1-bare
Warning: Permanently added 'c1-bare' (ECDSA) to the list of known hosts.
Linux c1-bare 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:41:50 2018 from 172.26.99.251
root@c1-bare:~# ssh c2-kvm
Linux c2-kvm 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:41:58 2018 from 172.26.99.4
root@c2-kvm:~# ssh c1-vare
^C
root@c2-kvm:~# ssh c1-bare
Linux c1-bare 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:42:05 2018 from 172.26.99.3
root@c1-bare:~# ssh c2-kvm
Linux c2-kvm 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:42:15 2018 from 172.26.99.4
root@c2-kvm:~# logout
Connection to c2-kvm closed.
root@c1-bare:~# logout
Connection to c1-bare closed.
root@c2-kvm:~# logout
Connection to c2-kvm closed.
root@c1-bare:~# logout
Connection to c1-bare closed.
root@c2-kvm:~# logout
Connection to c2-kvm closed.
root@c1-bare:~# logout
Connection to 10.137.87.2 closed.
```

Many Mixed
----------

Same configuration but I added 4 mixed peers: 

* [prod-demo-us-1](https://bazaar.subutai.io/peers/6412)
* [prod-demo-eu-1](https://bazaar.subutai.io/peers/6414)
* [ny-edge-kvm-demo](https://bazaar.subutai.io/peers/6424)
* [kg-kvm-edge-asus](https://bazaar.subutai.io/peers/6425)

Using the following containers:

* c1-bare-us
* c2-bare-eu
* c3-kvm-ny
* c4-kvm-kg

Ran the tests first with connectivity and each container could SSH to others in both directions. This time keeping it short to just show log outs for nested ssh sessions. I combined them but this was not exhaustive with every combination. However it seems very solid.

```
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 16:58:13 2018 from 172.16.125.5
root@c2-bare-eu:~# logout
Connection to c2-bare-eu closed.
root@c4-kvm-kg:~# logout
Connection to c4-kvm-kg closed.
root@c2-bare-eu:~# logout
Connection to c2-bare-eu closed.
root@c3-kvm-ny:~# logout
Connection to c3-kvm-ny closed.
root@c1-bare-us:~# logout
Connection to c1-bare-us closed.
root@c2-bare-eu:~# logout
Connection to c2-bare-eu closed.
root@c1-bare-us:~# logout
Connection to 10.13.125.4 closed.
```

Many Mixed w/ Different Configuration
-------------------------------------

Many of the issues I've been finding in the last week seem to be coming from my Acer machine with Debian Desktop on a KVM peer. The peer in NY on the edge is running Ubuntu and it seemed to work just fine. Also the KG KVM peer on the last run above ran on my Asus laptop. Just in case I will try the Acer as a control.


* [prod-demo-us-1](https://bazaar.subutai.io/peers/6412)
* [prod-demo-eu-1](https://bazaar.subutai.io/peers/6414)
* [ny-edge-kvm-demo](https://bazaar.subutai.io/peers/6424)
* [kg-edge-kvm-acer](https://bazaar.subutai.io/peers/6429)

Using the following containers:

* c1-bare-us
* c2-bare-eu
* c3-kvm-ny
* c4-kvm-kg

Ran the tests first with connectivity and each container could SSH to others in both directions. This time keeping it short to just show log outs for nested ssh sessions. I combined them but this was not exhaustive with every combination. Seems solid.

```
root@Container-3-vtV:~# logout
Connection to c3-kvm-ny closed.
root@Container-2-HS9:~# logout
Connection to c2-bare-eu closed.
root@Container-3-vtV:~# logout
Connection to c3-kvm-ny closed.
root@Container-2-HS9:~# logout
Connection to c2-bare-eu closed.
root@Container-1-0PN:~# logout
Connection to c1-bare-us closed.
root@Container-2-HS9:~# logout
Connection to c2-bare-eu closed.
root@Container-1-0PN:~# logout
Connection to c1-bare-us closed.
root@c4-kvm-kg:~# logout
Connection to c4-kvm-kg closed.
root@Container-1-0PN:~# logout
Connection to 10.44.13.4 closed.
```
 

