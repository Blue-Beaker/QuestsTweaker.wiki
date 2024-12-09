# Editor Objects

## Function Task
This task checks a function peridocally for its progress.  

|Parameter|Description|
|---------|-----------|
| Function ID| ID of the function registered in [FunctionManager](FunctionManager).|
| Value| The value needed to complete the task.|
| Checking Interval| The interval to execute the function to check the result. Set to 0 for manual checking.|

## Dummy Task
This task does nothing on its own, intended to be controlled by the [QuestManager](QuestManager) and [ITaskData](ITaskData) interfaces.  

|Parameter|Description|
|---------|-----------|
| Value| The value needed to complete the task.|

## Function Reward
This reward runs a function on collection.    

|Parameter|Description|
|---------|-----------|
| Function ID| ID of the function registered in [FunctionManager](FunctionManager).|