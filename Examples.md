### Calendar Creation
Creating a calendar for use in a Java application is simple - the class to use is named LocalDateCalendar. 

You can create a calendar object directly by specifying a constructor with arguments representing the end date and duration of the calendar.

    private final LocalDate endDate = LocalDate.of(2017, 7, 1);
    private final int duration = 365;
    private final LocalDateCalendar calendar = new LocalDateCalendar(endDate, duration);

Alternatively, you can create a calendar automatically by specifying a text file containing dates and then using the LocalDateCalendar that's automatically created for you by the Spring Converters packaged in the gds-calendar jar. For example, create the following file in the _dates_ directory:

    dates/calendar-dates.csv
    2017-05-01, 2017-05-28
    2017-08-28
    2017-12-24,2017-12-25
    
Be sure to include the CalendarConfiguration.class Spring configuration class in your container setup. Once this is done you will be able to @Autowire or @Inject a LocalDateCalendar instance that includes the dates specified in the calendar-dates.csv file in the directory you specify as a value for _calendarFileLocation_.

An example test class showing usage:

    @RunWith(SpringJUnit4ClassRunner.class)
    @ContextConfiguration(classes = {CalendarConfiguration.class})
    public class ExampleCalendarFromCsvFile {
    
        @Autowired
        private LocalDateCalendar calendar;
    
        @BeforeClass
        public static void beforeClass() throws Exception {
            setProperty("calendarFileLocation", new ClassPathResource("dates").getURL().getPath());
        }
    
        @AfterClass
        public static void afterClass() throws Exception {
            clearProperty("calendarFileLocation");
        }
    
        @Test
        public void findDate() {
            assertThat(calendar.getEndDate(), is(LocalDate.of(2017,12,30)));
            assertThat(calendar.getAllDates().size(), is(5));
        }
    }

Note:- _In this example a classpath resource is used to specify the directory location - for portability purposes. Instead you can use an external property or a literal directory name._

### Adding Dates
It's usual practice to create a calendar with the dates that you need, but should you need to add dates you can do so using the _add()_ method.

    calendar.add(targetDate);

### Removing Dates

Removing dates is trivial, use:

    calendar.remove(targetDate);

### Removing DaysOfWeek

It may be useful to remove dates based on the name of the weekday, for example, to remove all weekend days from the calendar you can invoke:

    calendar.remove(DayOfWeek.SATURDAY).remove(DayOfWeek.SUNDAY);

or use the shortcut method:

    calendar.removeWeekendDays();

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