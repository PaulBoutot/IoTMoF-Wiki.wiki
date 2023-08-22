# <a name="overview"></a>Overview

The following guide walks you through the basics of Modelling with IoTMoF.

Contents:
* [Preparation](#preparation)
* [Modelling](#modelling)
  * [Creating an IoTMoF Project](#part2-1)
  * [Creating the UCM4IoT Model](#part2-2)
  * [Creating the IoT Use Case Diagram Representation](#part2-3)
  * [Creating the IoT Domain Model Representation](#part2-4)
  * [Creating the IoT Information Model](#part2-5)
  * [Creating the Textual Statechart Model](#part2-6)
  * [Creating the Configuration Model](#part2-7)
  * [Generating Code](#part2-8)

IoTMoF is a requirements-driven **IoT** **Mo**delling **F**ramework (IoTMoF) that covers model-driven requirements development, design, and code generation for IoT platforms and aims to produce more complete and reliable implementations for adaptive IoT systems. The [video](http://www.youtube.com/watch?v=uhoK8d28C1c) below gives a brief overview of the tool.

[![IoTMoF Overview](http://img.youtube.com/vi/uhoK8d28C1c/0.jpg)](http://www.youtube.com/watch?v=uhoK8d28C1c)

# <a name="preparation"></a>1. Preparation

IoTMoF was built in Eclipse EMF. Download the project from [here]() and open it in Eclipse.

## 1.1 Running the Project

Switch to the _Modeling_ perspective of your Eclipse instance. Then click anywhere in the **Model Explorer** window.

![Model Explorer](https://user-images.githubusercontent.com/23088754/215075858-0c83df09-8a31-4d6b-976d-8f6757bcdc34.png "Model Explorer")

Click **Run > Run As > Eclipse Application** or alternatively use the keyboard shortcut **Alt+Shift+X, E** to run the project as an Eclipse Application.

![Run As Eclipse Application](https://user-images.githubusercontent.com/23088754/215077474-294667b2-7a7f-4229-90d7-ff72f917a566.png "Run As")

## 1.2 Opening the Application

Once done, the following Eclipse instance will be opened.

![image](https://user-images.githubusercontent.com/23088754/215079653-dc9c69ab-d0aa-41cf-a90e-30ff00248cc4.png)

# <a name="modelling"></a>2. Modelling

An IoTMoF project utilizes the following modelling languages:

* [UCM4IoT Modelling Language](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/The-UCM4IoT-Modelling-Langauge)
* [IoT Use Case Diagram Language](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/The-IoT-Use-Case-Diagram-Language)
* [IoT Domain/Information Modelling Language](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/The-IoT-Domain-and-Information-Modelling-Language)
* [Textual Statechart Modelling Language](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/The-Textual-Statechart-Modelling-Language)
* [Configuration Modelling Language](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/The-Configuration-Modelling-Language)

## <a name="part2-1"></a>2.1 Creating an IoTMoF Project

Click **UCM4IoT > Instantiate UCM4IoT Project**.

![image](https://user-images.githubusercontent.com/23088754/215080857-42348e5e-b4f0-47da-b558-5391236d9883.png)

Choose a meaningful project name and click on _Finish_ to create the project.

**Project Name:** demo

![image](https://user-images.githubusercontent.com/23088754/215082045-dbf3f325-4301-4949-bd1b-9ff88db28311.png)

After creating the project, you will find the file _demo.ucmiot_ in your workspace.

![image](https://user-images.githubusercontent.com/23088754/215082213-272e45aa-4a50-43fa-bc67-b6f53397c9d6.png)

## <a name="part2-2"></a>2.2 Creating the UCM4IoT Model

Open the file named _demo.ucmiot_, and when prompted to convert the project into an _Xtext_ project, select yes.

![image](https://user-images.githubusercontent.com/23088754/215082493-5df50ac6-b602-41d5-bd6f-55c237720732.png)

A template of a UCM4IoT model can be found [here](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/The-UCM4IoT-Modelling-Langauge#template).

![image](https://user-images.githubusercontent.com/23088754/215082643-7f4c849e-ac78-4425-ac70-90aef493d314.png)

Right-click anywhere in _demo.ucmiot_ and click the _Generate All_ command

![image](https://user-images.githubusercontent.com/23088754/215086330-e22bc5e5-62e6-4b0b-926e-7fc5e4984fce.png)

A new folder in _src-gen_ will be created containing several artifacts.

![image](https://user-images.githubusercontent.com/23088754/215086667-08f69433-8eb5-401d-8015-b492a5c1410f.png)

## <a name="part2-3"></a>2.3 Creating the IoT Use Case Diagram Representation

Right-click on the _demo.usecasediagram_ file and select **New > Representation File**.

![image](https://user-images.githubusercontent.com/23088754/215105471-1095452c-a1c7-4c64-9232-b4cc34357b32.png)

Select _Initialize from a semantic resource_ and click _Finish_

![image](https://user-images.githubusercontent.com/23088754/215105863-8a674fd4-a1bd-4c6c-94fc-4f69ee46a034.png)

Select the **UseCaseDiagram** viewpoint and click _OK_ to create the _demo.aird_ representation file.

![image](https://user-images.githubusercontent.com/23088754/215106535-16619985-d063-4479-b8b3-5fb68a950c7f.png)

In the _demo.aird_ representation file, click the _New..._ command.

![image](https://user-images.githubusercontent.com/23088754/215108088-4044740b-4be6-4b6b-b284-52b07a617243.png)

Select the **UseCase Diagram** representation and click **Next > Finish**.

![image](https://user-images.githubusercontent.com/23088754/215108260-482f5682-cb28-49a4-b325-b896c0b77483.png)

![image](https://user-images.githubusercontent.com/23088754/215108801-21ffe255-2440-4a62-9116-f622bfb196c1.png)

Choose a meaningful name and click on _OK_ to create the **Use Case Diagram**.

![image](https://user-images.githubusercontent.com/23088754/215108542-54a4687d-02f1-4b54-b3f4-2de55afdc95a.png)

A sample **Use Case Diagram** is displayed below.

![image](https://user-images.githubusercontent.com/23088754/215109881-5355bd2b-5c23-47ad-a96f-2749b77e32ca.png)

## <a name="part2-4"></a>2.4 Creating the IoT Domain Model Representation

Repeat the previous steps from 2.3 selecting the **IoTDomainModel** viewpoint instead, and click _OK_ to create the _demo2.aird_ representation file. In the _demo2.aird_ representation file, click the _New..._ command, then select the **IoT Domain Model** representation and click **Next > Finish**.

![image](https://user-images.githubusercontent.com/23088754/215110792-d9e66c7e-6416-46c0-a13f-25cfeef4d11d.png)

![image](https://user-images.githubusercontent.com/23088754/215111654-376f97fe-2885-4094-b897-1d8bea229f5f.png)

Choose a meaningful name and click on _OK_ to create the **IoT Domain Model**.

![image](https://user-images.githubusercontent.com/23088754/215111705-e355a918-6a42-4713-996d-2db9b53aab4c.png)

A sample **IoT Domain Model** is displayed below.

![image](https://user-images.githubusercontent.com/23088754/215111842-c3569b2b-6fd9-4946-b817-d8a23521ef07.png)

## <a name="part2-5"></a>2.5 Creating the IoT Information Model

Using the Palette, the **IoT Domain Model** may be transformed into an **IoT Information Model**.

![image](https://user-images.githubusercontent.com/23088754/215112752-f3e51c0b-172f-4a10-b3e0-8fcbf859bb45.png)

## <a name="part2-6"></a>2.6 Creating the Textual Statechart Model

The textual statechart model is generated from the **UCM4IoT Model** and **IoT Information Model**. The _statechart.stcmiot_ file was generated from the **UCM4IoT Model**.

![image](https://user-images.githubusercontent.com/23088754/215114309-b93fc85c-2446-4f29-8c88-d2779f9f6e3f.png)

TODO: steps to generate statechart from the IoT Information Model

To generate the textual statechart model from the **IoT Information Model**, find the mde.iot.acceleo.iotformationmodel2statechart project.

![image](https://github.com/PaulBoutot/IoTMoF-Wiki/assets/23088754/ac77729c-740e-43a7-95d7-7901985c3c1f)

Right-click on the project. Select **Run As > Run Configurations**.

![image](https://github.com/PaulBoutot/IoTMoF-Wiki/assets/23088754/87fc763d-2673-4d0d-be3a-7af3b211ce4d)

![image](https://github.com/PaulBoutot/IoTMoF-Wiki/assets/23088754/d57c4970-7d8b-4479-99b8-3cb41e20eac9)

**Model:** Source IoT Information Model
**Target:** Target Generation Folder

Click **Run** and you'll generate the textual statechart.

*Note: Combining the two statecharts is easy. Copy and paste the events found from one file's interface, to the other file's interface. Then copy and paste the states/regions from the source file to the target file.*

## <a name="part2-7"></a>2.7 Creating the Configuration Model

To generate the configuration model from the IoT Information Model, find the **mde.iot.acceleo.informationmodel2configmodel** acceleo project.

![image](https://github.com/PaulBoutot/IoTMoF-Wiki/assets/23088754/df8f2027-1939-42d2-8937-4a275c613969)

Right-click on the project. Select **Run As > Run Configurations**.
**Model:** Source IoT Information Model
**Target:** Target Generation Folder

## <a name="part2-8"></a>2.8 Generating Code

Right-click anywhere in the project. Click the _Build Project_ command.

![image](https://user-images.githubusercontent.com/23088754/215119162-39072946-74e3-4fd3-b86a-631e58e87c07.png)

Two files, _main.ino_ and _driver.ino_ will be generated.

![image](https://user-images.githubusercontent.com/23088754/215119510-7224dd8e-ed50-410b-aaf0-74d26fb2cac3.png)
