**WARNING**: Disclaimer! Work in progress! Please help! This document is more of a specification written as the user documentation. Looking for any comments or advice. Please post your suggestions here: https://github.com/subutai-io/packer/issues/1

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

Configuration Overview
----------------------

The Packer generated Subutai Vagrant boxes use the following configuration sources to parameterize and control the box provisioning processes:

1. **Smart Defaults**: default values for parameters based on the most common user use cases
2. **Project Overrides**: overrides specified by projects in a `vagrant-subutai.yml` file (next to the Vagrantfile)
3. **User Overrides**: overrides specified by users in a `vagrant-subutai.yml` file in the `$HOME/.vagrant-subutai` folder
3. **Env Overrides**: overrides provided on the CLI when invoking Vagrant commands

Here's what a `vagrant-subutai.yml` file might look like:

```yaml
SUBUTAI_PEER: false
SUBUTAI_ENV: 'dev'
ALLOW_INSECURE: true
DESIRED_CONSOLE_PORT: 19999
SUBUTAI_CPU: 4
SUBUTAI_RAM: 8192
DISK_SIZE: 100
```

Here's what an invocation of vagrant up might look like with environment overrides:

```console
SUBUTAI_RAM=768 SUBUTAI_PEER=false SUBUTAI_ENV=sysnet vagrant up --provider libvirt
```

### Parameters

All parameters specified on the CLI are the same as those used in the `vagrant-subutai.yml` file. The parameters, defaults, data type, the current state of implementation with a short description are given in the table:

| Name | Default | Type | State | Short Description |
| ---- | ------- | ---- | ----- | ----------------- |
| DESIRED_CONSOLE_PORT | 9999 | int | done | console port desired if available |
| ALLOW_INSECURE | false | bool | done | allow insecure CDN downloads | 
| SUBUTAI_ENV | prod | enum | done | Subutai environment to use: prod, master, dev |
| SUBUTAI_PEER | true | bool | done | provision the management console (peer) |
| SUBUTAI_RAM | 4096 (MB) | int | done | RAM memory assigned to the VM in MB |
| SUBUTAI_CPU | 2 | int | done | virtual CPU's assign to the VM |
| SUBUTAI_SNAP | null | path | done | path to executable hook or snap file to provision |
| SUBUTAI_DESKTOP | false | bool | planned | installs peer with desktop, tray and p2p client |
| SUBUTAI_MAN_TMPL | null | path | done | path to executable hook or management template to provision |
| APT_PROXY_URL | null | URL | done | alters apt configuration to use this apt-proxy |
| PROVISION | true | bool | done | enables or disables Subutai provisioning (including snap) |
| PASSWORD_OVERRIDE | null | string | done | overrides the `subutai` user's password, root is not effected |
| AUTHORIZED_KEYS | null | path | done | appends (file specified by path value) contents to `subutai` and `root` user's `.ssh/authorized_keys` files |
| BRIDGE | null | string | done | sets the name of the bridge interface to use on local hypervisor host |
| DISK_SIZE | 100 | int | done | sets the size of the VM disks in unit gb |
| SUBUTAI_ENV_TYPE | null | string | done | Blueprint Provisioning environment type (`bazaar` or `peer`) | 
| SUBUTAI_NAME | My Peer | string | done | sets the name of the peer  |
| SUBUTAI_SCOPE | Public | string | done | sets the peer's scope (`Public` or  `Private`) |
| SUBUTAI_USERNAME | `admin` | string | done | the name of the peer console user with admin rights |
| SUBUTAI_PASSWORD | null | string | done | the password of the peer console user with admin rights |
| USER_VARIABLES | null | JSON Object | done | sets the Blueprint's user-variables Ex: `{"environmentName": "My Environment"}` |
| BAZAAR_EMAIL | null | string | done | the email identity of the Bazaar user to register the peer under |
| BAZAAR_PASSWORD | null | string | done | the password of the Bazaar user |

**NOTE**: the console `admin` user password needs to be set to something other than `secret`

Some of these may change. Nothing is guaranteed.

### Precedence and Use

All parameters have smart defaults. These are automatically set in a hash on startup. Next, if present, a `vagrant-subutai.yml` file is loaded from the project next to the Vagrantfile. Configuration parameters with non-null values override the smart defaults in the hash. Users can further override these values by specifying global overrides in their personal `$HOME/.vagrant-subutai/vagrant-subutai.yml` or by specifying per run overrides directly on the CLI when invoking the vagrant up command.

Configuration by `vagrant-subutai.yml` or from the CLI is great for automation, developers, testers and project contributor. It will most likely not be used by the most common users.

Some parameter values are only applied when performing the first `vagrant up` to build the machine. This is the case for parameters like the SUBUTAI_CPU, SUBUTAI_RAM, and SUBUTAI_ENV settings.  

Personal user settings can in `$HOME/.vagrant-subutai/vagrant-subutai.yml` override values used by all project's but command line run parameters override them. 

So the precedence to override from 'strongest' first to 'weaker' is as follows: 

