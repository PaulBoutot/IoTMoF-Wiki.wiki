# 0. Install Eclipse Modelling Tools

You can follow these steps to have the environment work:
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

IoT Use Case Diagram Packages:
| [Sirius](https://www.eclipse.org/sirius/download.html) Project | Purpose
| --------------------------------------- | ------------- 
| `mde.iot.ucm4iot.usecasediagram`        | The metamodel of the modelling language
| `mde.iot.ucm4iot.usecasediagram.design` | Viewpoint Specification Project containing the definition of the modelling workbench
| `mde.iot.ucm4iot.usecasediagram.edit`   | 
| `mde.iot.ucm4iot.usecasediagram.editor` | 

IoT Domain Model Packages:
| [Sirius](https://www.eclipse.org/sirius/download.html) Project | Purpose
| --------------------------------------- | ------------- 
| `mde.iot.ucm4iot.iotdomainmodel`        | The metamodel of the modelling language
| `mde.iot.ucm4iot.iotdomainmodel.design` | Viewpoint Specification Project containing the definition of the modelling workbench
| `mde.iot.ucm4iot.iotdomainmodel.edit`   | 
| `mde.iot.ucm4iot.iotdomainmodel.editor` | 

Configuration Model Packages:
| [Xtext](https://www.eclipse.org/Xtext/download.html)/[Xtend](https://www.eclipse.org/xtend/download.html) Project | Purpose
| ----------------------------- | ------------- 
| `mde.iot.config.dsl`          | The grammar definition and all language-specific components (parser, lexer, linker, validation, etc.)
| `mde.iot.config.dsl.ide`      | Platform-independent IDE functionality (e.g. services for content assist)
| `mde.iot.config.dsl.tests`    | Unit tests for the language
| `mde.iot.config.dsl.ui`       | The Eclipse editor and other workbench related functionality
| `mde.iot.config.dsl.ui.tests` | UI tests for the Eclipse editor

Statechart Model Packages:
| [Xtext](https://www.eclipse.org/Xtext/download.html)/[Xtend](https://www.eclipse.org/xtend/download.html) Project | Purpose
| ------------------------------- | ------------- 
| `mde.iot.stcm4iot.dsl`          | The grammar definition and all language-specific components (parser, lexer, linker, validation, etc.)
| `mde.iot.stcm4iot.dsl.ide`      | Platform-independent IDE functionality (e.g. services for content assist)
| `mde.iot.stcm4iot.dsl.tests`    | Unit tests for the language
| `mde.iot.stcm4iot.dsl.ui`       | The Eclipse editor and other workbench related functionality
| `mde.iot.stcm4iot.dsl.ui.tests` | UI tests for the Eclipse editor

