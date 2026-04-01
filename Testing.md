## Items needed
- Assembled device
- Diluted odorants
- Syringes

## Instructions

The [whirly_bird_web.ino](url) Arduino file is set up to run out-the-box. 

### Adding Odorants

The first channel is a designated clean air channel. Use channels 2, 3, and 4 for your diluted odorants. Use the syringes to insert the odorants into the self-healing injection ports for each channel. You should only need to insert 0.1mL of solution for each odorant. Be sure to mark down which odorants went into which channels when inserting odorants. 

### Arduino

1. Download [whirly_bird_web.ino](url).
2. In Arduino, navigate to the library manager and download the following libraries:  
    + [Async TCP](https://github.com/ESP32Async/AsyncTCP) by ESP32Async
    + [ESP Async WebServer](https://github.com/ESP32Async/ESPAsyncWebServer) by ESP32Async
    + [AccelStepper](https://www.airspayce.com/mikem/arduino/AccelStepper/) by Mike McCauley
3. Navigate to the boards manager and download the [esp32](https://github.com/espressif/arduino-esp32) boards library by Espressif Systems.
4. You can update the web server code in Arduino to ensure the button names have the correct odorants for each channel (line 73). By default, Benzaldehyde is in channel 2, Geosmin is in channel 3, and D-limonene is in channel 4. 
5. Connect the ESP32 microcontroller to your machine via USB-C. Arduino will automatically detect the microcontroller and its connected port. Make sure the board type matches the board you are using (for example, "Sparkfun ESP32-C6 Thing Plus" for the ESP32-C6 Microcontroller). 
6. Upload the code to the board.

### Web Interface

1. Ensure the device is properly connected and powered on (11.1V RC battery connected to PCB, 3.7V LiPo battery connected to microcontroller).
2. Connect to the WiFi network "smell-engine-esp32" (password="password")
3. Once connected, open [http://192.168.4.1](http://192.168.4.1) in your web browser.