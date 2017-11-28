Thoughts and Ideas
------------------

The Vagrant box should never touch the subutai.yaml file. It should not write it out. If some values need to be stored or reported then they can be dumped into a different YAML file like status.yaml. This should probably go into the right place in the dot.vagrant hidden directory which vagrant will be cleared out on `vagrant destroy`.

Need to consider the lifecycle here very carefully when dealing with mac addresses in the bridged box only. Don't mess with the mac address in the natted (private) box. Maybe we need better names for these for people to understand like private vs. public or perhaps something more specific like privnet vs. publnet, or even spell it all out with private_net vs. public_net? What looks better and makes more sense?

* subutai/private     subutai/public
* subutai/prinet      subutai/pubnet
* subutai/privnet     subutai/publnet
* subutai/private_net subutai/private_net
* subutai/natted      subutai/bridged
* subutai/nat         subutai/lan
* subutai/prinat      subutai/publan
* subutai/private_nat subutai/public_lan
* subutai/private_nat subutai/public_bridged
* subutai/innat       subutai/onlan


