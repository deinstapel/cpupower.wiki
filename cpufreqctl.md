## cpufreqctl

cpufreqctl is my script to interact with the intel_pstate driver, it is currently able to:

* get the minimum and maximum frequency
* set the minimum and maximum frequency
* get the state of the turbo boost
* enable/disable turbo boost

## Usage

| What | How |
| ---- | ---- |
| get minimum frequency | `cpufreqctl min get` |
| get maximum frequency | `cpufreqctl max get` |
| set minimum frequency | `cpufreqctl min [0..100]` |
| set maximum frequency | `cpufreqctl max [0..100]` |
| get turbo boost state | `cpufreqctl turbo get` |
| enable turbo boost    | `cpufreqctl turbo 1` |
| disable turbo boost   | `cpufreqctl turbo 0` |

## Installation

# Warning: Just do this, if you plan to use the script standalone!

* just download the bash script from [here](https://raw.githubusercontent.com/martin31821/cpupower/master/cpufreqctl)
* put it anywhere in your PATH (you can also put this to ~/.local/bin, so you don't bother other users of the system)
* test this by entering any command from above.

## Troubleshooting

* I can not set any frequencies at all
  * Make sure you execute cpufreqctl as root
  * Make sure you actually use the pstate driver
* I can not execute the script
  * Make sure the script is executable
  * Make sure the script is located in any directory within your PATH