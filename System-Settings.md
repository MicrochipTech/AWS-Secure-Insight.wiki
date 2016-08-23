
![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Execute-tip.png)

>Get the __Secure Insight on Things__ GUI on your Windows System. Click [here](https://github.com/MicrochipTech/AWS-Secure-Insight/wiki/Installing-the-AWS-IoT-Zero-Touch-GUI) for instructions. 

Open the __AWS Secure Insight__ application

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Open_GUI.png)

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

  ![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Tip.png)

>__If you are using a VM for Windows__ you will need to manually passthrough the USB control to the VM.
   
  ![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/VM%20Driver.png)

>On the top menu go to __View__ and press __Toggle DevTools__. The Developer window will appear to the right. 

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning2.png)

>Select __Console__.

  ![](https://github.com/MicrochipTech/AWS-IoT-Zero-Touch/blob/master/documents/images/GUI-Provisioning4.png)
  
![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/result.png)
>Up to this point we have everything we need to start the registration process of our Signer Certificate by using the __Bring Your Own Certificate__ feature of AWS and the registration process of our End Node "The Thing" using the __JITR__ capability of AWS. More information about __BYOC__ and __JITR__can be found [here](https://aws.amazon.com/blogs/aws/new-just-in-time-certificate-registration-for-aws-iot/)

The empowerment that allows the AWS __BYOC__ and __JITR__ features to function without user intervention within the AWS IoT ecosystem relays on the advantages and capabilities that ECC508A provides. For more information click [here](http://www.atmel.com/applications/IOT/aws-zero-touch-secure-provisioning-platform/default.aspx) 
 
---

### Registering Your Signing Module with AWS as a Certificate Authority using the Bring Your Own Certificate  BYOC

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Execute-tip.png )
>Press the __REGISTER SIGNER__ button on the __Secure Insight on Things Setup__
This will do the following:
- The Signer Module will generate a certificate.
- The Root Module will sign the Signers Certificate.
- Registration code will be obtained from AWS.
- Signer and Verification Certificate will be registered in to AWS.
- To verify your Signer's Certificate Registration you can access your AWS account, under AWS IoT. You will find that your certificate has been added, as it is shown below.

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/BYOC_Registration.png) 
 
> The process involved during this step can be follow through the __Console__ window in the __Secure Insight on Things__ GUI. More information about the BYOC capability can be found [here](http://docs.aws.amazon.com/iot/latest/developerguide/device-certs-your-own.html#register-CA-cert)


---

### Registering Your AWS Thing by using JITR

>The next step is to register your AWS device that has been signed by the previous registered CA.

>Before we can achieve this, the following steps need to happen

- Attach a policy to the Certificate
- Activate the certificate

The above can be done by an AWS Lambda function attached to a rule. If you need to complete these steps, a detailed explanation on how to achieve this can be found [here](https://github.com/MicrochipTech/AWS-Secure-Insight/wiki/Creating%20the%20JITR%20Lambda%20Function)

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Warning.png)

>In order to proceed with this step you need to make sure your FW on your __AWS Zero Touch Secure Development Kit__ is v1.0.6 or above.
>If your FW is an earlier revision a message will appear in the GUI, like the one shown bellow.

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/GUI_FW_Rev.png)

>For detailed information on how to update your __AWS Zero Touch Secure Development Kit__ click [here]

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Execute-tip.png )
>Press the __PREPARE AWS THING__ button on the __Secure Insight on Things Setup__
This will do the following:
- The __Thing__ will generate a certificate
- The Signer Module will Sign the __Thing's__ certificate
- A TLS session is stablished using the __Thing's__ __ECC508__
- JITR takes place
- __AWS Thing__ has been registered 

- When the process is done you'll get a message like the one bellow from the GUI console.

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/JIT_Registration2.png)

- To verify your AWS Thing Registration through JITR you can access your AWS account, under AWS IoT. You will find that your AWS Thing's certificate has been added, as it is shown below.

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/JIT_Registration.png)

> The process involved during this step can be follow through the __Console__ window in the __Secure Insight on Things__ GUI. The detail explanation can be obtain [here]

---

### Using Shadow View to interact with AWS Thing 

The __Shadow View__ will give you access to control switches and button indicators that interact with the AWS Thing. The kit comes with the OLED1 Display Board which has 3 LEDs and 3 push buttons available for interaction with the user. It also has an OLED display that could show messages (Not supported in current FW and GUI revisions). As reference see image below. 

 ![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/ShadowView2.png)

- If you press Switch LED1 on GUI, LED1 on OLED1 extension board will turn on. (This will happen if AWS Thing has successfully connected and registered on to AWS IoT)
- If you press push Button 1 on OLED1 Extension, Button 1 on GUI will turn on. (This will happen if AWS Thing has successfully connected and registered on to AWS IoT)

To access this mode 

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Execute-tip.png )

>Go to View menu in the Secure Insight on Things GUI.

>Press the __Thing Shadow__ option. The following window should appear.

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/ShadowView.png)

> The process involved during this step can be follow through the __Console__ window in the __Secure Insight on Things__ GUI. The detail explanation can be obtain [here]

---
### Troubleshooting
If you are having trouble connecting with AWS IoT and your thing, check to make sure that each of the issues bellow are resolved.

#### Connection Issue

During your setup of the AWS Zero Touch Development kit a connection issue may happen. If this occurs we have set up the LEDs on the OLED1 display to report different connectivity problems. Refer to the matrix below a for reference.

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/TroubleShootingMatrix.png)

If any issue related to the matrix above happens, press the Reset button on the kit for it to re-try reconnecting to the AWS IoT server. 

![](https://github.com/MicrochipTech/AWS-Secure-Insight/blob/master/documents/images/Tip.png)
>Note that in order for the AWS Thing to connect the following steps need to have been completed. 
- Registering Your Signer into AWS by using BYOC
- Registering Your AWS Thing by using JITR

-If you have done the above successfully and your AWS "Thing" does not appear in your AWS account, press the RESET button on the __AWS Zero Touch Secure Provisioning Kit__.

#### Credential Issue
- The credentials are case sensitive.