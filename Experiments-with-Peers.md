I'm trying to find the cause of the networking issues with SSH key exchange. To determine what's happening I am using multiple different combinations of environments with different kinds of Subutai peers.

Two S4U Bare Metal Peers
------------------------

I created an environment with two stock debian-stretch base template containers across 2 bare metal peers running Subutai. These servers are hosted on S4U with one in the EU and one in the US:

* [prod-demo-us-1](https://bazaar.subutai.io/peers/6412) running c1-us
* [prod-demo-eu-1](https://bazaar.subutai.io/peers/6414) running c2-eu 

Then I ran some SSH tests where I SSH'd back and forth to see if it blocks:

```
root@c1-us:~# ssh c2-eu
Warning: Permanently added 'c2-eu' (ECDSA) to the list of known hosts.
Linux c2-eu 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 15:04:36 2018 from 172.16.181.252
root@c2-eu:~# ssh c1-us
Warning: Permanently added 'c1-us' (ECDSA) to the list of known hosts.
Linux c1-us 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 15:04:37 2018 from 172.16.181.251
root@c1-us:~# ssh c2-eu
Linux c2-eu 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 15:04:47 2018 from 172.16.181.4
root@c2-eu:~# ssh c1-us
Linux c1-us 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 15:04:52 2018 from 172.16.181.3
root@c1-us:~# ssh c2-eu
Linux c2-eu 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jun 13 15:04:58 2018 from 172.16.181.4
root@c2-eu:~# logout
Connection to c2-eu closed.
root@c1-us:~# logout
Connection to c1-us closed.
root@c2-eu:~# logout
Connection to c2-eu closed.
root@c1-us:~# logout
Connection to c1-us closed.
root@c2-eu:~# logout
Connection to c2-eu closed.
root@c1-us:~# logout
Connection to 10.253.124.2 closed.

C:\Users\User>
``` 

All worked fine. The opposite starting point should also work fine.