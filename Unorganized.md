Thoughts and Ideas
------------------

The Vagrant box should never touch the subutai.yaml file. It should not write it out. If some values need to be stored or reported then they can be dumped into a different YAML file like status.yaml. This should probably go into the right place in the dot.vagrant hidden directory which vagrant will be cleared out on `vagrant destroy`. This way we can avoid the situation of users and vagrant changing things and everything gets jumbled up.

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
* subutai/in_nat      subutai/on_lan

### ABANDONED
Might be good to add an optional section to the name path component to indicate additional configuration values. This goes only so far though since we cannot possibly embed every configuration parameter this way. Might not even be worth it? It looks like it will cause more headaches than it will solve. Yup abandoned this approach.

### Subutai Plugin
The Vagrantfile should automatically install the Subutai Plugin. We can do this by system command if we have to but other mechanisms also exist. This way we can combine plugin capabilities and ruby utility functions together. But best comes from supporting REST and CLI APIs to further automate Subutai features to build intricate configurations. Some automation ideas:

* Register the Peer with the Hub
* In Multi-VM configurations register Resource Hosts with a Peer
* Connect Peers in different networks with each other without the Hub

All these operations can actually be done using the ruby file loading scheme and their packaging into the box. Perhaps that's the first step. Then we can move on to providing more integrated Subutai Vagrant commands. I would love to for example, start up a container and provision it with Vagrant. Or better yet start up an entire environment and provision it. These scenarios should be possible in a local, distributed, hub-less or with hub manner. Pre-requisites for this are REST API's for the Hub, the Subutai Console, and for Resource Hosts.
