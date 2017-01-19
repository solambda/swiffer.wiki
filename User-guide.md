# Installation

TODO

# Overview 

Defining a workflow in AWS SWF is done in 4 steps:

* The **Activity definitions**: provide a common naming for activities between worker and decider, 
and allow automatic registration in AWS SWF
* **Activity executors**: implementations of activities
* **Worker**: polls for activity tasks, and invoke **activity executors**
* **Workflow template**: listens to workflow events and makes decisions based on business logic.  **This is the big part !**
* **Workflow poller**: polls for decision tasks, and delegate decision making to the **worflow template**
* **External API**: to manage workflow executions from outside (start and signals)

The library provide also:
* testing utilities 
* monitoring utilities

# Activity type definitions

Defining activity type allows the library to **automatically register the activity types** for you (and do a bunch of config-time checkin also).   
The registration is done at configuration time, when you launch Worker or Decider pollers.

You define your activities either:

- by **marker interfaces**:
```java
@ActivityType(name = PARSE_INTEGER_TASK_NAME, version = PARSE_INTEGER_TASK_VERSION)
public static interface ParseInteger{
//...
}
```

- or by **annotations**:
```java
@ActivityType(name = PARSE_INTEGER_TASK_NAME, version = PARSE_INTEGER_TASK_VERSION)
public static @interface ParseInteger {
///
}
```

- TODO or **directly on java methods**, but it is not recommended because you will not be able to reuse the definition in the decider side:
```java
@ActivityType(name = PARSE_INTEGER_TASK_NAME, version = PARSE_INTEGER_TASK_VERSION)
public Integer parseInteger(String input){
//...
}
```

- TODO other attributes:
 - `defaultTaskList`
 - `defaultTaskScheduleToCloseTimeout`: unlimited by default, or duration
 - `defaultTaskScheduleToStartTimeout`: unlimited by default, or duration
 - `defaultTaskStartToCloseTimeout`: unlimited by default, or duration
 - can define custom serializer/unserializer for input & output
 - define input/output classes for config time checking


# Activity Executor

- An **executor** is the code that is executed when an **activity task** is polled from a **task list**.  
Registration of the executors are done when you configure the Worker poller.

- You define an executor using the `@Executor` annotation:
```java
@Executor(activity = ParseInteger.class)
public Integer parseInteger(final String input) {
	// ...return null;
}
```

- The `input` parameter is filled with the input provided by the decider when the activity was scheduled. 
If a non-String class is used, the **default deserializer** will be used for deserialization.
- The value returned by the activity method is passed as the `result` attribute of a RespondActivityTaskCompleted result (result=32768), 
and will be available in the Decider. The **default serializer** is used to serialize the object.
- If a method returns `void`, no output will be send to the RespondActivityTaskCompleted.
- If the method throws an `Exception`, it is automatically handled and converted into a RespondActivityTaskFailed action.  
- If the duration of the method execution is longer than the timeouts defined for that activity, the normal AWS SWF timeout will occur.
- TODO a custom deserializer can be defined for the input
- TODO a custom serializer can be defined for the output
- TODO the way the exception is turned into TaskFailed attributes can be customized (reason 256,details 32768)
- TODO you can retrieve the **task context** to get more information:
```java
@Executor(activity = ParseInteger.class)
public Integer parseInteger(final String input, TaskContext context) {
	//context.getWorkflowType();
	//context.getWorfklowHistory();
	//context.getActivityId();
	//context.getControl();
	
}
```
- TODO you can retrieve the **state** of the workflow:
```java
@Executor(activity = ParseInteger.class)
public Integer parseInteger(final String input, @GetState MyWorkflowState currentState) {
	//context.getWorkflowType();
	
}
```
- TODO Long running tasks: Heartbeat and task cancellation

# Worker

- A Worker is a poller that polls a task list, a registry of task executor, a router that map a an activity task to an executor.
- Thos 3 aspects may be fully configured.

