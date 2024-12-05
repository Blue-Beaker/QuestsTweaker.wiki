## ITaskData
```
mods.queststweaker.quests.ITaskData
```
### Static Methods
Gets the ITaskData instance for the player.
```
@Nullable ITaskData getTaskData(IPlayer player, int taskID);
@Nullable ITaskData getTaskData(IPlayer player, String taskID);
```
### ZenGetters
|Getter|Method|Type|
|------|------|----|
|task|getTask()|[ITask](../questobjects/ITask.md)|
|progress|getProgress()|long|
|maxProgress|getMaxProgress()|long|
|relativeProgress|getRelativeProgress()|int|

### ZenMethods
Checks whether the task is active, in other words, unlocked and uncompleted.  
```
boolean isActive();  
```
Checks whether the task is unlocked or completed.  
```
boolean isTaskUnlocked();  
boolean isComplete();  
```
Sets/Adds the progress, regardless whether the task is active.  
```
void setProgressForce(long progress);  
void addProgressForce(long progress);  
```
Sets/Adds the progress, when the task is active.  
```
void setProgress(long progress);  
void addProgress(long progress);  
```