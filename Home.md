Run a simple JAVA sample on Windows to forward NEXO data to the Azure Cloud.
===
---

# Table of Contents

-   [Introduction](#Introduction)
-   [Step 1: Prerequisites](#Prerequisites)
-   [Step 2: Prepare your Device](#PrepareDevice)
-   [Step 3: Build and Run the Sample](#Build)
-   [Next Steps](#NextSteps)

<a name="Introduction"/></a>
# Introduction

**About this document**

This document describes how to run a simple JAVA sample on Windows in order to forward a received NEXO data to the Azure Cloud. This multi-step process includes:
-   Configuring Azure IoT Hub
-   Registering your IoT device
-   Build and deploy Azure IoT SDK

<a name="Prerequisites"></a>
# Step 1: Prerequisites

You should have the following items ready before beginning the process:

-   [Prepare your development environment][setup-devbox-windows]
-   [Setup your IoT hub][lnk-setup-iot-hub]
-   [Provision your device and get its credentials][lnk-manage-iot-hub]
-   [NEXO device]([https://www.boschrexroth.com/de/de/produkte/direkteinstieg?cat=Tightening-System-Catalog&p=g306482#main-content](https://www.boschrexroth.com/de/de/produkte/direkteinstieg?cat=Tightening-System-Catalog&p=g306482#main-content))

<a name="PrepareDevice"></a>
# Step 2: Prepare your Device

 1. Connect your PC to NEXO according to the images bellow: 
 
	 ![https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG)
![https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG)
![https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG)
![https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG)
![https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%201.PNG)
	
    *Source:  [NEXO Handbook]((https://md.boschrexroth.com/modules/BRMV2PDFDownload-internet.dll/3608870EF2_AC.pdf?db=brmv2&lvid=1206234&mvid=14126&clid=20&sid=3D0FA3F4EEAE2598B1DC199A0A98DC2C.borex-tc&sch=M&id=14126,20,1206234)) pg. 267-269*
 
 

 2. Second, configure NEXO to send data to the HTTP server running on the java sample (nexopublisher-1.0.0.jar from [JMayrbaeurl](https://github.com/JMayrbaeurl/azure-iotedge-boschnexo-sample)) as follow:

     ![NexoConfiguration](https://github.com/JMayrbaeurl/azure-iotedge-boschnexo-sample/blob/master/assets/NexoConfiguration.png)
  Username: Bosch  
  Password: Robert
  Replace the IP-Adress field by your own PC IP Adress.
  
 
    *Source: https://github.com/JMayrbaeurl/azure-iotedge-boschnexo-sample*



4. Test NEXO device as follow
    
   After finishing the previous steps, NEXO will be ready to send data to the java application, nexopublisher-1.0.0.jar, every time a tightening program is executed. In order execute a tightening program with NEXO first select a tightening program on NEXO as follow:

   "- Set the program selector to the left: Select program in accordance with the selected program (basic setting: program 0) 
                   
   - Set the program selector to the right: Select program 99 (basic setting: counterclockwise) 
       
   If you make a change during a tightening process, it will only take effect in the next tightening process. Set the program selector to its center position to lock the hand-held nutrunner (switch lock). The tightening programs and jobs can be configured in the NEXO OS operating program."

   *Source:  [NEXO Handbook]((https://md.boschrexroth.com/modules/BRMV2PDFDownload-internet.dll/3608870EF2_AC.pdf?db=brmv2&lvid=1206234&mvid=14126&clid=20&sid=3D0FA3F4EEAE2598B1DC199A0A98DC2C.borex-tc&sch=M&id=14126,20,1206234)) pg. 38*


   After selecting the tightening program, the tightening program can be started as follow:

   - The tightening process is started using the start switch on the hand-held nutrunner.

   - Keep the start switch pressed until the hand-held nutrunner switches off automatically.
Releasing the start switch will abort the tightening operation.
    
   *Source:  [NEXO Handbook]((https://md.boschrexroth.com/modules/BRMV2PDFDownload-internet.dll/3608870EF2_AC.pdf?db=brmv2&lvid=1206234&mvid=14126&clid=20&sid=3D0FA3F4EEAE2598B1DC199A0A98DC2C.borex-tc&sch=M&id=14126,20,1206234)) pg. 38*

<a name="Build"></a>
# Step 3: Run the sample

<a name="Step_3_1"/></a>
## 3.1 Install prerequisites

-   To run the sample you will need Java SE 1.8.

-   Install the prerequisite packages using command line on the device.

<a name="Step_3_1_1"/></a>
### 3.1.1  Install Java JDK 1.8 and set up environment variables
        
1.  For downloads and installation instructions go here: <http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>
       
2.  Please make sure that the `PATH` environment variable includes the full path to the jdk1.8.x\bin directory. (Example: c:\Program Files\Java\jdk1.8.0_65)
        
3.  Please make sure that the `JAVA_HOME` environment variable includes the full path to the jdk1.8.x directory. (Example: JAVA_HOME=c:\Program Files\Java\jdk1.8.0_65)

4.  You can test whether your PATH variable is set correctly by restarting your console and running `java -version`.

<a name="Step_3_1_2"/></a>
## 3.2 Download and run sample

1. Download java compiled sample from https://github.com/JMayrbaeurl/azure-iotedge-boschnexo-sample/releases
nexopublisher-1.0.1.jar


<a name="NextSteps"></a>
# Next Steps

You have now learned how to run a sample application that collects sensor data and sends it to your IoT hub. To explore how to store, analyze and visualize the data from this application in Azure using a variety of different services, please click on the following lessons:

-   [Manage cloud device messaging with iothub-explorer]
-   [Save IoT Hub messages to Azure data storage]
-   [Use Power BI to visualize real-time sensor data from Azure IoT Hub]
-   [Use Azure Web Apps to visualize real-time sensor data from Azure IoT Hub]
-   [Weather forecast using the sensor data from your IoT hub in Azure Machine Learning]
-   [Remote monitoring and notifications with Logic Apps]   

[Manage cloud device messaging with iothub-explorer]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-explorer-cloud-device-messaging
[Save IoT Hub messages to Azure data storage]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-store-data-in-azure-table-storage
[Use Power BI to visualize real-time sensor data from Azure IoT Hub]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-live-data-visualization-in-power-bi
[Use Azure Web Apps to visualize real-time sensor data from Azure IoT Hub]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-live-data-visualization-in-web-apps
[Weather forecast using the sensor data from your IoT hub in Azure Machine Learning]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-weather-forecast-machine-learning
[Remote monitoring and notifications with Logic Apps]: https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-monitoring-notifications-with-azure-logic-apps
[setup-devbox-windows]: https://github.com/Azure/azure-iot-device-ecosystem/blob/master/get_started/java-devbox-setup.md
[lnk-setup-iot-hub]: ../../setup_iothub.md
[lnk-manage-iot-hub]: ../../manage_iot_hub.md
