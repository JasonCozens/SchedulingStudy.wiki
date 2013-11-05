# Scheduling Study

Scheduling is a common problem.
There are many different types of schedulers.

* Warehouse Software
* Grocery Distribution
* Taxi Software
* Operating System Process Scheduling
* Production Systems
* JIT Just in Time

## Job Class 1

* A Job is the smallest unit of work.
* A Job Always Starts at <code>Pending</code>

The first job is simple:

```text
    Pending -> In Progress -> Complete
```
### State Transition Diagram 1

* <code>Pending</code>
 * <code>-> In Progress</code>
* <code>In Progress</code>
 * <code>-> Complete</code>
* <code>Complete</code>

## Job State Transition Diagram 2

* <code>Pending</code>
 * <code>-> In Progress</code>
 * <code>-> Cancelled</code>
* <code>In Progress</code>
 * <code>-> Complete</code>
* <code>Complete</code>
* <code>Cancelled</code>