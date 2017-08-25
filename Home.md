# Welcome to the gds-calendar wiki!

GDS Calendar is an open source Java based calendar based on the use of a collection of JDK java.time.LocalDate objects.

## Supports
1. Easily configurable set of stored LocalDate objects within a calendar container.
2. Provision for date lookups as well as adding and removing dates and days-of-the-week from the calendar.
3. Support for Spring converter objects Converter<String, LocalDate> and Converter<String, LocalDateCalendar> so LocalDate and LocalDateCalendar objects can be created from strings in properties files.
4. Register event callback listeners for calendar change updates.
5. Query the calendar across the entire range of dates to search for a specific date, the previous date from a given date, a number of days offset - see below for details.
6. Create LocalDateCalendar objects for a day, month a year or any timer period of your choosing.


