# GenerateHourlyCronExpression Documentation 

The GenerateHourlyCronExpression static method is used if the user wants to create a cron expression that runs every x amount of Hours.

### Parameter(s)
1. hours (int) : The amount of hours to wait between each task (must be between 1 and 23)

### Usage
Scenario : The user wants to create a cron expression that would run a task every 3 hours.

```c#
int hours = 3
string cronexpression = CronGenerator.GenerateHourlyCronExpression(hours); 
Console.WriteLine(cronexpression);
//// Console output : "0 0 0/3 1/1 * ? *"
```