The development kit is equipped with a pre-configured ECC508A device which assists the end node microcontroller in establishing a secure session with AWS IoT (TLS session).
The ECC508A is a CryptoAuthentication(tm) device which provides to the system
- Keys and certificates stored securely
- Hardware cryptographic accelerators
- Tamper protections and hardware security mechanisms

In essence, it is "anchoring" a trustable identity to the end node. This very identity is verified by AWS IoT upon each connection.

The provisioning steps of the ECC508A - i.e. generating keys and programming the associated certificates - typically take place during the last manufacturing steps before leaving Microchip factory. Each device contains the necessary certificate uniquely related to the customer.

In the context of the development kit, the ECC508A are pre-configured for AWS IoT operations, but customer specific certificates are unknown to Microchip at the time of shipment.

To that effect, is included along with the kit, tools that mimic the steps taking place on the ECC508A manufacturing line to personalize - or "provision"-  the specific identity.

This step is only needed in the context of the kit and is entirely eliminated once in production.






### Using the AWS Zero Touch Secure Development Kit

1. Start the __Secure Insight on Things__ desktop Application on your computer.
 - The purpose of this GUI is to configure the AWS Zero Touch Development Kit.
 
2. When the application starts it would open a window like the one shown below. 

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Config.png)

- __AWS Thing Name__: This is the name you assign to your End Node "The Thing".
- __AWS End Point Address__: This will provide you're AWS Endpoint Address to the GUI. This was assigned to you when you created your account. 
- __AWS Access Key ID__: Place here the access key provided when you created your AWS Account.
- __AWS Secret Access Key__: Place here your secret access key.
- __WiFi SSID__: Enter your access point SSID.
- __WiFi Password__: Enter your access point password.
- Press __Create New Thing__ Button.
3. After you have setup your End Node "The Thing", the following window will appear

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning.png)

4. Open your __AWS Zero Touch Secure Provisioning Kit__ and assemble it as shown below.

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/AWS-Zero-Touch-Secure-Provisioning-Kit.png)

5. We have provided  as part of the __AWS Zero Touch Secure Development Kit__ a Root USB Module (Red Label) and Signer USB Module (Green Label).
   - The purpose of the Root Module (containing an ECC508), is to __Sign__ the __Signer Certificate__ or __TBS Certificate.
   - The purpose of the Signer Module (containing an ECC508), is to create and provide the __Public Key__ needed to generate an .x509 certificate known as the __Signer Certificate__ or __TBS Certificate__.

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/Root.png)

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/Signer.png)

6. On the __Secure Insight on Things__ GUI press __SCAN CONNECTIONS BUTTON__. A list of connected devices should appear as shown in the image below. 

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning3.png)
 
7. On the top menu go to __View__ and press __Toggle DevTools__. A Window to the right will appear. 

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning3.png)

8. Select __Console__.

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