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
Gets an [ITaskData](ITaskData.md) by task ID
```
@Nullable ITaskData getTaskData(String taskID);
@Nullable ITaskData getTaskData(int taskID);
```

Gets an [ITaskData](ITaskData.md) from an [ITask](../questobjects/ITask.md)
```
ITaskData getTaskData(ITask task)
```