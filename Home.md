This space will help you get up to speed running the system.

### Important Files
* [ArduinoClient](https://github.com/weikangong/CG3002/tree/master/final/ArduinoClient)
* [RpiClient](https://github.com/weikangong/CG3002/tree/master/final)
* [5 Moves Evaluation Server](https://github.com/weikangong/CG3002/tree/master/comms)

### Sections
* [Arduino](https://github.com/weikangong/CG3002/wiki/Arduino)
* [Raspberry Pi](https://github.com/weikangong/CG3002/wiki/Raspberry-Pi)
* [Server](https://github.com/weikangong/CG3002/wiki/Server)

### Caveats
**Refer here for troubleshooting. Add on any limitations/issues you have found!**
* When restarting whole system, both `RpiCLient.py` and `ArduinoClient.ino` must restart to initiate handshake again
>    ~~1. How to restart ArduinoClient.ino: Close serial monitor and open again OR press reset button on Arduino~~
>    ~~2. How to restart RpiClient.py: Ctrl+C to terminate program, if does not terminate, close terminal, refer to next troubleshoot~~
> 1. RpiClient.py will on `KeyboardInterrupt` initiate a reset of Arduino automatically, no need for manual reset.

* When terminating RpiClient.py, it might not fully terminate and cause subsequent runs of RpiClient.py to fail handshake, to resolve this:
>    1. In Rpi terminal, run `htop`
>    2. Find the processes that are still running, look for commands like `sudo python RpiClient.py...`
>    3. Take note of the pids
>    4. Exit out of `htop`
>    5. Kill the processes: `sudo kill -9 <pid>`

