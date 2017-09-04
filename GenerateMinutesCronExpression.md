# GenerateMinutesCronExpression Documentation 

The GenerateMinutesCronExpression static method is used if the user wants to create a cron expression that runs every x amount of minutes.

### Parameter(s)
1. minutes (int) : The amount of minutes to wait between each task (must be between 1 and 59)

### Usage
Scenario : The user wants to create a cron expression that would run a task every 15 minutes.

```c#
string cronexpression = CronGenerator.GenerateMinutesCronExpression(15); 
Console.WriteLine(cronexpression);
//// Console output : "0 0/15 * 1/1 * ? *"
```