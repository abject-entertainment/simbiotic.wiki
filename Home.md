# Simbiotic
## A scalable framework for distributed simulations

### Goals
The purpose of Simbiotic is to provide a scalable, pluggable architecture for distributed simulations.  This framework can then be used to host data objects and logic across an arbitrary number of devices that, collectively, simulate a system.

### What It Is
Simbiotic provides classes for defining simulation parameters, initialization instructions, and connection data for each device participating in the simulation.  It also provides the network communication between devices, as well as the data space addressing scheme that allows simulation objects to share their data.

### What It Isn't
Simbiotic does not define the nature of the simulation, nor does it provide data or logic objects for the simulation.  This framework does not care what you are simulating, nor does it care how you intend to simulate your system (within the scope of the design principles below).

### Design Principles
The design for Simbiotic is based on the principle that large, complex systems are made up of collections of smaller components and the relationships between these components.  The distributed nature of this architecture assumes that each component in the system can usually behave within the system asynchronously (without regard for the order of events around it).

Additionally, simulations may be fractal in nature.  This means that one component of a system may itself be a simulated system, resulting in inputs and outputs that the outer system can use without concern for the details of the inner system.

Another principle upon which Simbiotic is built is that the nature of the simulation should not be dependent upon, nor influenced by the topography of the distribution.  Regardless of the number of devices involved, the granularity of the component distribution, and the physical distance or length of network paths between devices; the simulation should perform as expected.  When defining a system, individual component interactions should be able to function regardless of network latency, and be ready to handle outside events such as loss of connection.

Simbiotic provides events and data relating to these situations, but it is the responsibility of the simulation designers to handle them.