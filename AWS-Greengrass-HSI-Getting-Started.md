 
# AWS IoT Greengrass Hardware Security Interface (HSI) with ATECC608A Trust Platform

To further help adding hardware secure key storage, Amazon Web Service (AWS) offers IoT Greengrass Hardware Security Integration as part of its IoT Greengrass Core software. It is an interface between the IoT Greengrass Core and a hardware secure module based on PKCS#11. The ATECC608A is used in this implementation as the hardware secure key storage to isolate private keys needed for the authentication between AWS IoT and AWS IoT Greengrass from the Linux-based system enabled with IoT Greengrass. This microprocessor-agnostic solution adds true hardware secure key storage to any Linux-based IoT products. The ATEC608a is now part of the AWS Device Qualification Program supporting AWS IoT Greengrass.

## Hardware Setup
Buy the [HelmsDeep96 Standard](https://www.arrow.com/en/products/hd96-standard/arrow-development-tools)

## Getting started and Yocto Linux Image
1. Download the image from HD96 Github repo

     [Yocto Linux Image](https://github.com/ArrowElectronics/hd96/tree/master/hd96_standard/build)
     > HelmsDeep96 Warrior v05 Yocto Linux Image comes preconfigured for AWS Greengrass v1.9.4

2. follow the step-by-step instruction here

     [HelmsDeep96 Getting Started](https://github.com/ArrowElectronics/hd96/blob/master/hd96_standard/getting_started/4060011977_HelmsDeep96_QuickStartGuide_Druck.pdf)

## Getting Started with AWS Greengrass® on ATSAMA5D2 documentation

[Link](http://ww1.microchip.com/downloads/en/Appnotes/Getting-Started-with-AWS-Greengrass-on-SAMA5D2-Application-Note-DS00003170A.pdf)

## Microchip Trust Platform

Using [Microchip Trust Platform](https://www.arrow.com/en/research-and-events/videos/trust-platform-for-the-microchip-cryptoauthentication-family) supported by ARROW Electronics

The Trust Platform from Microchip is composed of a family of pre-provisioned, pre-configured, or fully customizable secure elements. Credentials are generated inside each secure element’s boundary by leveraging our Hardware Secure Modules (HSMs) that are installed in our factories.

The devices also come with hardware and software development tools to make prototyping easy and to fast track your development. Watch this video to learn about the Trust Platform’s three tiers of secure elements—Trust&GO, TrustFLEX and TrustCUSTOM—that can provide you with the options and flexibility you need to meet the requirements of your company’s security model.

