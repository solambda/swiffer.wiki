Welcome to the swiffer wiki!

# Getting Started

Maven: TODO

Create tasks:

Create a decider:

Start your workflow

# Features
* 

# User guide

You have to define several things:
* Activity definitions: used to reference the task in deciders and workers, and to automatically register the activity type in AWS SWF
* Activity executor: the job that is going to be done by a scheduled activity
* Worker: a poller that is going to poll for activity tasks, and invoke activity worker
* Decider defintions: the logic and workflow that schedule tasks, start timers, etc.

## Activity definitions

You can define activities on java methods but it is not recommended because you will not be able to reuse the definition in the decider side:
```java
@ActivityType(name = PARSE_INTEGER_TASK_NAME, version = PARSE_INTEGER_TASK_VERSION)
public Integer parseInteger(String input){
//...
}
```

It is preferred to define activites as dedicated interfaces, so that you can share that definition in deciders:
```java
@ActivityType(name = PARSE_INTEGER_TASK_NAME, version = PARSE_INTEGER_TASK_VERSION)
public static interface ParseInteger{
//...
}
```

Or even by defining annotations:
```java
@ActivityType(name = Constants.PARSE_INTEGER_TASK_NAME, version = Constants.PARSE_INTEGER_TASK_VERSION)
public static @interface ParseInteger {
///
}
```

### timeouts
TODO
### input/outputs
TODO
### tasklist 
TODO

## Activity Executor

The executor is the code that is executed when an ActivityTask is polled from the task list.
You define executors by using the @Executor annotation:
```java
@Executor(activity = ParseInteger.class)
public Integer parseInteger(final String input) {
	// ...return null;
}
```



## Decider
## External

This API allows a client to externally:

- start a new workflow:
```java
new WorkflowExecution.Builder(DOMAIN, WF_TYPE).forId("business-case-1").start("input")
```
other attibutes:
-- childpolicy, executionStartToCloseTimeout, lambdaRole, taglist, tasklist, taskprioritu, taskStartToCloseTimeout

- send a signal to an existing workflow:
```java
new WorkflowExecution.Builder().forId("business-case-1").sendSignal("signalName","input")
```

- request a workflow cancellation:
```java
new WorkflowExecution.Builder().forId("business-case-1").requestCancellation()
```

```java
new WorkflowExecution.Builder().forId("business-case-1").isStarted()
```

- abort a workflow (should be use only for testing purpose, never in production code)
```java
new WorkflowExecution.Builder().forId("").terminate()
```

Common attributes in external API:
- domain [required]
- client [required]
- 
## Configuration
## HighLevel features

## Create Activity tasks

