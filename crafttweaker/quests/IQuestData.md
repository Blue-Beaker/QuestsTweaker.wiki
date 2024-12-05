## IQuestData
```
import mods.questtweaker.quests.IQuestData;
```
### Static Methods
Gets the IQuestData instance for the player
```
IQuestData getQuestData(IPlayer iplayer);
```
### Instance Methods
Gets an [ITaskData](ITaskData) by task ID
```
@Nullable ITaskData getTaskData(String taskID);
@Nullable ITaskData getTaskData(int taskID);
```

Gets an [ITaskData](ITaskData) from an [ITask](ITask)
```
ITaskData getTaskData(ITask task)
```