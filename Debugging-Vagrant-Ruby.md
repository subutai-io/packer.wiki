Install pry-byebug:

> vagrant plugin install pry-byebug

Require `pry-byebug` in the Vagrantfile of the box under `~/.vagrant/boxes`:

> require 'pry-byebug'

Put the following line in your Vagrantfile or any Ruby code to break at any point:

> binding.pry

Then run vagrant commands and you'll drop into a pry REPL shell. I ran a vagrant up and dropped into the following shell. Notice the binding.pry line above where execution stopped:

![](https://user-images.githubusercontent.com/10051386/33662016-81433e2a-dab4-11e7-96f7-c564d012be77.png)

Wishes
------
- Would love for RubyMine to allow me to debug within it using pry-byebug.

Sources
-------
[Debugging Vagrant Plugins](https://linuxsimba.com/debugging-vagrant-plugins)