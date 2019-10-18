Welcome to the CG3002 wiki!

This space will help to get you up and running the full system.

### Important files
* [ArduinoClient](https://github.com/weikangong/CG3002/tree/master/comms/ArduinoClient)
* [RpiClient](https://github.com/weikangong/CG3002/tree/master/comms)

# Setups
* [Arduino](https://github.com/weikangong/CG3002/wiki/Arduino)
* [Raspberry Pi](https://github.com/weikangong/CG3002/wiki/RaspberryPi)

### Caveats
* When restarting whole system, both `RpiCLient.py` and `ArduinoClient` must restart to initiate handshake again
* When terminating RpiClient.py to restart, it might not fully terminate and cause subsequent runs of RpiClient.py to fail handshake, to resolve this:
1. In Rpi terminal, run `htop`
2. Find the processes that are still running, look for commands like `sudo python RpiClient.py...`
3. Take note of the pids
4. Exit out of `htop`
5. Kill the processes in this manner: `sudo kill -9 <pid>`
Add on any limitations/issues you have found!
