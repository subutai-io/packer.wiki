Configuration Overrides and Precedence
--------------------------------------

The Packer generated Subutai Vagrant boxes use the following configuration information sources:

1. **Smart Defaults**: defaults values for parameters based on most common user use cases
2. **User Overrides**: overrides specified by users in a subutai.yaml file
3. **Layout Overrides**: overrides based on the directory path component names leading to the Vagrantfile

### Rules of Thumb

KISS: Keep it simple stupid!

* We **MUST** make the most common user use case uber easy, **NOT** the developers.
* Users are not going to be using the dev and master environments. 
* Users can and will install anywhere without following a convention.
* Nat configurations will always work regardless of the LAN environment.
* Most users want a peer to try out the product.
* Don't talk show! Instead of directions guide the user.
* Go simple to complex, as we go from common to obscure.

### Direct Approaches from Rules

Once these are satisfied then you can do stuff for the developers, testers, and project contributors. With these in mind we do the following:

* Always provision a production peer, with the management console, by default. If users know what a resource host is and want to create one and add it to a peer, then they can use one of the configuration mechanisms.
* Other environments are for developers, testers, and contributors so they can use one of the configuration mechanisms.
* Configuration by directory layout mechanisms might work for developers, testers, and automation tools but they will not work for users so do not expose them to it. Users will not follow conventions.
* Go with NAT as the default. Name box explicitly:
  * subutai/natted (no more nobridge negation)
  * subutai/bridged 
* Launch a browser to the console URL after provisioning: fuck the links. Let the Subutai Console walk the user through getting his shit together by requiring it to get into the console. See issue for this [here](https://github.com/subutai-io/base/issues/2155).

### Precedence and Authoritative Values

All parameters have smart defaults. These are automatically set in a hash on startup. Next, if present a user subutai.yaml file is loaded and any configuration parameter values present in it override the smart defaults in the hash. Lastly, the configuration by directory layout is used to apply the final set of overrides. 

Being the last to override values, the configuration by directory layout has the last word and is the authoritative configuration source. This is purposely done because the location of the Vagrantfile, and the VM configuration managed by vagrant cannot easily be changed. 

Configuration by layout and by subutai.yaml file is great for automation, developers, testers and project contributor. It will not be used by the average user.