```java
final AmazonSimpleWorkflow amazonSimpleWorkflow = ...;//provide the AWS API client.
final Worker worker = new Worker.Builder()
		.client(amazonSimpleWorkflow)//AWS client
		.domain(DOMAIN_NAME)//name of the domain containing the taskList to be polled, and in which to register ActivityTypes
		.taskList("myTaskList")//l=256, tasklist to be polled, must be shared with the decider scheduling tasks;
		.identity("myWorker")//optional l=256, name of the worker, will be store in ActivityTaskStarted events after polling the activity tasks
		.with(new ClassContainingMethodsAnnotatedWithExecutor(), new AnotherClassContainingMethodsAnnotatedWithExecutor())
		.build();
worker.start();// non-blocking methods that start polling
worker.stop();// non-blocking
```

- by default, the poller is executing activity tasks in an asynchronous way, 
meaning that the poller will not wait one task to be done before polling a new task.  
TODO You can provide you own executorService to customize the invokation of activity executors.


# Workflow template


## General syntax

You react to events by annotating a method with a provided `@On...` annotation.  
The method can take arbitrary arguments depending on the type of event.


```java
	@On<<EventHappened>>(annotationAttributes)
	public void onBusinessEvent(Decisions decideTo, otherMethodParameters){
		//make decisions
		decideTo.scheduleTask(ParseInteger.class).withInput("").and()
			.startTimer("myTimer",50, SECONDS);
	}
```

Common method arguments:
- low-level event attributes
- low-level event class
- DecisionContext
- state
- Decisions: an helper object to create decisions

Return type:
- void
- a list, iterable or array of `Decision`s: it is an alternative to get the Decisions object in parameters
- any other type of object will be used to register the `state` of the workflow (see state management section)

Exceptions in decider should be avoided: 
TODO will lead to a fatal error!

   * listening to workflow events
    *  doing workflow business logic
    * making decisions 

## Listening to events

- **ActivityTaskCompleted**
```java
	@OnActivityTaskCompleted(activity=ParseInteger.class)
	public void onParseInteger(Integer output, Decisions decideTo){
		
	}
```


- **ActivityTaskFailed**
```java
	@OnActivityTaskFailed(activity=ParseInteger.class)
	public void onParseInteger(String reason, String details, Decisions decideTo){
		
	}
```

- **TimerFired**
```java
	@OnTimerFired("cartExpired")
	public void onCartExpired(@Nullable String control, Decisions decideTo){
		
	}
```

- **WorkflowExecutionStarted**
```java
	@OnWorkflowExecutionStarted
	public void onStart(@Nullable String input){
		
	}
```

- **WorkflowExecutionSignaled**
Notes: signal can be sent from externally, or from another workflow (even from the same?)
```java
	@OnSignalReceived("signalName")
	public void onSOSReceivedFromCustomerSupport(@Nullable String input){
		
	}
```


