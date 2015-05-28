
## Custom VM scheduling

For implementing scheduler in DISSECT-CF one should extend the `Scheduler` class. It has a `scheduleQueued` method which is invoked in the following cases:
* one of the physical machines of the parent IaaS service changes its power state,
* one or more virtual machines terminate (causing an increased free capacity in one of the physical machines),
* the IaaSService propagates a VM request, the request is hostable and the queue was previously empty.

We can get the number of running physical machines with `parent.runningMachines.size` method.

Not yet served requests are stored in the `queue`, which is represented as a generic list `List<QueuingData>` in the abstract `Scheduler` class. The subclasses of the scheduler can alter the data representation as they wish (e.g., see the `SmallestFirstScheduler`).

Before one can fulfill a request, resources must be allocated for all its VMs. This process is accomplished with the `PhysicalMachine.allocateResources` method. Its parameters:
* `ResourceConstraints requested`: describes the requirements for the requested resources (for a single VM!),
* `boolean strict`: on non-strict mode the allocator tries to provide as much resources as possible while on strict mode the method returns with null when the PM cannot fulfill the request completely.
* `int allocationValidityLength`: it signs the length of time for resource allocation. This mechanism ensures that even if the allocation is granted it can be revoked if for some time the grantee did not use the allocation.

The method returns with null when problem occurred with the allocation.

## Start and stop physical machines - the physical machine scheduling mechanism

The `PhysicalMachineController` has two callback methods:
* `getHostRegEvent`: Describes what to do when a new physical machine has been added to the IaaS to which this PM scheduler belongs.
* `getQueueingEvent`: Describes the activities that must be done when the VM scheduler of the IaaS starts queuing VMs (i.e., there are not enough PMs running to support the current demand of the VMs)

Current physical machine controller implementations:
* `SchedulingDependentMachines`: Turns on machines if queuing happens, turns off machines when some of the running machines are completely empty (they are not running a single VM) and there is no queuing at the VM scheduler.
* `AlwaysOnMachines`: Keep all physical machines on.