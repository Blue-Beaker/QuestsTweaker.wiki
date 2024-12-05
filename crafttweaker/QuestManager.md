## QuestManager
```
import mods.questtweaker.QuestManager;
```

Add/set progress for any existing and available task from crafttweaker:  
When the task is unavailable (for example has dependencies uncompleted), this function does nothing.  
```
import mods.questtweaker.QuestManager;
// Add progress
// IPlayer player, string/int id, long progress
QuestManager.addTaskProgress(event.player,"4c4bd563",1 as long);
// Or use hex int
QuestManager.addTaskProgress(event.player,0x4c4bd563,1 as long);
// Set progress
// IPlayer player, string/int id, long progress
QuestManager.setTaskProgress(event.player,"4c4bd563",1 as long);
```  
Example when player pickups an item, set the task progress to stack size:
```
import mods.questtweaker.QuestManager;
events.onPlayerPickupItem(function(event as crafttweaker.event.PlayerPickupItemEvent){
    QuestManager.setTaskProgress(event.player,"52725826",event.item.item.amount as long);
});
```

For more control over tasks, see [ITaskData](ITaskData).

### Static Methods  

Adds progress to the given task for the given player.  
```
addTaskProgress(IPlayer player, String taskID, long progress)
addTaskProgress(IPlayer player, int taskID, long progress)
```

Sets progress to the given task for the given player.
```
setTaskProgress(IPlayer player, String taskID, long progress)
setTaskProgress(IPlayer player, int taskID, long progress)
```
Gets progress from the given task for the given player.
```
getTaskProgress(IPlayer player, String taskID)
getTaskProgress(IPlayer player, int taskID)
```