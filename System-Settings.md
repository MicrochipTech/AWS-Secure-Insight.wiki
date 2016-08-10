One of the first step is to configure the system settings: SSID, WIFI password, AWS IoT account credentials,...

![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/Execute-tip.png)

>Start the __Insight__ desktop Application on your computer.

When the application starts it would open a window like the one shown below. 

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Config.png)

>Populate the following fields:
- __AWS Thing Name__: This is the name you assign to your End Node "The Thing".
- __AWS End Point Address__: This will provide you're AWS Endpoint Address to the GUI. For example "us-west-2"
- __AWS Access Key ID__: Place here the access key provided when you created your AWS Account.
- __AWS Secret Access Key__: Place here your secret access key.
- __WiFi SSID__: Enter your access point SSID.
- __WiFi Password__: Enter your access point password.

>Press __Create New Thing__ Button. 

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Tip.png) 
>If you don't see the __Create New Thing__ Button, you will need to enlarge your window until you see it at the bottom

After you have setup your End Node "The Thing", the following window will appear

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning.png)

The __Secure Insight on Things__ menu that provide the following options 
- Microchip Insight on Things
  - About Insight on Things: Provides the License Information as well as the Application Version
  - Quit: Quit Application
- View
  - Thing Shadow: Provides control switches and report buttons that will interact with the AWS "Thing" once it's registered and connected to AWS IoT
  - Reload: It enables the capability of reloading the Insight on Things application.
  - Toggle DevTools: It will enable the developer window
>Open your __AWS Zero Touch Secure Provisioning Kit__ and assemble it as shown below.

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/AWS-Zero-Touch-Secure-Provisioning-Kit.png)

The __AWS Zero Touch Secure Development Kit__ comes with a USB dongle equipped with an ECC508 configured as a Root Certificate Authority (Red Label) and Signer USB dongle (Green Label). For more information about the use of a Root Certificate Authority and a Signer click [here](https://github.com/MicrochipTech/AWS-Secure-Insight/wiki/Setting%20up%20a%20Chain%20of%20Trust).


  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/Root.png)

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/Signer.png)

>Connect the Root and Signer USB dongle to your computer. 

>Connect the G55 setup to your computer using the __Target USB Connector__, like shown in the figure below.

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/g55-setup.png)

>On the __Secure Insight on Things__ GUI press __RE-SCAN CONNECTIONS__ button. A list of the connected devices should appear as shown in the image below. 

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning3.png)
 
>On the top menu go to __View__ and press __Toggle DevTools__. The Developer window will appear to the right. 

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning2.png)

>Select __Console__.

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning4.png)
  


- When the application starts it will look for a file name `.insight` in the Users home directory.
  - This file contains the information that the app will use to access and authenticate you with AWS IoT
  - If the `.insight` file is not found the application, it will take you to a screen to enter the credentials that you generated in the [Setting Up the AWS IoT Service for the Insight on Things Application](Setting Up the AWS IoT Service for the Insight on Things Application).
  - Press the `Create New Thing` button to save the credentials into that file.
  - Bellow is what the Insight on Things Desktop Application will start with if no credential are found.

    ![No credentials found](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/tree/master/documents/images)
- If the `.insight` file is found, and has correct credentials in it, the application will default to the data screen and show the current status of the shadow registers.

  ![Credentials found](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/tree/master/documents/images)
  - By using one of the demos listed in the [Introduction](Introduction) section you can change data on that device and see it on the Insight on Things Desktop Application
  - You can also control the demo by change the status of the LED on this application
- The credentials and the thing that the application is looking at can be changed at any time, by selecting `Thing -> Settings` from the application menu. This will take you to a screen that will load the current credentials and allow them to be updated.

  ![Update Credentials](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/tree/master/documents/images)
  - Update any credentials and press the `Update Credentials` button to save the new credentials into the `.insight` file.

---
### Troubleshooting
If you are having trouble connecting with AWS IoT and your thing, check to make sure that each of the issues bellow are resolved.

#### Connection Issue
- Check that you have a valid internet connection on your network/access point.
- Ensure that port 443 is open on your network/access point.
- Ensure that your AWS IoT service is setup properly.

#### Credential Issue
- The credentials are case sensitive.