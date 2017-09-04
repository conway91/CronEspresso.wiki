The GenerateWeekDayOnlyCronExpression static method is used if the user wants to create a cron expression that runs every week day (Monday to Friday) at a given time.

### Parameter(s)
1. runTime (TimeSpan) : The time which the cron will run each week day.

### Usage
Scenario : The user wants to create a cron expression that would run at 13:30 every day of the week.

```c#
TimeSpan runTime = new TimeSpan(13, 30, 00);
string cronexpression = CronGenerator.GenerateWeekDayOnlyCronExpression(runTime); 
Console.WriteLine(cronexpression);
//// Console output : "0 30 13 ? * MON-FRI *"
```