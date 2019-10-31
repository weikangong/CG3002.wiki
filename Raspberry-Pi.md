### Setup connection to Rpi
There are two ways you can access the Rpi OS

**Physical Connection**
1. Connect HDMI, keyboard and mouse to Rpi and use it like a computer

**Remote Connection**
1. This requires physical connection first
2. On bootup, connect to your mobile hotspot, Rpi will autoconnect to authenticated wifi on subsequent bootup
3. Ensure Rpi and computer are on same wifi
4. Download [PUTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for windows. If you are using Bash/Linux/MacOS, no need this step since ssh is built into terminal
5. **For windows**: Open PUTTY, key in IP address of Rpi, this can be found on your phone/computer. Enter the crendential on prompt: `Username: pi, Password: raspberry`
6. **For Bash/Linux/MacOS**: `ssh pi@<IP ADDRESS>`, on prompt password: `raspberry`
 
### Setup RpiClient.py
1. On bootup into Rpi, run `python Desktop/cg3002/final/RpiClient.py [IP ADDRESS] [PORT] [csv <True, False>]`, no configurations needed
2. To find the IP ADDRESS and PORT, refer to [Server Section](https://github.com/weikangong/CG3002/wiki/Server)
3. On prompt secret key: `panickerpanicker`