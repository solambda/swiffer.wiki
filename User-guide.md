Table of Contents
================= 
- [Installation](#installation)
- [Overview](#overview)
- [Definitions](#definitions)
- [Activity Executors](#activity-executors)
- [Worker](#worker-poller)
- [Decider](#decider-poller)
- [Workflow template](#workflow-template)
 - [Event handlers](#event-handlers-general-documentation)
 - [Specific events](#handling-specific-events)
 - [Global type events](#handling-all-events-of-a-certain-type)
 - [Making decisions](#making-decisions)
 - [Automatic retries on activity failures](#automatic-retries-on-activity-failures)
 - [State management](#state-management)
 - [High level patterns](#high-level-patterns)
- [External API](#external-api) 

  
# Installation


## Prerequisites

- get an AWS account
- get API key and secret
- configure your environment with credentials (http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-quick-configuration)


## Maven
Add the Swiffer dependency:
```xml
<dependency>
  <groupId>com.solambda.aws.swiffer</groupId>
  <artifactId>swiffer-api</artifactId>
  <version>0.0.1-SNAPSHOT</version>
</dependency>
```


# Overview 

Swiffer aims to provide a simple but powerful API to implement and use the 3 main actors 
in AWS SWF (http://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-dev-actors.html).

You are going to:
* define **ActivityTypes** and at least one **WorkflowType**
* write activity implementations (**activity executors**) 
* launch an ActivityTask poller (the **worker**).
* write the business logic as event handlers (the **workflow**)
* launch a DecisionTask poller (the **decider**)
* start, stop and send signal to workflows from outside using the **External API**

The library provide also:
* testing utilities 
* monitoring utilities

# Definitions

ActivityTypes will be used to implement activities, and to schedule them in the decider,
whereas WorkflowType is used to implement the workflow template, and to start it from the external API.

## Activity types

You define your activities by defining **marker interfaces**:
```java
@ActivityType(name = "ProcessBankAccountTransfer", version = "1")
public static interface ProcessBankAccountTransfer{
//...
}
```

You can define default options for the activity type. 
Refer to the @ActivityType annotation javadoc for more informations.
```java
	@ActivityType(name = "some-activity", version = "1",
			defaultTaskList="my-task-list",
			defaultTaskStartToCloseTimeout = 500,
			defaultTaskScheduleToStartTimeout = 500,
			defaultTaskPriority = 0,
			defaultTaskScheduleToCloseTimeout = 500,
			defaultTaskHeartbeatTimeout = 500,
			description="my description (could be reserved for internal usage)")
	@Retention(RetentionPolicy.RUNTIME)
	public static @interface SomeActivity {

	}
```
- TODO other attributes:
 - can define custom serializer/unserializer for input & output
 - define input/output classes for config time checking

## Workflow types 

Workflow types are defined using annotations:

```java
@WorkflowType(name="WithdrawMoneyWorkflow",version="1")
@Retention(RetentionPolicy.RUNTIME)
public @interface WithdrawMoneyWorkflow {
}
```

Default options can be specified here: 
```java
	@WorkflowType(name = "WithdrawMoneyWorkflow", version = "2",
			defaultExecutionStartToCloseTimeout = 1000,
			defaultTaskStartToCloseTimeout = 500,
			defaultChildPolicy = ChildPolicy.REQUEST_CANCEL,
			defaultLambdaRole = "lambda-role",
			defaultTaskList = "some-task-list-name",
			defaultTaskPriority = 10,
			description = MY_WORKFLOW_DESCRIPTION)
	@Retention(RetentionPolicy.RUNTIME)
	public static @interface WithdrawMoneyWorkflow {

	}
```


# Activity Executors

- An **executor** is the code that is executed when an **activity task** is polled from a **task list**.  

- You define an executor using the `@Executor` annotation on a method:
```java
public class SomeActivityExecutors {
	@Executor(activity = ProcessBankAccountTransfer.class)
	public TransferResult processBankAccountTransfer(final AccountTransferParameters params) {
		// ...do the transfer;
	}
}
```
- the method must be public
- A parameter of any type is set with the input provided by the decider when the activity was scheduled. 
- The value returned by the activity method is passed as the `result` attribute of a RespondActivityTaskCompleted result (result=32768), 
and will be available in the Decider in the `OnActivityCompleted` handler. 
- If the method returns `void`, no output will be sent back.
- If the method throws an `Exception`, 
it is automatically handled and converted into a RespondActivityTaskFailed action, 
resulting in a OnActivityFailed event on the decider side.
- Failed activities are retried automatically with an exponential backoff retry policy. 
This behavior can be changed. 
- If the duration of the method execution is longer than 
the timeouts defined for that activity, a AWS SWF timeout will occur, 
resulting in a OnActivityTimeout event on the decider side.
- Serialization of the input and deserialization of the output are done with the **default deserializer** and the **default serializer**,
which is a Jackson ObjectMapper. 
 - TODO default serializers can be customized when creating the Swiffer client. 
 - TODO customization possible in the ActivityType annotation 
 - TODO it can also be customized for that particular method (activity type), in the parameters.
 - TODO a custom deserializer can be defined for the input
 - TODO a custom serializer can be defined for the output
- TODO the way the exception is turned into OnActivityFailed attributes can be customized (reason 256,details 32768)
- TODO you can retrieve the **task context** to get more information
```java
@Executor(activity = ProcessBankAccountTransfer.class)
public TransferResult processBankAccountTransfer(final AccountTransferParameters input, ActivityTaskContext context) {
	//context.getWorkflowType();
	//context.getWorfklowHistory();
	//context.getActivityId();
	//context.getControl();
}
```
- TODO you can retrieve the **state** of the workflow:
```java
@Executor(activity = ProcessBankAccountTransfer.class)
public TransferResult processBankAccountTransfer(final AccountTransferParameters input, @GetState MyWorkflowState currentState) {
	//use the currentState to get more information
	
}
```
- TODO Long running tasks: Heartbeat and task cancellation

# Worker (poller)

- A Worker has 3 responsabilities:
 - it automatically registers the activity types in AWS SWF
 - it polls one (or several) task list(s) to get activity tasks
 - it delegates the execution of activity tasks to activity executors
 
- Those 3 aspects may be fully configured.

```java
final AmazonSimpleWorkflow amazonSimpleWorkflow = ...;//provide the AWS API client.
final String domainName = "myDomain";//name of the domain containing the taskList to be polled, and in which to register ActivityTypes
final Swiffer swiffer = new Swiffer(amazonSimpleWorkflow, domainName);//Will fail if the domain does not exist
final Worker worker = swiffer.newWorkerBuilder()
		.taskList("myTaskList")//l=256, tasklist to be polled, must be shared with the decider scheduling tasks;
		.identity("myWorker")//optional l=256, name of the worker, will be store in ActivityTaskStarted events after polling the activity tasks
		.executors(new SomeActivityExecutors(), new AnotherClassContainingMethodsAnnotatedWithExecutor())
		.build();
worker.start();// non-blocking methods that start polling and executing activity tasks
worker.stop();// non-blocking
```

- by default, the poller is executing activity tasks in an asynchronous way, 
meaning that the poller will not wait one task to be done before polling a new task.  
TODO You can provide you own executorService to customize the invokation of activity executors.
- swiffer can be provided custom serializer/unserializer


# Decider poller

- A Decider has 3 responsabilities:
 - it automatically registers the workflow type in AWS SWF
 - it polls one (or several) task list(s) to get decision tasks
 - it delegates the execution of decision tasks to the workflow template
 
- Those 3 aspects may be fully configured.

```java
final AmazonSimpleWorkflow amazonSimpleWorkflow = ...;//provide the AWS API client.
final String domainName = "myDomain";//name of the domain containing the taskList to be polled, and in which to register WorkflowType
final Swiffer swiffer = new Swiffer(amazonSimpleWorkflow, domainName);//Will fail if the domain does not exist
final Decider decider = swiffer.newDeciderBuilder()
		.decisionTaskList("myDecisionTaskList")//l=256, tasklist to be polled for decision tasks; can be overriden when starting a workflow
		.activityTaskList("myActivityTaskList")//optional, tasklist to be used when scheduling activity tasks
		.identity("myWorker")//optional l=256, name of the worker, will be store in ActivityTaskStarted events after polling the activity tasks
		.workflow(new WithdrawMoneyWorkflow())
		.build();
decider.start();// non-blocking methods that start polling and executing activity tasks
decider.stop();// non-blocking
```

- by default, the poller is executing decision tasks in an synchronous way, 
meaning that the poller will wait one decision task to be done before polling a new task.  
TODO You can provide you own executorService to customize the invokation of workflow template.
- swiffer can be provided custom serializer/unserializer

# Workflow template

The workflow template is the heart of the workflow.
A workflow template listens to workflow events (e.g: workflow started, activity completed, signal received, etc.)
and react to them by making decisions based on business rules.

```java
	@WithdrawMoneyWorkflow
	public class WithdrawMoneyWorkflow {
		/**
		  * @param accountId input of the workflow
		  * @param decideTo expressive decision builder
		  */
	  	@OnWorkflowStarted
	    public void onStart(WithdrawMoneyParameters parameters, Decisions decideTo){
	    	BankAccountId accountId = parameters.getAccount();
			decideTo.scheduleActivityTask(GetAccountBalance.class, accountId);
	    }
	    
	    @OnActivityCompleted(activity=GetAccountBalance.class)
		public void onAccountBalanceRetrieved(AccountBalance balance, @Input BankAccountId accountId, Decisions decideTo){
				if(balance.isNegative()){
					decideTo.failWorkflow("Insufficient funds", "current balance: " + balance.getAmount());
				} else {
					//... other decisions
				}
		}
	    
	}
```

## Event handlers general documentation

You listens to events by annotating a method with a provided `@On...` annotation.  
The method can take arbitrary arguments depending on the type of event.

- low-level event attributes, annotated (@Input, @Output, @Control, etc...)
- low-level Event object 
- DecisionContext object
- @GetState State object
- Decisions: an helper object to create decisions

Return type may:
- void
- a list, iterable or array of `Decision`s: it's an alternative way of making decisions
- any other type of object will be used to register the `state` of the workflow

Exceptions in decider should be avoided: 
TODO: investigate more on that topic, and provide convenient way of reacting.

Defining several times the same event handler on the same target is a fault. 
(for instance, defining several @OnActivityCompleted for the same activity is a fault).

Serialization/Deserialization of parameters or state object can be customized,
but will use by default use a Jackson object mapper.


## Handling specific events

- **OnActivityCompleted**
```java
	@OnActivityCompleted(activity=GetAccountBalance.class)
	public void balanceRetrieved(AccountBalance balance, Decisions decideTo){
		
	}
```


- **OnActivityFailed**
```java
	@OnActivityFailed(activity=GetAccountBalance.class)
	public void couldNotRetrieveBalance(Long scheduledEventId, ActivityTaskFailedContext context, Decisions decideTo){
        ...
        context.reason();  // reason for failure        
		context.details(); // details of failure
		...
	}
```

- **OnTimerFired**
```java
	@OnTimerFired("cartExpired")
	public void onCartExpired(String control, Decisions decideTo){
		
	}
```

- **OnWorkflowStarted**
```java
	@OnWorkflowStarted
	public void onStart(String input){
		
	}
```
Note: corresponds to the WorkflowExecutionStarted event.

- **OnSignalReceived**
Notes: signal can be sent from externally, or from another workflow (even from the same?)
```java
	@OnSignalReceived("signalName")
	public void onSomethingHappenedExternally(String input){
		
	}
```
Note: corresponds to the WorkflowExecutionSignaled event. See the external API for sending signals.


## Handling all events of a certain type

- You may want to listens for all events of a given type. 
In that case you use special identifiers:
- **OnActivityCompleted**
```java
	@OnActivityCompleted(activity=AllActivities.class)
	public void onParseIntegerDone(AccountBalance balance, Decisions decideTo){
		
	}
```
Listeners for all events of a type, are executed before specific listeners.





- **Other events (TODO: [complete mapping between SWF events and Swiffer annotations](Events-and-Handlers))**:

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
		decideTo.scheduleActivityTask(ParseInteger.class);
		decideTo.scheduleActivityTask(ParseInteger.class,options);
		decideTo.scheduleActivityTask(ParseInteger.class,"input", options);
		decideTo.scheduleActivityTask(ParseInteger.class, "activityId");
		decideTo.scheduleActivityTask(ParseInteger.class, "activityId", options);
		decideTo.scheduleActivityTask(ParseInteger.class, "activityId", "input", options);
```
Notes: "activityId" is required by SWF, but if it is omitted here, 
it will be computed by concatenating the activity type name, the version and a timestamp.
You may be interested in specifying your own id if you want to cancel this specific activity task later.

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
		// TODO: decideTo.requestCancelActivityTask(activityId)
		// TODO: decideTo.requestCancelExternalWorkflowExecution("workflowId",
		// ?"runId", ?"control) 256, 64, 32768

		// highlevel

```

## Automatic retries on activity failures
### Default behaviour
If activity task is failed or timed out then it will be automatically retried.
Time between attempts is increasing exponentially: starting from 5 seconds up to 1 hour, number of attempts is unlimited (until success).
### Customize retry behaviour
#### Retry policy  

Custom policy could be specified for automatic retry when decider is configured:
```java
RetryPolicy customRetryPolicy = new NoRetryPolicy();

decider = swiffer.newDeciderBuilder()
				...
				.globalRetryPolicy(customRetryPolicy)
				...
				.build();
```
Available policies:
 - **NoRetryPolicy**   
 with this policy activities will not be retried
 - **ConstantTimeRetryPolicy**  
 activities will be retried with constant time between attempts and specified number of retries (unlimited is supported)
 - **ExponentialRetryPolicy**  
activities will be retried with exponentially increasing time between attempts. Configurable by providing multiplication factor (also the first time interval), maximum time between attempts and maximum number of retry attempts (unlimited is supported)
   
Custom policies could be also created by implementing the interface ```RetryPolicy```.
   
#### Custom handler
It is possible to define custom handler for failed activity in workflow template with ```@OnActivityFailed```.
In this case activity will not be retried by default, but instead set of defined actions will be taken upon this event.
It is possible to retry activity in your custom handler:
- retry activity with global retry policy:
```java
@OnActivityFailed(activity = MyActivity.class)
public void onActivityFailed(Long scheduledEventId, ActivityTaskFailedContext context, Decisions decideTo) {
    ...
    decideTo.retryActivity(scheduledEventId, context);
    ...
}
```

- retry activity with custom retry policy:
```java
@OnActivityFailed(activity = MyActivity.class)
public void onActivityFailed(Long scheduledEventId, ActivityTaskFailedContext context, Decisions decideTo) {
    ...
    RetryPolicy customRetryPolicy = new ConstantTimeRetryPolicy(Duration.ofSeconds(100));
    decideTo.retryActivity(scheduledEventId, context, customRetryPolicy);
    ...
}
```
Parameters ```scheduledEventId``` and ```ActivityTaskFailedContext``` are provided for methods annotated with [```@OnActivityFailed```](User-guide#handling-specific-events)

TODO
- customize the behavior on all TaskFailed, TaskTimedOut
- customize the behavior on specific TaskFailed, TaskTimedOut
- provide a retryTask decision (which is a convenient way of implementing the retry feature: timer+schedule)
- TODO: the max delay is computed on what ?
- TODO to change the default RetryPolicy, just do it at scheduled time ?

## State management

- TODO: passing decision context to event handlers
- TODO: passing State to event handlers
Implementation notes: 
- state put on DecisionTaskCompletedEvent, as ExecutionContext attribute, or in Markers ?
- @GetState
what if the state is more than 32k chars ? 
- retrieving info from task
- put big info into S3 or other...
		
## High Level patterns
- TODO schedule TASK after DELAY unless SIGNAL
- TODO on SIGNAL schedule Task 
 
### DRAFT NOTES
TODO: define WorkflowType somewhere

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

# External API

This API allows a client to externally manage a workflow execution:

- start a new workflow:
```java
Swiffer swiffer = new Swiffer(awsSwfClient, domainName);
swiffer.startWorkflow(WithdrawMoneyWorkflow.class, "workflowId");
swiffer.startWorkflow(WithdrawMoneyWorkflow.class, "workflowId", anyInputObject);
swiffer.startWorkflow(WithdrawMoneyWorkflow.class, "workflowId", options);
swiffer.startWorkflow(WithdrawMoneyWorkflow.class, "workflowId", anyInputObject, options);
```
- Notes:
 - the specified `workflowType` class must be 
 an interface annotated with `WorkflowType` annotation (see  [Definitions](User-guide#definitions))
 - the `input` parameter can be any object.
Jackson serialization is used by default 
but it can be customized with your own serializer (TODO).
 - the `options` are: 
```java 
	final WorkflowOptions options = new WorkflowOptions()
				.workflowStartToCloseTimeout(Duration.ofHours(24)) // workflow timeouts after 24 hours
				.decisionStartToCloseTimeout(Duration.ofMinutes(10)) // any decision task timeouts after 10 minutes
				.heartbeatTimeout(Duration.ofSeconds(1))
				.taskPriority(12)
				.taskList("tasklistname");
				//.control(anyObjectOrString);(should never be used, reserved for internal future usage)
				//TODO (Impl Notes: use Failfast github lib)
				//.retryPolicy(Retry.backoff(1,5))
				//.retryPolicyOnFailure()
				//.retryPolicyOnTimeout()
```
 

**TODO other attibutes:**
*childpolicy, executionStartToCloseTimeout, lambdaRole, taglist, tasklist, taskprioritu, taskStartToCloseTimeout*

- send a signal to an existing workflow:
```java 
Swiffer swiffer = new Swiffer(awsSwfClient, domainName);
swiffer.sendSignalToWorkflow("workflowId", "signalName256");
swiffer.sendSignalToWorkflow("workflowId", "signalName256", "input32768");
swiffer.sendSignalToWorkflow("workflowId", "signalName256", anyObject);
```

- request a workflow cancellation:
```java
Swiffer swiffer = new Swiffer(awsSwfClient, domainName);
swiffer.cancelWorkflow("workflowId");
```

- abort a workflow (should be use only for testing purpose, never in production code)
```java
Swiffer swiffer = new Swiffer(awsSwfClient, domainName);
swiffer.terminateWorkflow("workflowId");
swiffer.terminateWorkflow("workflowId", childPolicy);
```

# Administration 

(DRAFT): special signals to trigger events in the workflow:
- signalName: "_swiffer-command_":
- JSON input to describe the command:
 - cancel timer 
```json
{
	"command" : "cancel-timer",
	"timerName" : "myTimerId"
}
```
 - fire a started timer 
```json
{
	"command" : "fire-timer",
	"timerName" : "myTimerId",
}
```
 - create a new timer (or start a new one)
```json
{
	"command" : "start-timer",
	"timerName" : "myTimerId",
	"timerInput": "inputjson",
	"timeoutInSeconds": 500
}
```
 - schedule task

# Manual tasks
DRAFT
		// MANUAL TASKS
		// we want to launch a poller with a "name"
		// that repeatedly polls a "task list" of a "domain" for tasks
		// and push the "task token" and "task input" and "context" somewhere
		// in order for an human to execute the task
		// and when the human did the task (push a button, etc...)
		// then the result is returned to the system


# Spring

The library does not depend on Spring.  
TODO: provide an extra module that provide Spring magic auto configure boilerplate (BeanPostProcessors, etc.)

