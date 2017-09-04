The GenerateMultiDayCronExpression static method is used if the user wants to create a cron expression that runs on specified days of the week (one or more days).

This method is overloaded, allowing the user to use either the built in System.DayOfWeek enum to choose the day of the week, or supply the int value of the day they want (Sunday = 0, Monday = 1, Tuesday = 2, Wednesday = 3, Thursday = 4, Friday = 5, Saturday = 6). Both implementations are listed below

### Parameter(s)
1. runTime (TimeSpan) : The time which the cron will run each day.
2. daysToRun (List\<DayOfWeek\>) : a list of days the cron will run on

### Parameter(s) (*Overloaded*)
1. runTime (TimeSpan) : The time which the cron will run each day.
2. dayToRun (List\<int\>) : a list of days the cron will run (must be between 0-6)

### Usage
Scenario : The user wants to create a cron expression that would run at 15:45 every Monday, Wednesday, and Saturday.

```c#
TimeSpan runTime = new TimeSpan(15, 45, 00);
List<DayOfWeek> daysToRun =  new List<DayOfWeek>{ DayOfWeek.Monday, DayOfWeek.Wednesday, DayOfWeek.Saturday };
string cronexpression = CronGenerator.GenerateMultiDayCronExpression(runTime, daysToRun); 
Console.WriteLine(cronexpression);
//// Console output : "0 45 15 ? * MON,WED,SAT *"
```

```c#
TimeSpan runTime = new TimeSpan(15, 45, 00);
List<int> daysToRun =  new List<int>{ 1, 3, 6 };
string cronexpression = CronGenerator.GenerateMultiDayCronExpression(runTime, daysToRun); 
Console.WriteLine(cronexpression);
//// Console output : "0 45 15 ? * MON,WED,SAT *"
```