- **Other events (TODO)**:

 - Activity events:  
   - ActivityTaskTimedOut: The activity task timed out.
    - ActivityTaskCancelRequested TODO
    - ActivityTaskCanceled TODO
    - ActivityTaskScheduled TODO
    - ActivityTaskStarted TODO
    - StartActivityTaskFailed
    - ScheduleActivityTaskFailed
    - RequestCancelActivityTaskFailed

 - Timer events:
   - TimerCanceled
    - TimerStarted
    - StartTimerFailed
    - CancelTimerFailed

 - Worfklow execution events:
   - WorkflowExecutionCanceled: The workflow execution was successfully canceled and closed.
    - WorkflowExecutionCompleted: The workflow execution was closed due to successful completion.
    - WorkflowExecutionContinuedAsNew: The workflow execution was closed and a new execution of the same type was created with the same workflowId.
    - WorkflowExecutionTerminated: The workflow execution was terminated.
    - WorkflowExecutionCancelRequested: A request to cancel this workflow execution was made.
    - WorkflowExecutionTimedOut: The workflow execution was closed because a time out was exceeded.
    - WorkflowExecutionFailed: The workflow execution closed due to a failure.
    - CancelWorkflowExecutionFailed: A request to cancel a workflow execution failed.
    - CompleteWorkflowExecutionFailed: The workflow execution failed to complete.
    - ContinueAsNewWorkflowExecutionFailed: The workflow execution failed to complete after being continued as a new workflow execution.
    - FailWorkflowExecutionFailed: A request to mark a workflow execution as failed, itself failed.

 - Child workflow events:
   - StartChildWorkflowExecutionInitiated: A request was made to start a child workflow execution.
    - ChildWorkflowExecutionCanceled: A child workflow execution, started by this workflow execution, was canceled and closed.
    - ChildWorkflowExecutionCompleted: A child workflow execution, started by this workflow execution, completed successfully and was closed.
    - ChildWorkflowExecutionFailed: A child workflow execution, started by this workflow execution, failed to complete successfully and was closed.
    - ChildWorkflowExecutionStarted: A child workflow execution was successfully started.
    - ChildWorkflowExecutionTerminated: A child workflow execution, started by this workflow execution, was terminated.
    - ChildWorkflowExecutionTimedOut: A child workflow execution, started by this workflow execution, timed out and was closed.
    - StartChildWorkflowExecutionFailed: Failed to process StartChildWorkflowExecution decision. This happens when the decision is not configured properly, for example the workflow type specified is not registered.

 - External workflow events:
   - ExternalWorkflowExecutionCancelRequested: Request to cancel an external workflow execution was successfully delivered to the target execution.
    - ExternalWorkflowExecutionSignaled: A signal, requested by this workflow execution, was successfully delivered to the target external workflow execution.
    - RequestCancelExternalWorkflowExecutionInitiated: A request was made to request the cancellation of an external workflow execution.
    - SignalExternalWorkflowExecutionInitiated: A request to signal an external workflow was made.
    - RequestCancelExternalWorkflowExecutionFailed: Request to cancel an external workflow execution failed.
    - SignalExternalWorkflowExecutionFailed: The request to signal an external workflow execution failed.

 - DecisionTask events:
   - DecisionTaskCompleted: The decider successfully completed a decision task by calling RespondDecisionTaskCompleted.
    - DecisionTaskScheduled: A decision task was scheduled for the workflow execution.
    - DecisionTaskStarted: The decision task was dispatched to a decider.
    - DecisionTaskTimedOut: The decision task timed out.

 - Marker events:
   - MarkerRecorded
    - RecordMarkerFailed


## Making decisions

In event handlers, you are going to make decisions.

- Close the workflow

```java
		//complete
		decideTo.completeWorkflow();
		decideTo.completeWorkflow("details");// 32768
		decideTo.completeWorkflow(anyObject);// 32768

		// cancel 
		decideTo.cancelWorkflow();
		decideTo.cancelWorkflow("details");// 32768
		decideTo.cancelWorkflow(anyObject);// 32768

		// fail
		decideTo.failWorkflow();
		decideTo.failWorkflow("reason");// 256
		decideTo.failWorkflow("reason", "details");// 256, 32768
		decideTo.failWorkflow(exception);// exception.getMessage() in 256 and stack trace in 32768
		decideTo.failWorkflow(anyObject);// 32768
		decideTo.failWorkflow("reason", anyObject);// 256, 32768
```

- Schedule activities

```java 
		decideTo.scheduleActivityTask(ParseInteger.class, "activityId");
		decideTo.scheduleActivityTask(ParseInteger.class, "activityId", options);
		decideTo.scheduleActivityTask(ParseInteger.class, "activityId", "input", options);
```

where `options` are:
```java 
	final ActivityOptions options = ActivityOptions
				.scheduleToCloseTimeout(Duration.ofHours(1))
				.scheduleToStartTimeout(Duration.ofSeconds(30))
				.startToCloseTimeout(Duration.ofSeconds(1))
				.heartbeatTimeout(Duration.ofSeconds(1))
				.taskPriority(12)
				.taskList("tasklistname");
				//.control(anyObjectOrString);(should never be used, reserved for internal future usage)
				//TODO (Impl Notes: use Failfast github lib)
				//.retryPolicy(Retry.backoff(1,5))
				//.retryPolicyOnFailure()
				//.retryPolicyOnTimeout()
```

