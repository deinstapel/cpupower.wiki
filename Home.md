# CPUPower

This is CPUPower, a simple gnome-shell extension to manage the intel_pstate driver.

See [[Features]] for a complete list of existing and planned features


See [[Installation]] first as this extension needs some external tools (which are provided in the repo)


This extension consists of 3 parts:
* The external script which is the interface to the intel_pstate driver, [[cpufreqctl]]
* An exception for policykit (the permission service)
* The actual gnome-shell extension

For further details on the [[cpufreqctl]] see the corresponding Article

The policykit interaction and integration is described in [[Permissions]]