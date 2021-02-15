The scheduler is a repeating server task that runs every 100 game ticks.

Disabling the plug-in will also disable this task.

## Schedules execution

Each active [schedule](Schedules.md) will be executed **once per Minecraft day**, at the time specified by the `when` property.

Sleeping **will not disrupt** the scheduler proper operation: night schedules will be executed as soon as possible.

## Changing the time

By using the `/time` command, you can alter the server time.

The `/time set` command mode **will disrupt** the scheduler proper operation; after that, the only way (for now) to fix the scheduler is to reboot the server.

Despite that, it will work correctly if you use the `/time add <ticks>` command mode;  

## Errors prevention

To prevent and reduce the number of errors, the scheduler will automatically remove and/or disable invalid schedules.

The rules are the following:

* If a schedule references an **unknown world**, all schedules that reference that world will be removed from the scheduler
* If a schedule references an **unknown preset**, it will be disabled