1. CLI Run Overrides
2. Personal Global Overrides
3. Per Project Settings
4. Smart Defaults

### Use Case

I hate to hardcode anything and want to always maximize usability.

#### Passwords and SSH Keys

I never hardcode things like passwords and keys. I keep them in my personal configuration to override existing values. So here's what the contents of my `$HOME/.vagrant-subutai/vagrant-subutai.yml` looks like:

```yaml
PASSWORD_OVERRIDE: 'secret'
AUTHORIZED_KEYS: '/Users/jdoe/.ssh/authorized_keys'
BRIDGE: 'en0: Ethernet 1'
APT_PROXY_URL: 'http://apt:3142'
PROVISION: false
```

**NOTE**: This is on my Mac, so these values will be different on Linux or Windows.

#### No More Annoying Bridge Questions

You'll notice that I also specified a **BRIDGE** value for the interface bridge device I want to use on my machine. This way Vagrant stops annoying me with the question about which bridge interface I want to use.

#### Provisioning

Sometimes I uses these VM's for things **NOT** related to Subutai. So I just don't bother provisioning anything more than the OS. Later on if I need to I can always change this value for the project and just re-provision using:

`vagrant provision`

#### Performance

I've got my own APT proxy cache so I have the **APT_PROXY_URL** variable set. I also have a CDN cache node but I just put that into DNS so I don't have to specify anything. Installations are fast, I feel good.

### Slow Internet? 

#### Use a caching apt proxy!

If you're constantly downloading building new machines you should use the project's provided Dockerfile or Vagrantfile to launch an apt package caching proxy service. A Dockerfile and Vagrant file is provided for this in the packer project:

* [Dockerfile](https://github.com/subutai-io/packer/blob/master/cache/Dockerfile)
* [Vagrantfile](https://github.com/subutai-io/packer/blob/master/cache/Vagrantfile) 
* **TODO**: Build a Subutai Template and Blueprint for apt-cacher-ng.

#### Local CDN Cache Node

This speeds up package downloads by locally caching them. 

We have a Subutai Templates for all environments on the Bazaar. If you have a Subutai Peer setup on your LAN, you can `subutai import` the template you need and expose port 8338. You'll need to setup local DNS to point the relevant CDN environment domain names to it:

```
subutai[-${env}] import cdn-cache
```

You can build your images using the directions here: https://github.com/subutai-io/gorjun/wiki/Nginx-cache

### Modal Hook Scripts

The hook feature involves two parameters for specifying an alternative snap package or management template: SUBUTAI_SNAP and SUBUTAI_MAN_TMPL. These parameters have path values and are modal. Modal, meaning they can point to either a non-executable file to upload into the VM or to a hook shell script (*Nix + macOS) or a batch file (Windows) to execute. The hook script returns a single value, the path to the file to upload.

> This feature has been put in place to facilitate integration with build systems and to provide developers with the tools they need to test changes to Subutai in isolation. The hook script may fire up a process, VM, or container to build the file that will be provisioned. It may ask Jenkins to build it, wait, then pull down the file to provide it to the Subutai Vagrant box. 

The two parameters for replacing the Subutai Snap, and the Subutai Management Template will be automatically triggered when the following sibling files to the Vagrantfile are found:

| Parameter | Default Sibling Hook File | 
| --------- | ------------------------- |
| SUBUTAI_SNAP | snap_hook.[sh\|bat]     |
| SUBUTAI_MAN_TMPL | management_hook.[sh\|bat] |

So values don't need to be set if these file names are used for hook scripts.

This is to make life easy for developers, testers, and maintainers where you can point to different build configurations with a symbolic link. The snap_hook.sh link can point to any build configuration. Here I switch from foo.sh to bar.sh by changing that symlink:

```console
newton:test akarasulu$ ls -l
total 72
-rw-r--r--  1 akarasulu  staff  79 Nov 29 05:03 Vagrantfile
-rwxr-xr-x  1 akarasulu  staff  80 Nov 30 01:59 dev.sh
-rw-r--r--  1 akarasulu  staff  78 Nov 30 03:29 dev.yml
-rwxr-xr-x  1 akarasulu  staff  80 Nov 29 10:49 master.sh
-rw-r--r--  1 akarasulu  staff  78 Nov 30 03:29 master.yml
-rwxr-xr-x  1 akarasulu  staff  80 Nov 30 03:29 prod.sh
-rw-r--r--  1 akarasulu  staff  78 Nov 30 03:29 prod.yml
lrwxr-xr-x  1 akarasulu  staff   6 Nov 30 03:28 snap_hook.sh -> dev.sh
lrwxr-xr-x  1 akarasulu  staff   8 Nov 30 03:29 vagrant-subutai.yml -> dev.yml
```

Nothing stops you from using snap_hook.sh as the actual builder script. That is you don't need to use the technique above. Notice I do the same thing with the vagrant-subutai.yml file, pointing it to the configuration I want to use. This is great for devops, ci, and testing.

**WARNING**: You must make sure the environment associated with the alternative snap or management package coincides with the SUBUTAI_ENV setting.
