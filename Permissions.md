## Policykit integration

My [[cpufreqctl]] script needs root access to set the minimum/maximum cpu frequency or to control turbo boost. To gain root access I use policykit, which comes by default with gnome.

To allow this, it is neccessary to install a security exception. You need to copy the file [mko.cpupower.policy](https://raw.githubusercontent.com/martin31821/cpupower/master/externals/mko.cpupower.policy) to /usr/share/polkit-1/actions/ to add a rule to policykit so you don't have to enter your password every time this script is called.

Assuming you have [[cpufreqctl]] installed, you can test this by entering:
`pkexec cpufreqctl turbo 0`, which should disable turbo boost.