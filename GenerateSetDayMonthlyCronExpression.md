The GenerateSetDayMonthlyCronExpression static method is used if the user wants to create a cron expression that runs on a set day of the month every X amount of months (eg. the second Friday every 2 months).

The set days that can be chosen are First, Second, Third, Fourth, or Last. These are supplied within a enum that comes as part of the package called "TimeOfMonthToRun", this enum must be used to use this method.

This method is overloaded, allowing the user to use either the built in System.DayOfWeek enum to choose the day of the week, or supply the int value of the day they want (Sunday = 0, Monday = 1, Tuesday = 2, Wednesday = 3, Thursday = 4, Friday = 5, Saturday = 6). Both implementations are listed below

### Parameter(s)
1. runTime (TimeSpan) : The time which the cron will run each day.
2. timeOfMonthToRun (TimeOfMonthToRun) : the time of the month to run on.
3. dayToRun (DayOfWeek) : The day of the week the cron will run on.
4. amountOfMonthsToRunAfter (int) : The amount of months to wait between triggers (must be between 1-12)

### Parameter(s) (*Overloaded*)
1. runTime (TimeSpan) : The time which the cron will run each day.
2. TimeOfMonthToRun (TimeOfMonthToRun) : the time of the month to run on.
3. dayToRun (int) : The day of the week the cron will run on. (must be between 0-6)
4. amountOfMonthsToRunAfter (int) : The amount of months to wait between triggers (must be between 1-12)

### Usage
Scenario : The user wants to create a cron expression that would run at 15:45 on the second Wednesday every 3 months.

```c#
TimeSpan runTime = new TimeSpan(15, 45, 00);
TimeOfMonthToRun timeOfMonthToRun = TimeOfMonthToRun.Second;
DayOfWeek dayToRun =  DayOfWeek.Wednesday;
int amountOfMonthsToRunAfter  = 3;
string cronexpression = CronGenerator.GenerateSetDayMonthlyCronExpression(runTime, TimeOfMonthToRun, dayToRun, amountOfMonthsToRunAfter); 
Console.WriteLine(cronexpression);
//// Console output : "0 45 15 ? 1/3 WED#2 *"
```

```c#
TimeSpan runTime = new TimeSpan(15, 45, 00);
TimeOfMonthToRun timeOfMonthToRun = TimeOfMonthToRun.Second;
int dayToRun =  3;
int amountOfMonthsToRunAfter  = 3;
string cronexpression = CronGenerator.GenerateSetDayMonthlyCronExpression(runTime, TimeOfMonthToRun, dayToRun, amountOfMonthsToRunAfter); 
Console.WriteLine(cronexpression);
//// Console output : "0 45 15 ? 1/3 WED#2 *"
```