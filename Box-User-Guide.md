**WARNING**: Probes network with 3 broadcast pings and arp table checks to make sure random mac addresses are unique on the network. This is used for the bridged interface.

Quick Start
-----------

Quick start to have a Subutai Peer up in 3-10 minutes:

```console
vagrant plugin install vagrant-subutai
vagrant plugin install vagrant-vbguest
vagrant init --minimal subutai/xenial
vagrant up
```

This sets up a Subutai Peer using Ubuntu Xenial. If you prefer Debian instead just substitute `stretch` for the box name:

```console
vagrant plugin install vagrant-subutai
vagrant plugin install vagrant-vbguest
vagrant init --minimal subutai/stretch
vagrant up
```

Follow the directions it prints out to get to the console:

```console
    default: 
    default: SUCCESS: Your peer is up. Welcome to the Horde!
    default: -----------------------------------------------
    default: 
    default: Next steps ...
    default: Make sure Subutai's E2E Extension/Plugin is installed in your browser
    default: Search for 'Subutai' in your browser's extension/plugin store to find it and install.
    default: 
    default: Console URL: https://172.16.1.121:8443
    default: Default u/p: 'admin' / 'secret'
    default: 
    default: Vagrant ssh and change the default 'subutai'/'ubuntai' user password!
    default: If you forget the url, just take a look in .vagrant/generated.yml
```

The boxes will be generally available soon (will ping on our Slack) on Vagrant Cloud under the [Subutai Account](https://app.vagrantup.com/subutai). The two new boxes:

| Box | Description |
| --- | ----------- |
| subutai/xenial | This creates a VM based on Ubuntu Server 16.04.3. (Recommended) |
| subutai/stretch | This creates a VM based on Debian 9.x. |


Provider Box Status
-------------------

These are for the traditional type-1 and type-2 hypervisors:

| Hypervisor | Status |
| -------- | ------ |
| VirtualBox | done |
| VMware-Fusion | planned |
| VMware-Desktop | planned |
| QEMU (libvirt) | planned |
| Parallels | planned |
| Hyper-V | thinking about it |
| vSphere | thinking about it |

Peers and resource hosts on cloud providers should be easily provisioned with Subutai Vagrant Boxes as well:

| Cloud | Status |
| ----- | ------ |
| GCE | planned |
| OpenStack | planned |
| AWS | planned |
| Azure | thinking about it |
| Digital Ocean | thinking about it |

See the [Vagrant Subutai Plugin Wiki](https://github.com/subutai-io/vagrant/wiki) for more information on configuration parameters and how to control the provisioning of these boxes. The Vagrant Subutai Plugin and these boxes work in conjunction.