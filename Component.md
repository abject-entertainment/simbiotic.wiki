#Components

Component classes are lightweight definitions that describe how components interact with the simulation infrastructure.  A simulation defines components in packages that includes a definition file, as well as all the code files/libraries and other resources needed to instantiate and execute the component.

## class SIMComponent
This class represents a component of the system.  It includes all the methods and properties for uniquely identifying the component in the system, as well as handling all the communication between this components and others of the system.  This class is abstract, as every instance of SIMComponent must of necessity be customized for the simulation that uses it.

## class SIMSystemComponent
SIMSystemComponent is a special subclass of SIMComponent that contains its own system.  It defines the layer between the contained system and the system in which this component is running.  This class is also abstract, for obvious reasons.

## class SIMComponentController
Each device has a component controller that is responsible for spawning new component instances from definitions, as well as downloading component packages from the master device.  On the master device, the component controller owns the component packages.