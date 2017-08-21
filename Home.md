# Welcome to the gds-calendar wiki!

GDS Calendar is a Java source calendar based on the use of a collection of JDK java.time.LocalDate objects.

## Supports
1. Storage for a set of easily configured LocalDate objects.
2. Support for Spring converter objects Converter<String, LocalDate> and Converter<String, LocalDateCalendar> so LocalDate and LocalDateCalendar objects can be created from strings in properties files.
3. Add and remove LocalDate objects from the calendar.
4. Remove days of the week (not dates) from the calendar.
5. Register event callback listeners for calendar change updates.
6. Query the calendar across the entire range of dates to search for a specific date, the previous date from a given date, a number of days offset - see below for details.
7. Create LocalDateCalendar objects for a day, month a year or any timer period of your choosing.

## Details
The gds-calendar project includes Spring converter configuration classes in order that LocalDate and LocalDateCalendar objects can be automatically created from strings - see examples.

You can register callback functions with the LocalDateCalendar in order that notifications are dispatched to your own classes given specific changes to the calendar. 

The fundamental aspect of a LocalDateCalendar is java.time.LocalDate. The LocalDateCalendar allows dates to be added, removed and queried in a number of ways.

## Pipeline Features
1. Query the LocalDateCalendar using a criteria API.

