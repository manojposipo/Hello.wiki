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
      `Linux_PC:~$ scp root@<AI_ML_IPAddr>:`

   **Note**: The <AI_ML_IPAddr> required in the command line, is as shown next to “inet addr” in the screen above. Please note Username (root) Password 
   root) and IP
1. **For Windows Host PC**
   1. File sharing between Windows Host PC and AI_ML board can be performed using **Winscp** tool.<br>
      **Note**: The Winscp tool can be downloaded from the link: [https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)
   1. Double-click on Winscp icon to start the application.
   1. Please enter board’s IP address (“inet addr” notated in yellow above), Username (root) and Password (root-optional) and press “Login” to connect 
      with the AI_ML Board.<br>
      ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Login-Winscp.png)
   1. Once user is connected to board, the files can be transferred using drag-and-drop feature from left to right pane. The left pane should point to 
      the right location where the files are stored.<br>
      ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-File%20transfer%20panes-Winscp.png)

### CA Registration on SSK Cloud Connect

Open the SSK Cloud connect tool using the newly created URL and login credentials for the SSK Cloud Connect EC2 instance, as outlined in section [AWS Account creation and Arrow Cloud Connect tool configuration;]()

1. Login to the SSK Cloud Connect.<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Login-SSK%20Cloud.png)
1. Register Intermediate ROOTCA with AWS Account
   1. User will need AWS Account registration code. To do so, collect from the SSK Cloud Connect >> Option >> Settings >> Registration code.<br>
      ![](User will need AWS Account registration code. To do so, collect from the SSK Cloud Connect >> Option >> Settings >> Registration code.)
   1. Run the Generate_Verification_Cert.sh script.<br>
      `root@imx8qxpaiml:~# ./SSK_AWS_Demo/Generate_Verification_Cert.sh`
   1. Script will ask for registration code, please copy the registration code from SSK cloud connect and paste, as shown below:<br>
      ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Generate_verification-script.png)
   1. Copy “/greengrass/certs/rootCA.pem” and “/greengrass/certs/verificationCert.crt” from AI_ML board to Linux PC or use winscp for Windows Host 
      mentioned in section [Wi-Fi Setup on the AI_ML Board]()
     
      **Linux:**<br>
      `root@imx8qxpaiml:# scp /greengrass/certs/rootCA.pem <Linux_PC_usename>@<Linux_PC_IP_Addr>:/PATH`<br>
      `root@imx8qxpaiml:# scp /greengrass/certs/verificationCert.crt <Linux_PC_usename>@<Linux_PC_IP_Addr>:/PATH`<br>

      **Windows:**<br>
      Use the “WINSCP” tool to copy the files from AIML boards to Windows host PC.
    1.Upload the CA certificate (rootCA.pem) and verification certificate (verificationCert.crt), SSK cloud connect >> Certificate >> Register CA on SSK 
      Cloud Connect. This will get the notification “CA Certificate registered successfully”.
      
      **Note**: This step may produce an “error” but will continue to function properly, if the board CA certificate was previously uploaded and 
      registered.<br>
      ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Certificates-register-SSK%20cloud.png)
      > Note: Please save CA Certificate Number in the Notepad, this will be needed for the next steps
1. Add OPTIGA™ TPM 2.0 Generated Device Certificate to Registered CA
   1. Copy the content of Gateway device certificate using below command<br>
      `root@imx8qxpaiml:~# cat /greengrass/certs/aws_device_cert.pem`<br>
      `* "-----BEGIN CERTIFICATE-----\n"\`<br>
      `"...base64 data...\n"\`<br>
      `"-----END CERTIFICATE-----\n"`<br>
      And upload this certificate on SSK Cloud Connect >> Certificate >> Add Certificate >> Select CA certificate (Saved CA number) >> “paste certificate 
      here” >> press, “Register”
      
      ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Device%20Certificate-SSK%20cloud.png)
      > Note: Please save (newly generated see the Creation date) Device Certificate Number in the Notepad. This will be needed to attach the certificate 
        to group.

## Demo Setup
### AWS Traffic Light Demo configuration and setup

1. Collect the Gateway MAC Address using below command on AI_ML Board using minicom console on Linux PC or putty in case of Windows Host.<br>
   `root@imx8qxpaiml:~# ifconfig wlan0 | grep -i HWaddr`<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Gateway%20MAC%20address-Minicom.png)
