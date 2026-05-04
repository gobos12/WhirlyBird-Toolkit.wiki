## Items needed

| quantity | item |
| :---: | :--- |
| 1 | Assembled Device |
| 1-3 | Diluted Odorants |
| 3 | [25Ga Syringes](https://www.amazon.com/Disposable-Syringes-Needle-Individually-Sealed/dp/B0BNG5LS9S?crid=8B8TRJ4G8CYK&dib=eyJ2IjoiMSJ9.CDPc3j93eUj-IfOvaBQZuh2dctpxO_Elju3o5BhP11wuF5kT1sidK_o4w9xSu80KDBl0TonUh-qBPTxtiKETKwAmxYwQuUiIK1hLKNLvlEaJhqwUEnWjNYwHGHeB8kSK75TTp6WOW7LRvNrLTvoXw_ZeueR-4Wgh_4msb70BKiGMV0dWQflv7Xoid07HLaQ-I_v4pNMwE5X64kmgz_guV7r5j1p0ykG5Tvmp-VE-Tgc.Dm_9edIyRu3R_UjN5TmtFr2XXQi5TuOvH3K05ZnwdoA&dib_tag=se&keywords=3cc%2Bdisposable%2Bsyringes&qid=1771976491&sprefix=3cc%2Bdisposable%2Caps%2C167&sr=8-4&th=1) |
| 1 | Hydration Backpack |
| 4 | [Pneumatic T-shaped Push to Connect Fitting (PE-3/8)](https://www.amazon.com/Tailonz-Pneumatic-Plastic-Connect-Fittings/dp/B07R2CQKKJ?th=1) |
| 3ft | [Pneumatic 3/8in PU Tubing](https://www.amazon.com/Tailonz-Pneumatic-Meters-Tubing-Transfer/dp/B08K3B1LHN?th=1)

## Instructions

### Diluting Odorants

Odorants can be purchased from [Perfumer's World](https://www.perfumersworld.com/perfume-supplies.php), which offers a wide variety of aromatic chemicals. Although many are pre-diluted with odorless solvents like TEC or DPG, their odors can still be quite strong. 

You can further dilute these chemicals with distilled water or mineral oil. A dilution of 1 part odorant to 10 parts solvent provides a strong, yet manageable scent when used with this device, but feel free to adjust this ratio as needed. If you are new to olfaction devices like the Whirly Bird, we recommend starting with [Geosmin](https://www.perfumersworld.com/view.php?pro_id=5YW18061), [D-Limonene](https://www.perfumersworld.com/view.php?pro_id=3CQ00276), or [Benzaldehyde](https://www.perfumersworld.com/view.php?pro_id=4FN00049). While they are generally considered safe when used properly, you should always handle chemicals with care. Work in a well-ventilated area, avoid direct inhalation, and follow basic lab safety practices when mixing and testing your odors. 

### Adding Odorants

The first channel is a designated clean air channel. Use channels 2, 3, and 4 for your diluted odorants. Use the syringes to insert the odorants into the self-healing injection ports for each channel. You should only need to insert 0.1mL of solution for each odorant. Be sure to mark down which odorants went into which channels when inserting odorants for future reference. 

### Arduino

The [whirly_bird.ino](https://github.com/gobos12/WhirlyBird-Toolkit/blob/main/whirly_bird/whirly_bird.ino) Arduino file is set up to run out-the-box. To flash the code onto your microcontroller: 

1. Download [whirly_bird.ino](https://github.com/gobos12/WhirlyBird-Toolkit/blob/main/whirly_bird/whirly_bird.ino).
2. In Arduino, navigate to the library manager and download the following libraries:  
    + [Async TCP](https://github.com/ESP32Async/AsyncTCP) by ESP32Async
    + [ESP Async WebServer](https://github.com/ESP32Async/ESPAsyncWebServer) by ESP32Async
    + [AccelStepper](https://www.airspayce.com/mikem/arduino/AccelStepper/) by Mike McCauley
3. Navigate to the boards manager and download the [esp32](https://github.com/espressif/arduino-esp32) boards library by Espressif Systems.
    + Make sure the [CP210x USB-to-UART Bridge Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=overview) is installed on your machine. 
4. You can update the web server code in Arduino to ensure the button names have the correct odorants for each channel (line 105). 
5. Connect the ESP32 microcontroller to your machine via USB-C. Arduino will automatically detect the microcontroller and its connected port. Make sure the board type matches the board you are using (for example, "Sparkfun ESP32-C6 Thing Plus" for the ESP32-C6 Microcontroller). 
6. Upload the code to the board.

### Web Interface

1. Ensure the device is properly connected and powered on (11.1V RC battery connected to PCB, 3.7V LiPo battery connected to microcontroller).
2. Connect to the WiFi network "smell-engine-esp32" (password="password")
3. Once connected, open [http://192.168.4.1](http://192.168.4.1) in your web browser.

### Mounting

To make this device wearable, we use a hydration backpack and 3/8in PU tubing.

1. Firmly push one end of the tubing into pneumatic elbow fitting sticking out of the whirly bird. 
2. Place the whirly bird inside the backpack, so the tubing is coming out from inside the pack
3. The tubing will need to split into two branches, so it can go through both openings at the top of the hydration backpack (where the hydration tubes usually exit) To do this: 
    + Cut the tubing just below the backpack zipper
    + Insert the tubing into the bottom port of a T-shaped pneumatic connector 
4. With the remaining tubing, firmly push one end into one of the two top ports of the T-shaped connector inside the bag
5. Route the tube through the openings at the top of the hydration pack, like you would with a standard hydration water reservoir, and insert the other end of the tube into the last port of the T-shaped connector

At this point, your whirly bird mount should look something like this: 

<div align="center">
<img alt="tubing1" src="https://github.com/user-attachments/assets/0e8664ad-36ec-46a4-8f15-63d3de3b0c12" width=300px>
</div>  


From here, use the other 3 T-shaped fittings to estimate where to make the cuts in the tubing. 

<div align="center">
<img alt="tubing2" src="https://github.com/user-attachments/assets/b081be27-ce4f-4408-ace6-bf6d863f0214" width=200px>
<img alt="tubing3" src="https://github.com/user-attachments/assets/8e855d25-6cf2-4a17-84e6-89be60ed3b8d" width=200px>
<img alt="tubing4" src="https://github.com/user-attachments/assets/26e045b7-7727-4a5b-8157-2483a493c018" width=200px>
</div>

The T-shaped fitting in the center can be disconnected and reconnected when putting the backpack on or taking it off. When putting it on, the openings on the T-shaped fittings should be pointed towards your face, so the odorants can reach your nose. 

<div align="center">
<img alt="mount1" src="https://github.com/user-attachments/assets/d788a5bb-1cf6-4e0c-9145-a7f609bc60d7" width=200px>
<img alt="mount2" src="https://github.com/user-attachments/assets/aff2030b-0599-431b-93fb-8cf185f3ca0d" width=200px>
</div>

A short video of myself putting on the backpack with the attached tubing: [Mounting the Whirly Bird (youtube)](https://youtube.com/shorts/7OVXEoqKgjQ)
