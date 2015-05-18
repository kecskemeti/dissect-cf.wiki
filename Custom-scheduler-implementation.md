
## Derive scheduler

For implementing scheduler in DISSECT-CF we must extends the `Scheduler` class. It has a `scheduleQueued` method which become invoked in the following cases
* the state of the physical machines has changed,
* the capacity of the virtual machine has changed,
* the IaaSService requires the request, the VM is hostable and the queue was previously empty.

We can get the number of running VMs with `parent.runningMachines.size` method.

The request are available via queue member which is a `List<QueuingData>`.

For allocating resource for fulfilling the given request we must call the `PhysicalMachine.allocateResources` method. Its parameters:
* `ResourceConstraints requested`: describes the measure of requested resources,
* `boolean strict`: on non-strict mode the allocator tries to provide as many resource as available while on strict mode the method returns with null when there is not enough resource.
* `int allocationValidityLength`: it signs the length of time for resource allocation.

(The length is passed to ResourceAllocation(..., allocationValidityLength) -> DeferredEvent(delay) -> Timed.subscribe(freq) -> realSubscribe(freq) -> updateEvent(freq) -> calcTimeJump(freq) …)

The method returns with null when problem occurred with the allocation.

## Start and stop physical machines

In a simple case we can use the default physical machine manager which creates machine when ... ?

The `PhysicalMachineController` has two callback methods:
* `getHostRegEvent`: A new host physical machine has been added.
* `getQueueingEvent`: New job request has arrived.

The `turnOnAMachine` method turns on a physical machine. A physical machine turning on when
* `getQueueingEvent`: ???
* the state changed in `CapacityChangeManager` subclass `stateChanged` instance.

Current physical machine controller implementations:
* `SchedulingDependentMachines`: ???
* `AlwaysOnMachines`: Keep all physical machines on.

## Processing of the requests

The process of scheduling of a new job request

For constructing `IaaSService` instance we need a `Scheduler` and a `PhysicalMachineController` objects.
