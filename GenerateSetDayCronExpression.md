The GenerateSetDayCronExpression static method is used if the user wants to create a cron expression that runs on a given day of the week at a given time.

This method is overloaded, allowing the user to use either the built in System.DayOfWeek enum to choose the day of the week, or supply the int value of the day they want (Sunday = 0, Monday = 1, Tuesday = 2, Wednesday = 3, Thursday = 4, Friday = 5, Saturday = 6). Both implementations are listed below

### Parameter(s)
1. runTime (TimeSpan) : The time which the cron will run each day.
2. dayToRun (DayOfWeek) : the day in which the cron will run

### Parameter(s) (*Overloaded*)
1. runTime (TimeSpan) : The time which the cron will run each day.
2. dayToRun (int) : the day in which the cron will run (must be between 0-6)

### Usage
Scenario : The user wants to create a cron expression that would run at 15:45 every Wednesday.

```c#
TimeSpan runTime = new TimeSpan(15, 45, 00);
DayOfWeek dayOfWeek = DayOfWeek.Wednesday;
string cronexpression = CronGenerator.GenerateSetDayCronExpression(runTime, dayOfWeek); 
Console.WriteLine(cronexpression);
//// Console output : "0 45 15 ? * WED *"
```

```c#
TimeSpan runTime = new TimeSpan(15, 45, 00);
int dayOfWeekOver = 3;
string cronexpression = CronGenerator.GenerateSetDayCronExpression(runTime, dayOfWeek); 
Console.WriteLine(cronexpression);
//// Console output : "0 45 15 ? * WED *"

```