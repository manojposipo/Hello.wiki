# Gateways/Edge Compute Solution with Infineon OPTIGA™ Trusted Platform Module (TPM) 2.0

These kits use OPTIGA™ TPM 2.0 with AWS services to develop a gateway or edge compute solution enabled with a hardware layer security. They include a Tresor Mezzanine board with the OPTIGA™ TPM 2.0 and the Arrow 96Boards SBCs based on ST Micro STM32MP1 or NXP i.MX 8X processors.

### Tresor Mezzanine OPTIGA™ TPM 2.0

The Tresor Mezzanine Board adds advanced security features to the 96Boards SBCs. It includes the OPTIGA™ SLB9670x TPM 2.0 that supports the following features:

- Compliant to TPM Main Specification, Family "2.0" <img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/tresor%20mezzanine%20optiga%20tpm.png" width="250" align="right">
- Hardware and firmware are validated according to FIPS 140-2 Level 2
- Random Number Generator (RNG) according to NIST SP800-90A
- Full personalization with Endorsement Key (EK) and EK certificate
- 24 PCRs (SHA-1 or SHA-256)
- SPI interface


<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/GatewayEdge%20Compute%20Solutions.png">


#### [Security Starter Kit with ST Micro STM32MP1 and Infineon OPTIGA™ TPM 2.0]()

STM32MP1 microprocessor includes dual Arm® Cortex® A7 and Cortex® M4 cores and supports the Arm TrustZone® peripherals and active tamper security features.


#### [Security Starter Kit with NXP i.MX 8X and Infineon OPTIGA™ TPM 2.0](www.youtube.com)

The NXP i.MX 8X processor has a quad-core 64-bit Arm® Cortex® A35, dedicated GPU, and VPU. Advanced security features supported by the application processor include AHAB secure and encrypted boot, random number generator, and RSA up to 4096.

<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/Avenger96.png" width="250">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/raw/main/images/ai_ml.png" width="350">

### Security Features Incorporated in the Gateway/Edge Compute Kits

| **Security Feature** | **Implemented Description** |
| -----: | :----- |
| Unique device identity | EUI64 is used for unique device identifier. Stored in the OPTIGA™ TPM 2.0 |
| Secure boot | Software based secure boot feature performed in OPTIGA™ TPM 2.0 |
| Secure OTA updates | Implemented software-based capability for OTA updates implemented in OPTIGA™ TPM 2.0 |
| Secure data (encryption) | Data encrypted and decrypted using the OPTIGA™ TPM 2.0 |
| Device authentication | Device authentication feature enabled in the OPTIGA™ TPM2.0 |
| Device management (allow/deny) | Performed in the AWS cloud |
| X.509 certificate support | A digital certificate to verify that a public key belongs to the hostname/domain, organization, or individual contained within the certificate. |
| Isolation of secure firmware from non-secure application | Stored in OPTIGA™ TPM 2.0 |
| Isolation of credentials (keys) in a tamper-resistant element	| Stored in OPTIGA™ TPM 2.0 |
| Secure supply chain | Register RootCA in AWS and using RootCA creating the device certificate. Intermediate CA not used. Private key and device certificate are stored in the OPTIGA™ TPM 2.0 |

### [Return to the Parent page]()

## Next steps

- [Kit with STM32MP1]()
- [Kit with i.MX 8X]()