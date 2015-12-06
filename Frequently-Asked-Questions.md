### Development related

### Where is the javadoc documentation of the simulator?
- It is located at the simulator's github pages on the following site: [javadoc](http://kecskemeti.github.io/dissect-cf/).

#### Where is the queue management handled in the stock VM schedulers?
- The [`Scheduler`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/vmscheduling/Scheduler.java) class itself adds to the queue (see the `scheduleVMRequest()` function) and offers removal functionalities (through the `manageQueueRemoval` functions) as well.
- While the new entries in the queue are automatically added, their removal must be done by the subclasses of the `Scheduler` - in their `scheduleQueued` function.
  - The [`FirstFitScheduler`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/vmscheduling/FirstFitScheduler.java) only observes the queue in its main loop (`queue.get()`). It only initiates queue removal if the queued request can be completely fulfilled on the current infrastructue.
  - The [`NonQueueingScheduler`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/vmscheduling/NonQueueingScheduler.java) applies the first fit scheduler's logic to ensure all queue elements are served, then removes all those requests that could not be served in the current infrastructure.

#### What is the exception throwing policy in the simulator?
- In most cases the exceptions showing fatal user side behavior, that most likely need an improved user side code.
- In some cases the exceptions report buggy behavior in the simulator itself (e.g., see the two exceptions in the [`Timed`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/Timed.java)`.updateEvent()` function), these cases should practically never happen, but the exceptions are there so when there is a bug report, they allow rapid corrections in the faulty code inside the simulator.
- In some rare cases the exceptions are part of normal behavior (to show if the user code should retry some of the operations - see [`VirtualMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/VirtualMachine.java)`.initialTransfer()`'s VM and network management exceptions. This is mostly avoided as frequent exception handling significantly reduces performance.

#### There is a method for suspending tasks - [`ResourceConsumption`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/resourcemodel/ResourceConsumption.java)`.suspend()`- but there is nothing to resume it. How is it done?
- The simulator was designed to allow the tasks to be moving between hosts while they are suspended. Thus one must re-register his/her tasks instead of just simply resuming.

#### How to get the list of physical machines that are currently under the control of an [`IaaSService`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/IaaSService.java)?
- The `IaaSService` has public member called `machines`. This is a read only list offered for convenience and rapid access for the outside world.
- Similar members exist for the list of running machines (that actually can - or already - execute VMs in the cloud)

#### I have a rapid energy metering session and the measurements seem to be off (e.g. the total consumption is reported to be 0).
- The [`EnergyMeter`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/energy/EnergyMeter.java)`.getTotalConsumption()` function is intended to be used to poll the energy readings in the middle of the metering session. This function however only reports the metering results that happened by the time of the last energy reading (which is dependent on the metering interval one sets when starts the metering session).
- If there is a need for a more precise reading, the up to date reading can be collected only after stopping the metering session. Without stopping the metering there is always a chance to have a less accurate energy report because of the time spent since the last meter reading.
- If the metering interval is longer the energy metering session's total duration, then without stopping the meter, the totalconsumption will report 0 W*(ticks).

#### How does one define a recurring event in DISSECT-CF?
- Create a subclass of [`Timed`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/Timed.java)
- Implement the function `tick()` - in the implementation show what to do on one occasion of the recurring action (to help some temporal behavior the tick function delivers the simulation time at which the function was called)
- Make sure your object from the subclass calls the `Timed.subscribe()` function with the recurrence interval.
- To cancel the future recurrence of the events call `Timed.unsubscribe()`.
  - Keep in mind: if you don't call unsubscribe for some of your events, then the `Timed.simulateUntilLastEvent()` function will do an "infinite" loop. Thus if you don't unsubscribe it is advised to either use direct time control with the function `Timed.fire` or `Timed.simulateUntil()`.

#### How does DISSECT-CF represent compute tasks?
- Compute tasks are using the unified resource sharing foundation of the simulator, thus they are represented as [`ResourceConsumption`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/resourcemodel/ResourceConsumption.java) objects.

#### Is there a way to know all compute tasks associated with a specific VM?
- The VM maintains this list in its `underProcessing` member. This is an unmodifiable list just for observation. For modification you must use the method's in [`ResourceSpreader`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/resourcemodel/ResourceSpreader.java).

#### When a [`ResourceConsumption`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/resourcemodel/ResourceConsumption.java) is constructed for compute tasks in the [`VirtualMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/VirtualMachine.java)`.newComputeTask()` function, what will be the provider and consumer roles?
- The VM will consume the PMs resources (thus the PM will act as the provider)

#### How to determine on what PM (and what fraction of it) a virtual machine is running on?
- The [`VirtualMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/VirtualMachine.java)`.getResourceAllocation()` function lets you know both the host of the VM and the resources allocated to the VM.
- If the above function returns `null`, then the VM is not yet scheduled to run on any PM.

#### How to allocate resources to a virtual machine?
- By requesting it on a [`PhysicalMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/PhysicalMachine.java) or [`IaaSService`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/IaaSService.java) (see the function `requestVM` function).
- By allocating resources for the VM via the `PhysicalMachine.allocateResources` function, then deploying the VM on the PM which returned with a not `null` resource allocation for the VM.

#### Newly added compute tasks are not visible in the VM's `underprocessing` list, why?
- The simulator applies a two phased addition operation:
  1. the new tasks arrive to a temporary list.
  2. then this temporary list is added to the main `underprocessing` list once the [`ResourceSpreader`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/resourcemodel/ResourceSpreader.java) behind the VM receives a timing event.
- Thus there are only three reasons possible behind not having a task in the list:
  - not a single timing event - see [`Timed`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/Timed.java)`.fire()` - has been spent since the new task function call
  - the compute task has already completed (i.e., it took less than a single tick to process it)
  - the VM or its hosting PM is not in the state of accepting tasks, and there was no [`ResourceConsumption`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/resourcemodel/ResourceConsumption.java) created for the task (i.e., a `null` was returned by the [`VirtualMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/VirtualMachine.java)`.newComputeTask` function.

#### How one create an underprovisioned PM?
- The way allocations work, the PM will not allow to allocate more resources than it has by default.
- If you want to make sure a PM allows more resources to be allocated than it has, then you have to specify in your allocation's [`ResourceConstraints`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/ResourceConstraints.java) object that your request for processing power is just the minimum you would need.
- This way, the VM will see a much larger allocation than the PM is actually doing for the VM.

#### What is the time unit used by component _X_ in the simulator?
- The simulator does not need to be informed of the time units you apply. Whenever a component is used you must make sure you communicate to it with the same time unit in mind that you used with the rest of the components in your simulation. (e.g. if you apply 1 ms as your time base, then you have to specify the processing capabilities of a PM in instructions/ms, and your network nodes in bytes/ms).
- this technique ensures that the simulator does not have to convert time units during its operations, and thus offers a little performance edge.

#### Where does one find the default scheduler implementations of the simulator?
- For VM schedulers in the following package: [`hu.mta.sztaki.lpds.cloud.simulator.iaas.vmscheduling`](https://github.com/kecskemeti/dissect-cf/tree/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/vmscheduling)
- For PM schedulers in the following package: [`hu.mta.sztaki.lpds.cloud.simulator.iaas.pmscheduling`](https://github.com/kecskemeti/dissect-cf/tree/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/pmscheduling)

#### What if I want to implement a VM scheduler that reacts to the changes in free capacities of the PMs in a cloud?
- you should have a listener on free capacity change events in every running PM in the cloud (there is an example for this in the constructor of the `Scheduler` class.

#### How do I know the actual utilization level of a particular resource spreader (e.g. a [`PhysicalMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/PhysicalMachine.java))?
- you can call the [`ResourceSpreader`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/resourcemodel/ResourceSpreader.java)`.getTotalProcessed()` function in two time instances to determine the amount of processing done between the two instances
- you can then divide the acquired processing amount value by the duration between the time instances times `ResourceSpreader.getPerTickProcessingPower()`

#### How to determine the maximum possible level of underprovisioning on a [`PhysicalMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/PhysicalMachine.java))?
- ask for the VMs that are running on the PM (see the `PhysicalMachine.listVMs()` function)
- then iterate through the list and add the resources provisioned for the VM ([`VirtualMachine`](https://github.com/kecskemeti/dissect-cf/blob/master/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/iaas/VirtualMachine.java)`.getResourceAllocation()`)
- sum them and then you can compare them to the `PhysicalMachine.getCapacities()`

=====

### Generic setup questions

#### How do I set up DISSECT-CF's code in Eclipse?

##### Initial setup
1. fork DISSECT-CF in github
2. add your forked repository to your repositories view by cloning. In the URI you can specify your fork's uri received from its github page.
3. Once cloned, you should go for File/Import..., there you can select Existing maven projects.
4. In the popped up window pick the root folder to point to the cloned directory of DISSECT-CF (where the pom of the simulator is located)
5. Done.

##### Recommendations
- to ensure the tests are continuously evaluated you can install the infinitest plugin in eclipse.
- to compile and install through maven you have to right click on your project in package explorer and select run as... maven install.

