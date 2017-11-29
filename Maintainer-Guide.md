
### When in doubt, use the rule of thumb

KISS: Keep it simple stupid!

* We make the most common user use case uber easy, developers do more work.
* Users are not going to be using the dev and master environments. 
* Users can and will install anywhere without following a convention.
* Nat configurations will always work regardless of the LAN environment.
* Most users want a peer to try out the product. Don't talk about resource hosts yet.
* Don't talk show! Instead of gobs of text directions, just guide the user.
* Go simple to complex, as we go from common to obscure.

### Direct Approaches from Rules

Once these are satisfied then you can do stuff for the developers, testers, and project contributors. With these in mind we do the following:

* Always provision a production peer, with the management console, by default. If users know what a resource host is and want to create one and add it to a peer, then they can use one of the configuration mechanisms.
* Other environments are for developers, testers, and contributors so they can use one of the configuration mechanisms.
* Go with NAT as the default. Name boxes explicitly:
  * subutai/private_nat
  * subutai/public_lan
* Launch a browser to the console URL after provisioning: fuck the links. Let the Subutai Console walk the user through getting his shit together by requiring it to get into the console. See issue for this [here](https://github.com/subutai-io/base/issues/2155). **PROBLEM**: DO NOT LAUNCH IF HEADLESS, AND PROVIDE SUPPRESSION PARAMETERS.