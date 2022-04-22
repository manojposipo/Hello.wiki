# Quick Start of Security Starter Kit with i.MX 8X and OPTIGA™ TPM 2.0

## Introduction

This page will provide an example and showcase the functionality of AWS<br> <img src="https://raw.githubusercontent.com/ArrowElectronics/Security-Starter-Kits/main/images/AI_ML_Frontview.png" align="right" width="400">
IoT Greengrass on the Arrow 96boards I.IMX8X_AI_ML Board using<br>
OPTIGA™ TPM 2.0 (Infineon SLB9670 or SLM9670). This demo also exhibits<br>
provisioning, authentication and secure communication features between<br>
the gateway/edge compute solution and the Cloud.

## Prerequisite

Below are the list of Hardware and software needed to enable the demonstration of the AWS IoT Greengrass and OPTIGA™ TPM 2.0 security,

- Security Starter Kit Setup will require following
  - Arrow 96boards I.IMX8X_AI_ML SBC
  - Arrow 96boards Tresor Mezzanine card (with the OPTIGA™ TPM 2.0 installed)
  - SDcard – 16GB
  - MicroUSB debug cable
  - Power Supply;
    - [MEANWELL GST60A12-P1J]()
    - [5.5/2.1mm to 4.75/1.7mm cable DC plug converter]()
- Linux PC with Minicom OR Windows PC with Putty and winscp
- Internet connectivity (Wi-Fi/Ethernet) of Board and Host PC should be on same Network.

## Scope of Detailed Design

Integration of AWS IoT Greengrass with OPTIGA™ TPM 2.0 to provide hardware-based endpoint device security. This integration ensures the use of private key to establish device identity, which is securely stored in tamper-proof hardware devices, which prevents the device from being compromised, impersonated and other malicious activities.<br>

![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-setup%20schematic.png)
<p align="center"><strong>Figure: Setup Schematic</strong><p/>

# Installation Steps
## Hardware setup - Security Starter Kit with i.MX 8X and OPTIGA™ TPM 2.0

The i.MX 8X-SSK is shipped from the factory, pre-configured with the SD Card installed. If this is not a new board out of the box, please confirm the proper hardware setup in the Developer_Guide_IMX 8X SSK.docx Section 3.1 for the Hardware Setup details.<br>
[https://www.arrow.com/en/products/imx-8x-ssk/arrow-development-tools](https://www.arrow.com/en/products/imx-8x-ssk/arrow-development-tools)

- Connect the power supply and MicroUSB cable to HOST PC as shown below:
  <p align="center"><img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-%20Hw%20Setup.png"></p>
  <p align="center"><strong>Figure: Hardware Setup</strong><p/>

## Software setup – Security Starter Kit with i.MX 8X and OPTIGA™ TPM 2.0
### AWS Account creation and Arrow Cloud Connect tool configuration

The items mentioned below are specific to enabling AWS Cloud Services with the Security Starter Kit and only need to be completed once. The output from these configuration steps can be reused to connect other Security Starter Kits to AWS Cloud Services. **These steps must be completed prior to running the included demo**.

1. It is presumed that the user has an AWS Management Console account needed to complete the steps listed below. Otherwise, you will need to create an account; [https://aws.amazon.com/console/](https://aws.amazon.com/console/)
1. Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web- 
   scale cloud computing easier for developers.

   The user will need to configure a unique EC2 instance, which will provide a unique URL and login credentials (tied to your AWS account for the Arrow 
   Cloud Connect Tool).
   
   The EC2 configuration instructions are outlined in the **Security Starter Kit Cloud Connect Installation & Setup Guide.docx**; 
   [https://www.arrow.com/en/products/imx-8x-ssk/arrow-development-tools](https://www.arrow.com/en/products/imx-8x-ssk/arrow-development-tools)
### Software Setup on Linux Host PC (For Linux Users)

1. Install console application **Minicom** on Linux PC
1. On Linux PC, open Minicom in the Linux PC. (For debugging purpose)<br>
   `Linux_PC:~$ sudo minicom -s`
1. Set baud rate and other setting as per below
   1. Baud rate 115200
   1. Parity none
   1. Hardware flow control/software flow control none
   1. Serial device /dev/ttyUSB0
   1. **save the setup as dfl**
1. After the AI_ML board boots up, it will display below login console on minicom terminal on Linux PC.
1. Username for board is “root” without any password (if asked for)<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Login%20Console-Minicom-Linux.png)

### Software Setup on Windows Host PC (For Windows Users)

1. Install console application Putty on Windows Host PC
1. Open the Host PC Device Manager and make note of the COM Port assigned for the USB connection, as shown below<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-COM%20Port-USB%20Connection.png)
1. Open Putty application and set the parameters as shown below.
   
   **Note**: Set the COM port using the one assigned by the Device Manager in step #2.

   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Putty%20application.png)
### Wi-Fi Setup on the AI_ML Board
1. To connect with Wi-Fi access point, execute the below command from minicom terminal (Linux Host) or Putty (Windows Host) console application.
   1. Once the terminal window open’s, if you don’t see a command line, then hit enter.<br>
      `root@imx8qxpaiml:~#./SSK_Suit_Configuration/wifi_aiml.sh`

      **Note**: Enter Wi-Fi SSID and Password in the minicom or Putty (Windows Host) console.
   
      ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Wi-Fi%20SSID-Minicom%20console.png)
2. Verify the IP address using below command to ensure that the Linux PC and AI_ML board are in the same network. This is needed in next steps for 
   copying the data.<br>
   `root@imx8qxpaiml:~# ifconfig wlan0`
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-IP%20Address-Minicom%20console.png)

### File Sharing Setup between Host PC and AI_ML Board

1. **For Linux Host PC**
   1. File sharing between Linux Host PC and AI_ML board can be performed using Secure Shell Transfer Protocol i.e. SCP shown in below example.<br>
      

