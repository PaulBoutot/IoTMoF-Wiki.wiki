# <a name="overview"></a>Overview

The following guide walks you through the basics of Modelling with IoTMoF.

Contents:
* [Preparation](#preparation)
* [Modelling](#modelling)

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

An IoTMoF project utilizes the following models:

* [UCM4IoT Models]()
* [IoT Use Case Diagrams]()
* [IoT Domain Models]()
* [IoT Information Models]()
* [Textual Statechart Models]()
* [Configuration Models]()

## 2.1 Creating an IoTMoF Project

Click **UCM4IoT > Instantiate UCM4IoT Project**.

![image](https://user-images.githubusercontent.com/23088754/215080857-42348e5e-b4f0-47da-b558-5391236d9883.png)

Choose a meaningful project name and click on _Finish_ to create the project.

**Project Name:** demo

![image](https://user-images.githubusercontent.com/23088754/215082045-dbf3f325-4301-4949-bd1b-9ff88db28311.png)

After creating the project, you will find the file _demo.ucmiot_ in your workspace.

![image](https://user-images.githubusercontent.com/23088754/215082213-272e45aa-4a50-43fa-bc67-b6f53397c9d6.png)

## 2.2 Creating the UCM4IoT Model

Open the file named _demo.ucmiot_, and when prompted to convert the project into an _Xtext_ project, select yes.

![image](https://user-images.githubusercontent.com/23088754/215082493-5df50ac6-b602-41d5-bd6f-55c237720732.png)

A template of a UCM4IoT model can be found [here](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/The-UCM4IoT-Modelling-Langauge#template).

![image](https://user-images.githubusercontent.com/23088754/215082643-7f4c849e-ac78-4425-ac70-90aef493d314.png)

Right-click anywhere in _demo.ucmiot_ and click the _Generate All_ command

![image](https://user-images.githubusercontent.com/23088754/215086330-e22bc5e5-62e6-4b0b-926e-7fc5e4984fce.png)

A new folder in _src-gen_ will be created containing all artifacts.

![image](https://user-images.githubusercontent.com/23088754/215086667-08f69433-8eb5-401d-8015-b492a5c1410f.png)

## 2.3 Creating the Use Case Diagram Representation

Right-click on the _demo.usecasediagram_ file and select **New > Representation File**.

![image](https://user-images.githubusercontent.com/23088754/215105471-1095452c-a1c7-4c64-9232-b4cc34357b32.png)

Select _Initialize from a semantic resource_ and click _Finish_

![image](https://user-images.githubusercontent.com/23088754/215105863-8a674fd4-a1bd-4c6c-94fc-4f69ee46a034.png)

Select the **IoTDomainModel** and **UseCaseDiagram** viewpoints and click _OK_ to create the _demo.aird_ representation file.

![image](https://user-images.githubusercontent.com/23088754/215106535-16619985-d063-4479-b8b3-5fb68a950c7f.png)

In the _demo.aird_ representation file, click the _New..._ command.

![image](https://user-images.githubusercontent.com/23088754/215108088-4044740b-4be6-4b6b-b284-52b07a617243.png)

Select the **UseCase Diagram** representation and click **Next > Finish**.

![image](https://user-images.githubusercontent.com/23088754/215108260-482f5682-cb28-49a4-b325-b896c0b77483.png)

![image](https://user-images.githubusercontent.com/23088754/215108801-21ffe255-2440-4a62-9116-f622bfb196c1.png)

Choose a meaningful name and click on _OK_ to create the **Use Case Diagram**.

![image](https://user-images.githubusercontent.com/23088754/215108542-54a4687d-02f1-4b54-b3f4-2de55afdc95a.png)




