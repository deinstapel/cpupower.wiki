# This is deprecated as of V2

### 0. Dependencies

To use this extension you need the intel_pstate cpu frequency scaling driver, which is default from Linux 3.9  
In addition you need gnome (it's an extension :D) and policykit, as you can set the cpu frequency only as root and you don't want to enter your root password everytime you set the CPU frequency range, do you?

### 1. Clone this repo

You should clone to `~/.local/share/gnome-shell/extensions/cpupower@mko-sl.de`.

### 2. Install extenal tools and security exception

First you need to copy the file externals/cpufreqctl to anywhere in your $PATH (I prefer /usr/local/bin), then make sure it is executable.  
You can test if it works if you enter  
`cpufreqctl max get`  
in your command line. 

Then you need to copy the file externals/mko.cpupower.policy in /usr/share/polkit-1/actions/ to add a rule to policykit so you don't have to enter your password every time this script is called.  
Test this by entering:  
`pkexec cpufreqctl max get`  
If you get the same value as above, everything is working and you can proceed to the next step.

### 3. Restart Gnome-Shell

Either reboot or restart your display manager or restart Gnome-Shell (Alt+F2, r)
