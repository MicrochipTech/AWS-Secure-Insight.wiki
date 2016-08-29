###AWS Zero Touch Secure Provisioning Kit FW Upgrade

- To Upgrade you kit's FW please follow the next steps

>Connect your UBS cable to the __EDBG USB__ Connector on your ATSAMG55 board

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Atmel_Studio_0.jpeg)


>Download the latest FW for your kit [here](https://github.com/MicrochipTech/AWS-Secure-Insight/tree/master/sw/FW/aws_kit_demo)

>For the next process you will need to download and install Atmel Studio 7 (Build 790 or higher) [here](http://www.atmel.com/tools/atmelstudio.aspx)

>Web Installer (Recommended)

> Install

- Open Atmel Studio

>Go to Tool menu and open Extensions and Updates

>The Extensions and Updates window will pop-up

>Go to “Available Downloads” Tab

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Atmel_Studio_1.png)

>Download the latest Atmel Software Framework

>Restart Atmel Studio 7

- Updating EDBG FW for ATSAMG55 Xplained Pro (If Required)

>In the “Tools” menu of Atmel Studio 7 select “Device Programming”

>As shown bellow, under “Tool” Select the XPRO-EDBG ATMLxxxxx for G55.

>ATSAMDG55J19 should appear under “Device”

>Interface” should be “EDBG

>Then Click Apply

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Atmel_Studio_2.png)

>If the EDBG Firmware in SAMD21 needs to be updated the bellow window will appear.

>Press “Upgrade”

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Atmel_Studio_3.png)

>This will upgrade your EDBG FW

- Updating your kit's FW

>Close you __Device Programming__ window

>Compile your project

>Open your __Device Programming__

>Go to __Memories__

>In the __Memories__ pane, under __Flash__ go to the directory where you have your .hex file. (This would the the __Debig__ folder)

>Press __Program__ Button

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Atmel_Studio_4.png)

>Your FW has been updated

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Atmel_Studio_5.png)









