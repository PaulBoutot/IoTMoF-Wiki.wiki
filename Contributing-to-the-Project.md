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





# Contributing to the IoT Use Case Diagram Language
All contributions to the IoT Use Case Diagram Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#iotucd).



# Contributing to the IoT Domain/Information Modelling Language
All contributions to the IoT Domain Modelling Language or the IoT Information Modelling Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#iotdomain).


# Contributing to the Configuration Modelling Language
All contributions to the Configuration Modelling Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#config)


# Contributing to the Statechart Modelling Language
All contributions to the Statechart Modelling Language should be done in these [projects](https://github.com/PaulBoutot/IoTMoF-Wiki/wiki/Project-Structure#statechart)
