 
# AWS IoT Greengrass Hardware Security Interface (HSI)

* For the preprovisioned ATECC608A Trust&Go Secure Element
* Setup the HelmsDeep96 for Greengrass - follow the Microchip Application Note AN3170 AWS tutorials for ATSAMA5D2 MPU family.

## Hardware Setup
Buy the [HelmsDeep96 Standard](https://www.arrow.com/en/products/hd96-standard/arrow-development-tools)

## Getting started and Yocto Linux Image
1. Download the image from HD96 Github repo

     [Yocto Linux Image](https://github.com/ArrowElectronics/hd96/tree/master/hd96_standard/build)
     > HelmsDeep96 Warrior v05 Yocto Linux Image comes preconfigured for AWS Greengrass v1.9.4

2. follow the step-by-step instruction here

     [HelmsDeep96 Getting Started](https://github.com/ArrowElectronics/hd96/blob/master/hd96_standard/getting_started/4060011977_HelmsDeep96_QuickStartGuide_Druck.pdf)

## Getting Started with AWS Greengrass® on SAMA5D2 documentation

[Link](http://ww1.microchip.com/downloads/en/Appnotes/Getting-Started-with-AWS-Greengrass-on-SAMA5D2-Application-Note-DS00003170A.pdf)

## Microchip Trust Platform

Using [Microchip Trust Platform](https://www.arrow.com/en/research-and-events/videos/trust-platform-for-the-microchip-cryptoauthentication-family) supported by ARROW Electronics

The Trust Platform from Microchip is composed of a family of pre-provisioned, pre-configured, or fully customizable secure elements. Credentials are generated inside each secure element’s boundary by leveraging our Hardware Secure Modules (HSMs) that are installed in our factories.

The devices also come with hardware and software development tools to make prototyping easy and to fast track your development. Watch this video to learn about the Trust Platform’s three tiers of secure elements—Trust&GO, TrustFLEX and TrustCUSTOM—that can provide you with the options and flexibility you need to meet the requirements of your company’s security model.

