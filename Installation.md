## Installation

As of V2, the recommended way to install the extension, is via extensions.gnome.org.
After the first launch, it will show a file with more instructions to you.

In case you missed this file or it was not displayed, here are the instructions again:
Please copy the file `~/.local/share/gnome-shell/extensions/cpupower@mko-sl.de/mko.cpupower.policy` to `/usr/share/polkit-1/actions`

To do so, you can use the following command:
```
sudo cp ~/.local/share/gnome-shell/extensions/cpupower@mko-sl.de/mko.cpupower.policy /usr/share/polkit-1/actions/
```

Also change ownership of cpufreqctl tool:
```
sudo chown root:root ~/.local/share/gnome-shell/extensions/cpupower@mko-sl.de/cpufreqctl 
sudo chmod 0555 ~/.local/share/gnome-shell/extensions/cpupower@mko-sl.de/cpufreqctl
```

After you did this, restart gnome-shell:

```
dbus-send --type=method_call --print-reply --dest=org.gnome.Shell /org/gnome/Shell org.gnome.Shell.Eval string:'global.reexec_self()'
```
