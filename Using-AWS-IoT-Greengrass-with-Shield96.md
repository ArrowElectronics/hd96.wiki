 
# AWS IoT Greengrass Hardware Security Interface (HSI) with ATECC608A Trust Platform

To further help adding hardware secure key storage, Amazon Web Services (AWS) offers IoT Greengrass Hardware Security Integration as part of its IoT Greengrass Core software. It is an interface between AWS IoT Greengrass Core and a hardware secure module based on PKCS#11. The ATECC608A is used in this implementation as the hardware secure key storage to isolate private keys needed for the authentication between AWS IoT and AWS IoT Greengrass from the Linux-based system enabled with AWS IoT Greengrass. This microprocessor-agnostic solution adds true hardware secure key storage to any Linux-based IoT products. The ATEC608a is now listed in the [AWS Partner Device Catalog](https://nam04.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdevices.amazonaws.com%2Fdetail%2Fa3G0h0000077I8qEAE&data=02%7C01%7Cjpiwek%40arroweurope.com%7C1098f7c8e1b64d24a4fa08d783668c46%7C0beb0c359cbb4feb99e5589e415c7944%7C1%7C0%7C637122348781258736&sdata=Mk7uiqOHMKC0XOou4XcEjM5LgK3b7fAGTWbJgqQiuw4%3D&reserved=0) with qualification for AWS IoT Greengrass.

## Hardware Setup
Buy the [Shield96 Standard](https://www.arrow.com/en/products/hd96-standard/arrow-development-tools)

## Getting started and Yocto Linux Image
1. Download the image from Shield96 Github repo

     [Yocto Linux Image](https://github.com/ArrowElectronics/hd96/tree/master/hd96_standard/build)
     > Shield96 Warrior v06 Yocto Linux Image comes preconfigured for AWS Greengrass v1.10.0

2. follow the step-by-step instruction here

     [Shield96 Getting Started](https://github.com/ArrowElectronics/hd96/blob/master/hd96_standard/getting_started/4060011977_HelmsDeep96_QuickStartGuide_Druck.pdf)

## Getting Started with AWS IoT Greengrass® on ATSAMA5D2 documentation

Download [Link Getting Started Guide AWS IoT Greengrass on SAMA5D2](http://ww1.microchip.com/downloads/en/Appnotes/Getting-Started-with-AWS-Greengrass-on-SAMA5D2-Application-Note-DS00003170A.pdf)

Download [Link AWS IoT Greengrass v1.10.0 software](https://docs.aws.amazon.com/greengrass/latest/developerguide/what-is-gg.html#gg-core-download-tab)

     1. Download AWS IoT Greengrass v1.10.0 software and copy to HD96 board

     2. Here is a change that needs to be made for the "container mode" of AWS IoT Greengrass. 
        Also on the Shield96, change /tmp from a symbolic link to a normal directory using 
        the following commands:
 
        rm -rf /tmp
        mkdir /tmp
        chmod 1777 /tmp

     3. Add Greengrass User / Group on Shield96  

        adduser -S ggc_user
        addgroup -S ggc_group

     4. When you download your credentials in your AWS account, be sure and change
 
        "useSystemd" : "yes"
        to: 
        "useSystemd" : "no"
        
        Then you will see happy things from AWS:

## Microchip Trust Platform

Using [Microchip Trust Platform](https://www.arrow.com/en/research-and-events/videos/trust-platform-for-the-microchip-cryptoauthentication-family) supported by ARROW Electronics

The Trust Platform from Microchip is composed of a family of pre-provisioned, pre-configured, or fully customizable secure elements. Credentials are generated inside each secure element’s boundary by leveraging our Hardware Secure Modules (HSMs) that are installed in our factories.

The devices also come with hardware and software development tools to make prototyping easy and to fast track your development. Watch this video to learn about the Trust Platform’s three tiers of secure elements—Trust&GO, TrustFLEX and TrustCUSTOM—that can provide you with the options and flexibility you need to meet the requirements of your company’s security model.