1. Open the IMX_8X-SSK demo page. Go to SSK Cloud Connect >> Demo >> IMX_8X-SSK
1. Press on “Setup” button.<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/SSK%20Demo-iMX8X.png)
1. Enter the MAC address and select Device Certificate (Saved certificate as defined in Section [CA Registration on SSK Cloud Connect]().
1. Press Click “Setup” button <br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Setup-STM32MP1-SSK.png)
1. Please see the dialog window as shown below, and download the AIML-setup.zip file as shown below:<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Setup-iMX%208X-SSK.png)
   - **Unzip within Linux**<br>
     `Linux_PC:~$ unzip AIML-setup.zip`
   - **Unzip within Windows**<br>
     Use Winzip or another favorite tool
1. You will need to check the OPTIGA™ TPM 2.0 silicon soldered in your kit, using the command below. This information is required in the next step.
   `root@imx8qxpaiml:~# p11tool --list-token-urls`<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Optiga-solder-check.png)
   
   **Note**: Difference in the silicon part number prefix mentioned above;
   - SLB (Commercial Temp grade)
   - SLM (Industrial Temp grade)
1. dit the config.json file with the appropriate silicon that was provided in step #7. This file will be found in the directory you recently created when 
   unzipping the AIML-setup.zip;<br>
   _/IoT Greengrass/config/config.json _

   **Note**: The user can use the following methods to edit the file;
   
   1. From the Windows command prompt, type; notepad config.json and make the change show below.
   1. The “vi” command is referenced and used below, but you can use any Editor to perform the same function.
   ```
     root@imx8qxpaiml:~# vi /greengrass/config/config.json     
     "principals" : {
       "IoTCertificate" : {
       "privateKeyPath" : "pkcs11:model=SLB9670;manufacturer=Infineon;token=greengrass;object=greenkey;type=private;pin-valu,
       "certificatePath" : "file:///greengrass/certs/aws_device_cert.pem"
         }
      },
    ```
1. Zip file contains the GG_Trafic_Light_AI and GG_Switch_AI certificates and key, user needs to copy all the files to AI_ML board as mentioned below 
   using commands or use winscp for Windows Host mentioned in section [Wi-Fi Setup on the AI_ML Board]():

   **Linux**:

   ```
   Linux_PC:~$ scp GG_TrafficLight_AI/* root@:/home/root/SSK_AWS_Demo/  
   Linux_PC:~$ scp GG_Switch_AI/*   root@< AI_ML_IPAddr>:/home/root/SSK_AWS_Demo/  
   Linux_PC:~$ scp Demo.config   root@< AI_ML_IPAddr>:/home/root/SSK_AWS_Demo/  
   Linux_PC:~$ scp config.json   root@< AI_ML_IPAddr>:/greengrass/config/   
   ```
   **Windows**:
   1. Use the “WINSCP” tool to copy ONLY the files contained in the directory (not the entire directory) from the GG_TrafficLight and GG_Switch 
      directories on the Windows host PC to AI_ML Board directory here; SSK_AWS_Demo.
   1. Use the “WINSCP” tool to copy the files; Demo.config and config.json to the SSE_AWS_Demo directory on the AI_ML board.
### Deploying Greengrass Group

1. Run the Greengrass demo on AI_ML board using below command, before deployment process<br>
   `root@imx8qxpaiml:~#./greengrass/ggc/core/greengrassd start`<br>

1. Go to SSK Cloud Connect >> Group >> Gateway_Aiml >> Deployments ,choose Deploy Option Provided<br>
   
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Deploy-gateway-AIML.png)