- Start children workflows

```java 
		// start child workflow
		decideTo.startChildWorkflow(AnotherWorkflowType.class, "workflowId");
		decideTo.startChildWorkflow(AnotherWorkflowType.class, "workflowId", options);
		decideTo.startChildWorkflow(AnotherWorkflowType.class, "workflowId", "input");
		decideTo.startChildWorkflow(AnotherWorkflowType.class, "workflowId", "input", options);
		decideTo.startChildWorkflow(AnotherWorkflowType.class, "workflowId", anyInputObject);
		decideTo.startChildWorkflow(AnotherWorkflowType.class, "workflowId", anyInputObject, options);
		
		
		final WorkflowOptions options = WorkflowOptions.workflowMaxDuration(Duration.ofHours(1))
				.decisionMaxDuration(Duration.ofSeconds(30))
				.taskPriority(12)
				.taskList("tasklistname")
				.tags("a", "b", "c", "d", "e")
				.lambdaRole("")
				.control(32768)
				.childPolicy("enum of TERMINATE|REQUEST_CANCEL|ABANDON");
```

- Start and cancel timers

```java 
		// start simple timers
		decideTo.startTimer("timerId", Duration.ofDays(4));// one year max ?
		decideTo.startTimer("timerId", Duration.ofDays(4), "control32768");
		decideTo.startTimer("timerId", Duration.ofDays(4), anyObject);
		
		//start repeating timers
		decideTo.startTimer("timerId", Cron.of("0 0 10 ? * MON")); //	Fire at 10:00 AM every Monday every month
		
		//cancel
		decideTo.cancelTimer("timerId");

```

- Record markers

```java

		decideTo.recordMarker("markerName");// 256
		decideTo.recordMarker("markerName", "details");// 256, 32768
		decideTo.recordMarker("markerName", anyObject);// 256, 32768
```


- TODO

```java
		// TODO: decideTo.signalExternalWorkflowExecution("workflowId, ?runId,
		// signalName, input, control):
		// TODO: decideTo.continueAsNewWorkflow();
		// TODO: decideTo.requestCancelActivityTask(activityId )
		// TODO: decideTo.requestCancelExternalWorkflowExecution("workflowId",
		// ?"runId", ?"control) 256, 64, 32768

		// highlevel

```

## Default decisions, default behaviors, default event handlers

There are some opinionated defaults provided out-of-the-box.

### Retries

- any failed or timed-out activity tasks is retried
- the RetryPolicy is infinite with an exponantial backoff limited to n sec delay
- TODO: the max delay is computed on what ?
- if you provide you own ActivityTaskFailed event handler, there will be no retry
- TODO to change the default RetryPolicy, just do it at scheduletime
- to prevent any default retry, just provide a ActivityTaskFailed handler
 
		
### HighLevel patterns
- TODO schedule after unless

### State management

- TODO: passing decision context to event handlers
- TODO: passing State to event handlers
Implementation notes: 
- state put on DecisionTaskCompletedEvent, as ExecutionContext attribute, or in Markers ?
- @GetState
what if the state is more than 32k chars ? 

 
 
### DRAFT NOTES
operations to look for:
TODO: register workflow type
##other attributes

- domain: "string",
- name: "string",
- version: "string"

- defaultChildPolicy: "string", TODO see child workflows
- defaultExecutionStartToCloseTimeout: "string", (timeout for the entire WF or sub WF)
- defaultLambdaRole: "string",
- defaultTaskList: for decision tasks, can be overriden when starting WF or subWF
- defaultTaskPriority: "string",
- defaultTaskStartToCloseTimeout: "string", for task timeouts
- description: "string",l=1024

TODO: poll for decision tasks
TODO: respond decision tasks

## Decider poller

TODO

# External API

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

# Spring

The library does not depend on Spring.  
TODO: provide an extra module that provide Spring magic auto configure boilerplate (BeanPostProcessors, etc.)

