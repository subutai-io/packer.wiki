Overview
--------

The Packer generated Subutai Vagrant boxes use the following configuration sources to parameterize and control the box provisioning processes:

1. **Smart Defaults**: default values for parameters based on the most common user use cases
2. **User Overrides**: overrides specified by users in a subutai.yaml (next to Vagrantfile)
3. **Env Overrides**: overrides provided when invoking vagrant commands

### Parameters

| Name | Default | Type | State | Short Description |
| ---- | ------- | ---- | ----- | ----------------- |
| DESIRED_PORT | 9999 | int | done | console port desired if available |
| ALLOW_INSECURE | false | bool | done | allow insecure CDN downloads | 
| SUBUTAI_ENV | prod | enum | done | Subutai environment to use: prod, master, dev |
| SUBUTAI_PEER | true | bool | done | provision the management console (peer) |
| SUBUTAI_RAM | 4096 (MB) | int | done | RAM memory assigned to the VM in MB |
| SUBUTAI_CPU | 2 | int | done | virtual CPU's assign to the VM |
| SUBUTAI_SNAP | null | path | in progress | path to executable hook or snap file to provision |
| SUBUTAI_DESKTOP | false | bool | planned | installs peer with desktop, tray and p2p client |
| SUBUTAI_MAN_TMPL | null | path | in progress | path to executable hook or management template to provision |
| APT_PROXY_URL | null | url | in progress | alters apt configuration to use this apt proxy |


### Precedence and Authoritative Values

All parameters have smart defaults. These are automatically set in a hash on startup. Next, if present a user subutai.yaml file is loaded and any configuration parameter values present in it override the smart defaults in the hash. The configuration by YAML file is used to apply the final set of overrides. 

Being the last to override values, the configuration by YAML file has the last word and is the authoritative configuration source. Configuration by subutai.yaml file is great for automation, developers, testers and project contributor. It will most likely not be used by the average user.