1. After successful deployment of AWS IoT Greengrass, user will get an updated status of deployment process as shown below.
   `Doubt -` **Note**: You may need to refresh your page to see the changes. <br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-AWS%20IoT%20Greengrass-Deployment_status.png)
   
   Setup completed on SSK Cloud Connect for AWS Traffic Light Demo

### Run AWS Traffic Light Demo

This demo shows how a AWS IoT Greengrass enabled device can interact with AWS IoT device shadows in an AWS IoT Greengrass group **[Gateway_Aiml]**. A Greengrass shadow is a JSON document that is used to store current or desired state information for devices.

In this demo, one can observe how one AWS IoT Greengrass device **[GG_Switch_AI]** can modify the state of another AWS IoT Greengrass device **[GG_TrafficLight_AI]** and how these states can be synced to the **AWS Cloud**:

<p align="center"><img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/AWS%20Traffic%20Light%20Demo-BD.png"><p>

1. Run the Demo script on the AI_ML Board,<br>
   ```
    root@imx8qxpaiml:~#cd SSK_AWS_Demo<br>
    root@imx8qxpaiml:~#./Gateway_Demo_aiml.sh Demo.config <br>
   ```
   **Note**: When prompted for (y/n), type “y”<br>
   ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/i.MX%208X-Traffic%20light%20Demo%20script.png)

### Demo Result
#### SSK Cloud Connect >> Demo >> IMX_8X-SSK

- On SSK Cloud Connect dashboard, Traffic Light indication changed from Green to Yellow to Red according to Traffic switch condition.
- On the right Side, shadow of the traffic light signal displayed the same color as indicated on Amazon cloud. AI_ML board sends the traffic signals to 
  the cloud securely, using the hardware security chip - OPTIGA™ TPM 2.0.
- Device Details – AI_ML board sends the current firmware version, Greengrass version, EUI64 ID to AWS cloud and displays the same on the Dashboard.
- Background Logs – Displays the secure boot, UBoot, Kernel and OPTIGA™ TPM 2.0 messages on dashboard and are continuously scrolled.<br>
  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Demo-STM32MP1-SSK_result.png)
- On AI_ML board, User can see the Traffic light indication logs, as shown below:<br>
  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Traffic%20light%20Indications-i.MX%208X.png)
- If a user wants to reset the Setup<br>
  Please follow **SSK Cloud Connect >> Demo >> IMX_8X-SSK >> Press “Reset” button**
- Kill the demo process (or by pressing “CRTL + C”) and reboot the AI_ML board, using below command.<br>
  `root@imx8qxpaiml:~# reboot -f`<br>
  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Demo-iMX%208X-SSK_reset.png)

### Demo Inference

Security Stater kit with I.MX 8X and OPTIGA™ TPM 2.0 demo covers the below listed functionalities:

1. **AWS Provisioning** – Secure AWS Device Provisioning using OPTIGA™ TPM 2.0 chip to securely store the Gateway Device Certificate and Keys.
1. **AWS Authentication** – Secure OPTIGA™ TPM 2.0 chip stores the Gateway Device Certificate, which is authenticated with AWS Intermediate ROOTCA.
1. **Secure Communication** – Using OPTIGA™ TPM 2.0 to store the session credentials, secure communication between AWS and the AI_ML board is achieved.
1. **AWS IoT Greengrass** – Enabled AWS Greengrass features on the AI_ML gateway for device Shadow Service.
1. **Secure Boot** – Enabled secure boot features on AI_ML Gateway Board.
1. **Measure boot** – Using OPTIGA™ TPM 2.0, Gateway is verifying the boot sequence.

**Note**: For more details about all above functionalities, please refer the following documents, located here; https://www.arrow.com/en/products/imx-8x-ssk/arrow-development-tools

- Developer_Guide_iMX8X_SSK.docx
- Security Starter Kit Cloud Connect Installation & Setup Guide.docx
- Security Starter Kit Cloud Connect Users Guide.docx

### [Return to Top](#Introduction)

### [Return to the Parent page]()
