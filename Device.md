# Devices

## class SIMDevice
This class represents a hardware device participating in the simulation.  This is an abstract class.  Of all the devices in the simulation, one will be a SIMMasterDevice, and the rest will be instances of SIMSlaveDevice.  SIMDevice is a singleton class within the scope of the actual machine, but each device in the simulation will have an instance of SIMDevice.

Each SIMDevice is provided an ID by the master, and can therefore be reached at `/~devices/<device-id>`.  In most cases, however, systems don't need to access devices in this manner.  If they ever do need to access a device directly (which should be very rarely, if ever, used), they can be referenced in terms of a component in the system: `/path/to/component/~device`.  This will always refer to the device on which that component is currently executing.

## class SIMMasterDevice
This device is at the root of the simulation.  It is beholden to no other devices, and is responsible for managing connections to all of the slave devices.

In addition to addressing by device id, the master device is also reachable at `/~devices/master`.

## class SIMSlaveDevice
This device is participating in another simulation.  It maintains a connection to the master device, but may also maintain connections with other slave devices for efficiency in communication.

## class SIMDeviceController
This controller is a singleton on each device.  On the master device, it manages connections to all the other devices, as well as coordinating load balancing as necessary.  On slave devices, it manages the connection to the master, as well as caching connections to other slaves.  In some cases, a slave device that hosts a component with its own system will also manage load balancing for that system.