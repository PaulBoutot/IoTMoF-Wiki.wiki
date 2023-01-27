# 0. Install Eclipse Modelling Tools

You can follow these steps to have the Eclipse Application work:

# 1. Install the following plugins
1. [Xtext](https://www.eclipse.org/Xtext/download.html)
2. [Xtend](https://www.eclipse.org/xtend/download.html)
3. [Sirius](https://www.eclipse.org/sirius/download.html)

# 2. Download the repository into your workspace
You should see the following projects:

### UCM4IoT Modelling Language Projects:
| [Xtext](https://www.eclipse.org/Xtext/download.html)/[Xtend](https://www.eclipse.org/xtend/download.html) Project | Purpose
| ------------------------------ | ------------- 
| `mde.iot.ucm4iot`              | 
| `mde.iot.ucm4iot.dsl`          | The grammar definition and all language-specific components (parser, lexer, linker, validation, etc.)
| `mde.iot.ucm4iot.dsl.ide`      | Platform-independent IDE functionality (e.g. services for content assist)
| `mde.iot.ucm4iot.dsl.tests`    | Unit tests for the language
| `mde.iot.ucm4iot.dsl.ui`       | The Eclipse editor and other workbench related functionality
| `mde.iot.ucm4iot.dsl.ui.tests` | UI tests for the Eclipse editor

### IoT Use Case Diagram Projects:
| [Sirius](https://www.eclipse.org/sirius/download.html) Project | Purpose
| --------------------------------------- | ------------- 
| `mde.iot.ucm4iot.usecasediagram`        | The metamodel of the modelling language
| `mde.iot.ucm4iot.usecasediagram.design` | Viewpoint Specification Project containing the definition of the modelling workbench
| `mde.iot.ucm4iot.usecasediagram.edit`   | 
| `mde.iot.ucm4iot.usecasediagram.editor` | 

### IoT Domain/Information Model Projects:
| [Sirius](https://www.eclipse.org/sirius/download.html) Project | Purpose
| --------------------------------------- | ------------- 
| `mde.iot.ucm4iot.iotdomainmodel`        | The metamodel of the modelling language
| `mde.iot.ucm4iot.iotdomainmodel.design` | Viewpoint Specification Project containing the definition of the modelling workbench
| `mde.iot.ucm4iot.iotdomainmodel.edit`   | 
| `mde.iot.ucm4iot.iotdomainmodel.editor` | 

### Configuration Model Projects:
| [Xtext](https://www.eclipse.org/Xtext/download.html)/[Xtend](https://www.eclipse.org/xtend/download.html) Project | Purpose
| ----------------------------- | ------------- 
| `mde.iot.config.dsl`          | The grammar definition and all language-specific components (parser, lexer, linker, validation, etc.)
| `mde.iot.config.dsl.ide`      | Platform-independent IDE functionality (e.g. services for content assist)
| `mde.iot.config.dsl.tests`    | Unit tests for the language
| `mde.iot.config.dsl.ui`       | The Eclipse editor and other workbench related functionality
| `mde.iot.config.dsl.ui.tests` | UI tests for the Eclipse editor

### Statechart Model Projects:
| [Xtext](https://www.eclipse.org/Xtext/download.html)/[Xtend](https://www.eclipse.org/xtend/download.html) Project | Purpose
| ------------------------------- | ------------- 
| `mde.iot.stcm4iot.dsl`          | The grammar definition and all language-specific components (parser, lexer, linker, validation, etc.)
| `mde.iot.stcm4iot.dsl.ide`      | Platform-independent IDE functionality (e.g. services for content assist)
| `mde.iot.stcm4iot.dsl.tests`    | Unit tests for the language
| `mde.iot.stcm4iot.dsl.ui`       | The Eclipse editor and other workbench related functionality
| `mde.iot.stcm4iot.dsl.ui.tests` | UI tests for the Eclipse editor

# IMPORTANT - READ THIS
Due to how Eclipse works, it does not automatically register some folders from the listed packages above. Eclipse will throw error messages even though the projects exist. Follow these steps to fix this problem.
1. Open the **Problems** window (Opened by default, but you can open it from *Window >> Show View >> Problems* if you can't find it)
2. You'll see a list of errors, only look at the ones related to the src and xtend-gen folders (the others will resolve themselves)

The errors will look like the following:
| Error                                                                                   | Path                           | Type
| --------------------------------------------------------------------------------------- | ------------------------------ | ------
| `Project 'mde.iot.ucm4iot.dsl.ide' is missing required source folder: 'xtend-gen'`      | `mde.iot.ucm4iot.dsl.ide`      | **Build Path Problem**
| `Project 'mde.iot.ucm4iot.dsl.ui.tests' is missing required source folder: 'src'`       | `mde.iot.ucm4iot.dsl.ui.tests` | **Build Path Problem**
| `Project 'mde.iot.ucm4iot.dsl.ui.tests' is missing required source folder: 'xtend-gen'` | `mde.iot.ucm4iot.dsl.ui.tests` | **Build Path Problem**
| `Project 'mde.iot.ucm4iot.dsl.ui' is missing required source folder: 'xtend-gen'`       | `mde.iot.ucm4iot.dsl.ui`       | **Build Path Problem**

3. Right-click on one of those error messages. 
4. Select **Quick Fix**
5. In the window that pops up, select **Configure Build Path**
6. Select **Finish**
7. In the window that pops up, select **Apply and Close**
8. Repeat steps 3-7 for each error message.

**Note:** _in case you're still not able to run the Eclipse Application_
* Make sure the plugins are installed correctly
* Make sure that the packages have been added into your Eclipse workspace correctly