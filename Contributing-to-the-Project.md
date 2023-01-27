Refer to the [Project Structure](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure).

# Contributing to the UCM4IoT Modelling Language
All contributions to the UCM4IoT Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#ucm4iot).

### Language Contributions
* ```mde.iot.ucm4iot.dsl``` provides grammar definition and all language-specific components.
  * ```mde.iot.ucm4iot.dsl/src/mde.iot.ucm4iot``` provides files related to the UCM4IoT language.
    * ```Ucm4iot.xtext``` the UCM4IoT language grammar definition.
    * ```Ucm4iotUtilities.java``` library of functions for interacting with a UCM4IoT model.
  * ```mde.iot.ucm4iot.dsl/src/mde.iot.ucm4iot.generator``` provides files related to generating models and artifacts from a UCM4IoT model.
    * ```ContextMenu*.xtend``` classes invoked in the context menu (accessed via right-clicking in a UCM4IoT model).
  * ```mde.iot.ucm4iot.dsl/src/mde.iot.ucm4iot.scope``` provides functionality to the scoping of variables in a UCM4IoT model.
  * ```mde.iot.ucm4iot.dsl/src/mde.iot.ucm4iot.validation``` provides validation checks, warnings, and error messages in a UCM4IoT model.

The metamodel of the UCM4IoT Language can be found in ```mde.iot.ucm4iot.dsl/model/generated/Ucm4iot.ecore```. This metamodel is generated from the ```Ucm4iot.xtext``` found in ```mde.iot.ucm4iot.dsl/src/mde.iot.ucm4iot```.

### UI/UX Contributions
* ```plugin.xml``` responsible for the User Interface under the ```Extensions``` tab.
  * ```org.eclipse.ui.commands``` commands that menu items can invoke.
  * ```org.eclipse.ui.handlers``` associates a command with code, that will then handle/perform the command.
  * ```org.eclipse.ui.menus``` describes how the menu items for UCM4IoT models will look, and the commands they invoke.

![image](https://user-images.githubusercontent.com/23088754/215145111-94416611-ce92-42d7-9d3b-53f09fc3dbd6.png)

# Contributing to the IoT Use Case Diagram Language
All contributions to the IoT Use Case Diagram Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#iotucd).

### Metamodel Contributions
* `mde.iot.ucm4iot.usecasediagram` defines the IoT Use Case Diagram Language.
  * `mde.iot.ucm4iot.usecasediagram/model` provides metamodel of the IoT Use Case Diagram Language.
    * `usecasediagram.ecore` metamodel of the IoT Use Case Diagram Language.
    * `usecasediagram.aird` alternative view of the metamodel.
    * `usecasediagram.genmodel` generates code from the metamodel.

**Note:** changes to `usecasediagram.ecore` don't take effect immediately. For changes to take effect, do the following:
1. Open `usecasediagram.genmodel`.
2. Right-click and select _Generate All_.

### Concrete Syntax and Editor Contributions
* `mde.iot.ucm4iot.usecasediagram.design` Sirius project for the IoT Use Case Diagram Language.
  * `mde.iot.ucm4iot.usecasediagram.design/description` provides graphical syntax definition and editor.
    * `usecasediagram.odesign` definition of the graphical syntax and editor.

# Contributing to the IoT Domain/Information Modelling Language
All contributions to the IoT Domain Modelling Language or the IoT Information Modelling Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#iotdomain).

### Metamodel Contributions
* `mde.iot.ucm4iot.iotdomainmodel` defines the IoT Domain/Information Modelling Language.
  * `mde.iot.ucm4iot.iotdomainmodel/model` provides metamodel of the IoT Domain/Information Modelling Language.
    * `iotdomainmodel.ecore` metamodel of the IoT Domain/Information Modelling Language.
    * `iotdomainmodel.aird` alternative view of the metamodel.
    * `iotdomainmodel.genmodel` generates code from the metamodel.

**Note:** changes to `iotdomainmodel.ecore` don't take effect immediately. For changes to take effect, do the following:
1. Open `iotdomainmodel.genmodel`.
2. Right-click and select _Generate All_.

### Concrete Syntax and Editor Contributions
* `mde.iot.ucm4iot.iotdomainmodel.design` Sirius project for the IoT Domain Modelling Language.
  * `mde.iot.ucm4iot.iotdomainmodel.design/description` provides graphical syntax definition and editor.
    * `iotdomainmodel.odesign` definition of the graphical syntax and editor.

# Contributing to the Configuration Modelling Language
All contributions to the Configuration Modelling Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#config).

### Language Contributions
* ```mde.iot.config.dsl``` provides grammar definition and all language-specific components.
  * ```mde.iot.config.dsl/src/mde.iot.config``` provides files related to the Configuration Modelling language.
    * ```ConfigDSL.xtext``` the Configuration Modelling language grammar definition.
  * ```mde.iot.config.dsl/src/mde.iot.config.generator``` provides files related to generating models and artifacts from a Configuration model.

The metamodel of the Configuration Modelling language can be found in ```mde.iot.config.dsl/model/generated/ConfigDSL.ecore```. This metamodel is generated from the ```ConfigDSL.xtext``` found in ```mde.iot.config.dsl/src/mde.iot.config```.

# Contributing to the Statechart Modelling Language
All contributions to the Statechart Modelling Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#statechart).

### Language Contributions
* ```mde.iot.stcm4iot.dsl``` provides grammar definition and all language-specific components.
  * ```mde.iot.stcm4iot.dsl/src/mde.iot.stcm4iot``` provides files related to the Textual Statechart Modelling language.
    * ```Stcm4iot.xtext``` the Textual Statechart Modelling language grammar definition.
  * ```mde.iot.stcm4iot.dsl/src/mde.iot.stcm4iot.generator``` provides files related to generating models and artifacts from a Textual Statechart model.

The metamodel of the Textual Statechart Modelling language can be found in ```mde.iot.stcm4iot.dsl/model/generated/Stcm4iot.ecore```. This metamodel is generated from the ```Stcm4iot.xtext``` found in ```mde.iot.stcm4iot.dsl/src/mde.iot.stcm4iot```.
