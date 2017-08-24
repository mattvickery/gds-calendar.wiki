### Calendar Creation
    private final LocalDate endDate = LocalDate.of(2017, 7, 1);
    private final int duration = 365;
    private final LocalDateCalendar calendar = new LocalDateCalendar(endDate, duration);

### Adding Dates
It's usual practice to create a calendar with the dates that you need, but should you need to add date you can do so using the _add()_ method.

    calendar.add(targetDate);

### Removing Dates
### Removing WeekDays
### Querying the Calendar

Get all dates that are Friday.
    calendar.query("select dates where dayOfWeek = friday");

Get the first day of the month where the year is 2018 and the month is July.
    calendar.query("select firstDateOfMonth where year = 2018 and month = july");

Get the last day of the month where the year is 2018 and the month is July.
    calendar.query("select lastDateOfMonth where year = 2018 and month = july");

Get all dates in the year 2018.
    calendar.query("select dates where year = 2018");

Get July dates with year set to 2018.
    calendar.query("select dates where year = 2018 and month = july");

Get the fifth date in the calendar with month set as July and year set as 2018.
    calendar.query("select date where year = 2018 and month = july and numberOfDayInMonth = 5");

### Spring Converters
### Listener Use