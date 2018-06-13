[kvm-bare-metal-test](https://bazaar.subutai.io/users/180/environments/40897)
------------------------------------------------------------------------------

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