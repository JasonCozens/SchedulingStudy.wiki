# Scheduling Study

Scheduling is a common problem.
Some examples are:

* Warehouse Software
* Grocery Distribution
* Taxi Software
* Operating System Process Scheduling
* Production Systems
* JIT Just in Time

Though these are all scheduling problems their characteristics vary.

## Objects of this Study

One of the main objects of this study is to look at how we can use continuous integration
during development.
We want to go from one version of the system to another with a minimum of loss of data.

## Job Class 1

We start by looking at a Job.
With Job Class 1 we define the following:

* A Job is the smallest unit of work.
* A Job Always Starts at <code>Pending</code>
* All Jobs go through the states: <code>Pending -> In Progress -> Complete</code>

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

### Job Factory

```python
    jobFactory = JobFactory()
    while True:
        job = jobFactory.Create()
        if resource.Free:
            resource.Process(job)
```

## Job State Transition Diagram 2

* <code>Pending</code>
 * <code>-> In Progress</code>
 * <code>-> Cancelled</code>
* <code>In Progress</code>
 * <code>-> Complete</code>
* <code>Complete</code>
* <code>Cancelled</code>