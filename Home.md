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
* 
## Worker side
You can define tasks like this but it is not recommended because you will not be able to reuse that definition in the Decider definition:
```java
@ActivityType(name = PARSE_INTEGER_TASK_NAME, version = PARSE_INTEGER_TASK_VERSION)
public Integer parseInteger(String input){
//...
}
```

It is preferred to define tasks as dedicated interfaces, so that you can share that definition in deciders:
```java
@ActivityType(name = PARSE_INTEGER_TASK_NAME, version = PARSE_INTEGER_TASK_VERSION)
public static interface ParseInteger{
//...
}
```

Or even by defining an annotation:
'''java
@ActivityType(name = Constants.PARSE_INTEGER_TASK_NAME, version = Constants.PARSE_INTEGER_TASK_VERSION)
public static @interface ParseInteger {
///
}
'''


## Decider
## External
## Configuration
## HighLevel features

## Create Activity tasks

