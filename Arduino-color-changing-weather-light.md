# Morning light for nigh towls 
On this page I will explain how to create light that changes colour based on the weather using Arduino, an LED light strip and the "Buienradar" API.

## Introduction
Ever laid in bed wondering what kind of weather you'll face when you open the curtains in the morning?? Well I have. That's why IntelliVent has added this light to the IntelliVentilator. This way the user can see what the weather is at a single glance.

I'll be guiding you step by step through the process, Pictures, common mistakes and bad jokes included.😄 

## Step 1, Collect the required components:
In this case we'll require

- 1x Arduino Board with wifi functionality (I use the ESP8266)
![Afbeelding van WhatsApp op 2023-10-17 om 22 10 39_b4ea1139](https://github.com/Quinesha/IoT/assets/113134070/8eb82d0d-8b46-4afb-8587-918a16e5f765)


- 1x LEDstrip
![Afbeelding van WhatsApp op 2023-10-17 om 22 10 39_da61a1ef](https://github.com/Quinesha/IoT/assets/113134070/76e7f692-074a-4323-aa5b-273953023c33)

- 1x usb c to micro usb b cable (or another cable that connects to both your computer and Arduino board that can transfer data)
![Afbeelding van WhatsApp op 2023-10-17 om 22 09 37_1cf98c34](https://github.com/Quinesha/IoT/assets/113134070/ca4909c9-9439-4f96-a496-d4d753464193)

- Install the Arduino IDE:
(install for windows)
https://docs.arduino.cc/software/ide-v1/tutorials/Windows

(install for macOS)
https://docs.arduino.cc/software/ide-v1/tutorials/macOS

- Buienradar API

## Step 2, connect the cables from the LEDstrip to the Arduino board

- connect the wire from 5V to 3V3
- connect the middle wire (Din) to D5
- connect GND wire to GND

![Afbeelding van WhatsApp op 2023-10-17 om 21 50 53_7273ad4d](https://github.com/Quinesha/IoT/assets/113134070/76b4a0ad-7c68-4b38-b403-3249b2f02a93)

![Afbeelding van WhatsApp op 2023-10-17 om 22 09 37_52755a22](https://github.com/Quinesha/IoT/assets/113134070/2c526122-5ea6-4a96-99f4-a67af4e6e6fd)

Now you're all set :)

## Step 3, connect to you Arduino board:

To connect your Arduino board to your laptop, pc, or whatever else you're using. You'll need a cable capable of transferring data.
I use a usb c to usb b micro as my cable.

![Afbeelding van WhatsApp op 2023-10-17 om 22 05 10_e04d0946](https://github.com/Quinesha/IoT/assets/113134070/dfd570c8-4493-4ece-82de-db8bb9e4cd18)

## Step 4, start your Arduino sketch:


