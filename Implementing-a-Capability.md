Notes on implementing a capability in ZDA.

* Capabilities that will be merged into ZDA, should be implemented in a package under zda/capability/impl/ with the name of the capability in snake case.
* Capabilities must support the CapabiltiyBasic interface defined in zda/capability.
* Capabilities essentially must support InitableCapability interface defined in zda/capability, otherwise they will have no access to base ZDA features from the Supervisor interface.
* Capabilities with data retrieved or cached from the zigbee network must implement PersistableCapability interface defined in zda/capability.
* Capabilities that operate with an event loop (rather than relying on locking), should implement the ProcessingCapability interface to be informed of start and stop events.
* Capabilities must store their own state, with any of their own locking required. It is safe to index on a devices IEEEAddressWithSubidentifier. Assuming the capability is subscribed to device removal events and tidying up as appropriate.
* Capabilities are likely to take a da.Device from a consumer of the capability, however internally they must rely on capability.Device.
* Capabilities that need to know of adding and removing of events should register their interest via the EventSubscription interface.