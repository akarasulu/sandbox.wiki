I'm trying to find the cause of the networking issues with SSH key exchange. To determine what's happening I am using multiple different combinations of environments with different kinds of Subutai peers.

* [Bare Metal](https://github.com/akarasulu/sandbox/wiki/Bare-Metal)
* [KVM](https://github.com/akarasulu/sandbox/wiki/KVM)
* [Mixed Bare Metal and KVM](https://github.com/akarasulu/sandbox/wiki/Mixed-Bare-Metal-and-KVM)

Notes and Ideas
---------------

* Trying to test one big mega environment with several applications and several peers instead of having multiple environments. I have a feeling we might have a congestion problem when there are too many environments and too many client configurations from the same Internet line trying to access them. 
* [EXPERIMENTS] With even one environment but with lots of peers I am cycling in states (this includes the aws, gce, kvm, and our s4u peers in that one environment) ... I will destroy it but I wanted record this information 