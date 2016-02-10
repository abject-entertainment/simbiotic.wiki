# Simbiotic
## A scalable framework for distributed simulations

### Goals
The purpose of Simbiotic is to provide a scalable, pluggable architecture for distributed simulations.  This framework can then be used to host data objects and logic across an arbitrary number of devices that, collectively, constitute the simulated domain.

### What It Is
Simbiotic provides classes for defining system parameters, initialization instructions, and connection data for each device participating in the simulation.  It also provides the network communication between devices, as well as the data space addressing scheme that allows components to share their data.

### What It Isn't
Simbiotic does not define the nature of the simulation, nor does it provide data or logic objects for the simulation.  This framework does not care what you are simulating, nor does it care how you intend to simulate your system (within the scope of the design principles below).

### Design Principles
The design for Simbiotic is based on the principle that large, complex systems are made up of collections of smaller components and the relationships between these components.  The distributed nature of this architecture assumes that each component in the system can usually behave within the system asynchronously (without regard for the order of events around it).

Additionally, simulations may be fractal in nature.  This means that one component of a system may itself be or contain a simulated system, resulting in inputs and outputs that the outer system can use without concern for the details of the inner system.

Another principle upon which Simbiotic is built is that the nature of the simulation should not be dependent upon, nor influenced by the topography of the distribution.  Regardless of the number of devices involved, the granularity of the component distribution, and the physical distance or length of network paths between devices; the simulation should perform as expected.  When defining a system, individual component interactions should be able to function regardless of network latency, and be ready to handle outside events such as loss of connection.

Simbiotic provides events and data relating to these situations, but it is the responsibility of the simulation designers to handle them.

### The Nitty Gritty
#### Some Definitions
Throughout the documentation, some terms will be used regularly.  To be clear, those terms, as they apply to Simbiotic, are defined here:

* simulation - This refers to the whole enchilada.  This includes the root system, all components, sub-systems, etc., as well as devices and controllers.
* system - A set of components that together constitute an independent portion of a simulation.
* component - An atomic object containing simulation-relevant data and/or logic. One component runs on exactly one device, though if the component contains a system of its own, that system may be further distributed.
* [[Device]] - A hardware device on which a simulation, system, or portion thereof is running.  None of the components of a system should rely on the topology of devices in the simulation, but may access properties of the device on which they are running if, for example, they are related to UI elements.
* controller - A meta-object used by the simulation to manage and communicate between devices.  These objects are not used by the simulation or its components, but run behind the scenes maintaining the network of devices.

#### Data Addressing
Every component can share data and expose methods, and other components can access it using data addressing.  Every component in every system has a path, and it's data members (including other components that it has relationships with) are accessed the same way.

For example, the root simulation exists at the path `/`.  If your simulation at the first level contains a collection of objects called `objects`, one of which has the id `norman`, it would be available at the path `/objects/norman`.  If that object has a property called `location`, a point in 2 dimensions, then components could access `/objects/norman/location/x`.

Components interface with each other by sending requests.  Each request includes the following elements:

* target path - The path to the property being accessed.
* source path - The path to the component making the request.
* request type - Such as 'get value', 'set value', 'subscribe', or 'call'.
* other parameters - Depending on the request type, values may be included as parameters.