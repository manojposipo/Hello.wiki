# Quick Start of Security Starter Kit with Giant Gecko 11, Xbee3 and OPTIGA™ Trust M

## Introduction

This page will showcase FreeRTOS & MQTT demo running on the Silicon <br> <img src="https://raw.githubusercontent.com/ArrowElectronics/Security-Starter-Kits/main/images/Part%20Number%20GG11-LTE-M-SSK1.png" width="300" align="right"> Labs Giant Gecko Starter Kit, LTE-M Expansion Kit and the Infineon<br> OPTIGA™ Trust M (shield2go) for secure communication between the End <br> Node and Cloud. This demo also shows the integration of AWS IoT Core <br> for provisioning, authentication, and secure communication over LTE-M connectivity.

## Prerequisite

Below are the list of Hardware to enable the demonstration of the FreeRTOS running on the Giant Gecko 11 Starter Kit, LTE-M Expansion Kit and OPTIGA™ Trust M security:

- Security Starter Kit Setup will require following
  - Silicon Labs Giant Gecko 11 Starter Kit (SLEXP8021A)
  - Silicon Labs LTE-M Expansion Kit (SLSTK3701A)
  - Cellular SIM card (Hologram SIM – not shown)
  - LTE Antenna (not shown)
  - Infineon Shield2Go Cloud Security OPTIGA™ Trust M
  - Custom cable to connect OPTIGA™ Trust M board with the Giant Gecko 11 Starter Kit
  - Micro USB cable (required for power and communication with the Host PC
- HOST PC - Linux or Windows system

<p align="center"><img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/GG11-LTE_Hw_Architecture.png"></p>

<p align="center"><strong>Figure: Hardware Architecture</strong></p>

# Installation Steps
## Hardware setup

The Security Starter Kit with GG11, XBee3 and OPTIGA™ Trust M has been shipped pre-configured and assembled for proper operation. If this is not a new kit right out of the box, please refer to the [Developer_Guide_GG11-LTE-M-SSK.docx]() Section 2 for the proper hardware, software and SIM card configuration.<br>
[https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools](https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools)

Connect the Mini USB (Power Cable) cable from the Giant Gecko 11 Starter Kit to PC as shown for power & the Micro USB cable (Debug Cable) for serial console as shown below:

<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/GG11-LTE_Hw_Setup.png.jpg" width="500" align="center">
<p align="center"><strong>Figure: Hardware setup</strong></p>

### Software Setup

#### Setup Serial console on your PC

##### For Linux

1. Ensure **Minicom** is installed in Linux PC.
1. Use Minicom for the Linux PC.
1. Open minicom serial setup window using below command.<br>
   `Linux_PC:~$ sudo minicom -s`
1. Set baud rate and other setting as per below.
   1. Baud rate = 115200
   1. Data = 8 bits
   1. Parity = none
   1. Stop = 1 bit
   1. Flow control = none
   1. Serial device /**dev/ttyACM0**
   1. **save the setup as dfl**

##### For Windows:

1. **Use Putty for the windows PC.**
1. Open the Host PC Device Manager and make note of the COM port assigned to the USB connection as shown below.<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/STM32WB55-COM%20Port.png)
1. Launch Putty application, select the connection type: Serial, set the COM Port: COM13 (or PC assigned COM port) and Speed: 115200 as shown below and 
   click on “Open” button.<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/STM32WB55-Putty%20application.png)

### Power ON the GG11-LTE-M-SSK Board

Assuming that the Hardware is setup correctly and the SIM card is inserted in the slot, Power ON the board. The serial console will start showing logs as seen below.

![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/GG11-LTE_logs.png)

**Important:** Please make note of the UID highlighted in red above. This will be required when configuring the Security Starter Kit Cloud Connect Tool outlined in section [AWS Account creation and Arrow Cloud Connect tool configuration]().

### Activate the included SIM card

The included Hologram SIM card must be activated before it can be used with the DIGI® XBee3® LTE-M cellular module. This can be done by following these instructions:

1. In the browser, navigate to [https://hologram.io/](https://hologram.io/) and create a new account.
1. Once the account has been activated, navigate to [https://dashboard.hologram.io/activate](https://dashboard.hologram.io/activate) and follow the 
   instructions to complete the activation of your SIM card.<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Hologram-activate%20SIM.png)
1. After activation, the SIM card shows in list as shown below.
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Hologram-%20SIM%20card%20in%20list.png)

[Note: The activation process will ask you to configure the SIM's APN to "hologram" with username and password empty. This will be done automatically through the demo on the EFM32GG11 STK.]

### AWS Account creation and Arrow Cloud Connect tool configuration

The items mentioned below are specific to enabling AWS Cloud Services with the Security Starter Kit and only need to be completed once. The output from these configuration steps can be reused to connect other Security Starter Kits to AWS Cloud Services. These steps must be completed prior to running the included demo.

1. It is presumed that the user has an AWS Management Console account needed to complete the steps listed below. Otherwise, you will need to create an 
   account; [https://aws.amazon.com/console/](https://aws.amazon.com/console/)
1. Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web- 
   scale cloud computing easier for developers.
   
   The user will need to configure a unique EC2 instance, which will provide a unique URL and login credentials (tied to your AWS account for the Arrow 
   Cloud Connect Tool).

   The EC2 configuration instructions are outlined in the **Security Starter Kit Cloud Connect Installation & Setup Guide.docx**; 
   [https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools](https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools)

## DEMO SETUP

### AWS FreeRTOS MQTT Demo configuration

Note: It is presumed that user has successfully created their own AWS account and completed the creation of an AWS EC2 instance for the Cloud Connect Tool, as outlined in Section [AWS Account creation and Arrow Cloud Connect tool configuration.]()

- Enter the URL that was created during the configuration of the AWS EC2 instance, which is outlined in the SSK Cloud Connect Installation & Setup Guide.
- Login to the SSK Cloud Connect tool with your AWS Active Credentials, which were created when configuring your AWS EC2 instance.

![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Login-SSK%20Cloud.png)

1. Configure Endpoint URL into device and Collect device certificate
   - Copy Endpoint URL from SSK Cloud Connect >> settings <br>
     ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Copy_Endpoint_URL.png)
   - Press and hold the BTN0 button, while pressing the Reset on the SLSTK3701A board, then release.
   - After “Resetting” the SLSTK3701A kit. It will ask to enter endpoint URL on Serial console screen as below.<br>
     ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/GG11-LTE-Enter-Endpoint-URL_Serial%20console.png)
   - Display the device certificate stored in OPTIGA™ Trust M, copy from serial console.<br>
     ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/GG11-LTE-display-device-certificate.png)
2. **GG11-LTE-M-SSK Quick Demo Setup**
   - Go to SSK Cloud Connect.
   - Open the GG11-LTE-M-SSK demo page. Go to SSK Cloud Connect >> Demo>> GG11-LTE-M-SSK.
     ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/SSK%20Demo-GG11-LTE.png)
   - Click on “Setup” button.
   - Enter UID Number and paste collected device certificate then click on “setup” button.
     ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Setup-GG11-LTE-M-SSK.png)
     
     Successfully completed setup and it shows the message as below.

     ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Setup-GG11-LTE-M-SSK-success.png)

### SSK GG11-LTE-M-SSK- MQTT Demo

This Demo shows how AWS FreeRTOS based LTE-M device can securely communicate with AWS Cloud.

- On SSK Cloud Connect, one can check the demo by configuring as shown below **SSK Cloud Connect >> Demo >> GG11-LTE-M-SSK**.
  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Check-GG11-LTEM-SSK-demo.png)
  - MQTT Message will display on the screen i.e. LTE-M MQTT Message Count 2
    ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/GG11-LTE-MQTT-message.png)
  - On SSK Cloud Connect dashboard, MQTT Messages are received to AWS Cloud securely using hardware security chip - OPTIGA™ Trust M.
  - Background Logs – Displays the Secure bootloader, Xbee3 Info and OPTIGA™ Trust M message on dashboard as a continuous scroller.

- If a user wants to reset the Setup
  - Please follow **SSK Cloud Connect >> Demo >> GG11-LTE-M-SSK >> Press “Reset” button**
  - **Reboot the GG11-LTE-M board by pressing the “Reset” Button**.<br>
    ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Demo-GG11-LTE-M-SSK_reset.png)

## Demo Inference

The Security Stater kit with GG11-LTE-M-SSKand OPTIGA™ Trust M Demo covers the below listed functionalities:

1.**AWS Device Provisioning** – AWS Device Provisioning using OPTIGA™ Trust M chip Pre-Provision certificate to register/install device into the AWS 
  cloud.
1. **AWS Authentication** - OPTIGA™ Trust M chip Pre-Provision certificate authenticated by AWS.
1. **Secure Communication** – Using OPTIGA™ Trust M securely communicated between AWS and GG11-LTE-M-SSKby storing the session credentials.
1. **AWS FreeRTOS – Used the AWS FreeRTOS for the Application development, includes securely connecting your small, low-power devices to AWS cloud 
  services like [AWS IoT Core]().
1. **Secure Boot** – Enabled secure bootloader features on GG11-LTE-M-SSK Board.

Note: For more details about all above functionalities, please refer the following documents, located here;<br>
[https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools](https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools)

- Developer_Guide_GG11-LTE-M-SSK.docx
- Security Starter Kit Cloud Connect Installation & Setup Guide.docx
- Security Starter Kit Cloud Connect Users Guide.docx
### [Return to Top](#Introduction)

### [Return to the Parent page](https://github.com/manojposipo/Hello/wiki)








