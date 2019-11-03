### Setup ArduinoClient
1. Ensure you have the latest Arduino IDE: [ARDUINO 1.8.10](https://www.arduino.cc/en/Main/software)
2. Connect Arduino to computer port
3. Select Arduino/Genuino Mega in Tools > Board
4. Link port in Arduino IDE: Tools > Port > Arduino MEGA (COM<Integer>)
5. For first time setup, download libraries: Tools > Manage Libraries
> Some libraries that needs downloading:    
> 1. FreeRTOS by Richard Barry
> 2. MPU6050 by Electronics Cats
6. Upload to Arduino
7. Open Serial Monitor: Tools > Serial Monitor OR `Ctrl+Shift+M`, this will come in handy when restarting program