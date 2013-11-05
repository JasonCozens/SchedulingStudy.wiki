* A Job is the smallest unit of work.
* A Job Always Starts at <code>Pending</code>

## Job Class 1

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