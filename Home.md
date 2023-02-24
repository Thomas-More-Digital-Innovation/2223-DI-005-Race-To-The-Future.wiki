# Race To The Future Wiki

This wiki contains all of the information about the Thomas More Race To The Future.

## Table of contents

- [Race To The Future Wiki](#race-to-the-future-wiki)
  - [Table of contents](#table-of-contents)
  - [Introduction](#introduction)
    - [What is Race To The Future?](#what-is-race-to-the-future)
    - [Goal](#goal)
  - [Hardware](#hardware)
    - [Materials](#materials)
      - [Raspberry Pi-based car](#raspberry-pi-based-car)
      - [NVIDIA Jetson Nano-based car](#nvidia-jetson-nano-based-car)
  - [Software](#software)
    - [Making the car go](#making-the-car-go)
  - [Difficulties](#difficulties)

## Introduction

### What is Race To The Future?

Race To The Future is a race, originally organised by PXL, where RC cars are being driven using computer vision and artificial intelligence. The cars can use different kinds of techniques to detect the race track which is built using red tubes on both sides of the track.  
Thomas More took this idea in 2022 and developped their own Race To The Future. This race is being driven against engineering students of the KU Leuven. The teams are sized for 3 students, each time has their own race car and modifications and there is a total of 4 race cars available. 2 for Thomas More, and 2 for KU Leuven respectively.

### Goal

The goal of the Thomas More Race To The Future is to drive a newer version of the race cars autonomously.  
Second year students will start by doing this with computer vision, whilst third year students will start by doing this with artificial intelligence.

## Hardware

![Top-down view of the car with a Jetson Nano.](https://github.com/Thomas-More-Digital-Innovation/2223-DI-005-Race-To-The-Future/raw/main/documents/pictures/build/IMG_1707.JPG)

In 2022-2023 the cars have been built by two teams. Team 1 are the students of 2 DI, team 2 are the students of 3 DI, team *"Three Guys Racing"*. You can find a full BOM in the table below.

### Materials

#### Raspberry Pi-based car

| Article                                                                                                                                                     | Description                                                                                                                                                       | Unit  | Price/unit | Amount |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | ---------- | ------ |
| [T2MT4931BBU](https://www.mcmracing.com/nl/home/148159-t2m-t2mt4931bbu-pirate-shooter-brushless-bleu-3410569731791)                                         | The T2M Pirate Shooter Brushless is a 4WD RTR buggy coming with a 2.4 GHz radio system, a brushless motor set and a 2S 3200 mAh LMiPo battery. Blue version.      | piece | € 286,99   | 1      |
| [Raspberry Pi 4 Model B - 4GB](https://www.kiwi-electronics.com/en/raspberry-pi-4-model-b-4gb-4268?src=raspberrypi)                                         | Embedded computer with 4GB of RAM                                                                                                                                 | piece | € 79,90    | 1      |
| [Sandisk Extreme Pro SDHC/XC UHS-I (170MB/s) 128GB](https://tweakers.net/pricewatch/1300410/sandisk-extreme-pro-sdhc-xc-uhs-i-170mb-s-128gb/specificaties/) | SDXC, Class 10, UHS Class 3, UHS-I, Video Speed Class 30, 128GB, SD-card                                                                                          | piece | € 29,90    | 1      |
| [DFR0205](https://www.dfrobot.com/product-752.html)                                                                                                         | This Power Module is a small size 5A 350KHz 25V Buck DC to DC Converter. It can convert any DC voltage between 3.6V-25V to a selectable voltage from 3.3V to 25V. | piece | $ 8,50     | 1      |
| [PCA9685](https://www.adafruit.com/product/815)                                                                                                             | Adafruit 16-Channel 12-bit PWM/Servo Driver - I2C interface - PCA9685                                                                                             | piece | $ 14,95    | 1      |

#### NVIDIA Jetson Nano-based car

| Article                                                                                                                                                     | Description                                                                                                                                                       | Unit  | Price/unit | Amount |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | ---------- | ------ |
| [T2MT4931BBU](https://www.mcmracing.com/nl/home/148159-t2m-t2mt4931bbu-pirate-shooter-brushless-bleu-3410569731791)                                         | The T2M Pirate Shooter Brushless is a 4WD RTR buggy coming with a 2.4 GHz radio system, a brushless motor set and a 2S 3200 mAh LMiPo battery. Blue version.      | piece | € 286,99   | 1      |
| [NVIDIA Jetson Nano 2GB Developer Kit with Wi-Fi Development Kit](https://benl.rs-online.com/web/p/processor-development-tools/2049968)                     | Nvidia Jetson Nano 2GB Developer Kit with Wi-Fi                                                                                                                   | piece | € 79,03    | 1      |
| [Sandisk Extreme Pro SDHC/XC UHS-I (170MB/s) 128GB](https://tweakers.net/pricewatch/1300410/sandisk-extreme-pro-sdhc-xc-uhs-i-170mb-s-128gb/specificaties/) | SDXC, Class 10, UHS Class 3, UHS-I, Video Speed Class 30, 128GB, SD-card                                                                                          | piece | € 29,90    | 1      |
| [DFR0205](https://www.dfrobot.com/product-752.html)                                                                                                         | This Power Module is a small size 5A 350KHz 25V Buck DC to DC Converter. It can convert any DC voltage between 3.6V-25V to a selectable voltage from 3.3V to 25V. | piece | $ 8,50     | 1      |
| [PCA9685](https://www.adafruit.com/product/815)                                                                                                             | Adafruit 16-Channel 12-bit PWM/Servo Driver - I2C interface - PCA9685                                                                                             | piece | $ 14,95    | 1      |

## Software

### Making the car go

  1. connect the battery
  1. turn on the motor controller
  1. press the button on the buck converter "power module"
  1. setup the car
    make a hotspot with ssid ```Dino Wireless```  and password ```D1n0W1f1@```. the car will automatically connect to this network. Connect your laptop to the same network and then log in to the jetson nano on the car:
      - in terminal type  ```ssh jonas@jetson-nano.lan```
      - password: Dino1234
    then cd to ```/2223-DI-005-Race-To-The-Future/code/3DI/PirateShooter```

    To run the car without any recording run ```./driver.py```
    To run the car with recording run ```./recorder_standalone.py```

    
  
    recorder_client.py records the data from the car and sends it to the computer running recorder_server.py. This only works on linux.

  1. start the playstation controller

## Difficulties
