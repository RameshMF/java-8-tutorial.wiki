The _LocalDateTime_ is used to represent a combination of date and time.

This is the most commonly used class when we need a combination of date and time. The class offers a variety of APIs and we will look at some of the most commonly used ones.

The java.time.LocalDateTime class is an immutable class which represents a date-time without time-zone information such as ‘2017-07-12T10:35:55’.

This class does not store and represent time-zone. Instead, it is a description of the date-time which can be viewed as year-month-day-hour-minute-second.
## LocalDateTime APIs/Methods
### LocalDateTime APIs to Current Date-Time and Specific Date-Time Object
* _static LocalDateTime	now()_ - Obtains the current date-time from the system clock in the default time-zone.
* _static LocalDateTime	now(Clock clock)_ - Obtains the current date-time from the specified clock.
* _static LocalDateTime	now(ZoneId zone)_ - Obtains the current date-time from the system clock in the specified time-zone.
### LocalDateTime APIs to get year, month, day from LocalDateTime
* _int	getYear()_ - Gets the year field.
* _Month	getMonth()_ - Gets the month-of-year field using the Month enum.
* _int	getDayOfMonth()_ - Gets the day-of-month field.
* _DayOfWeek	getDayOfWeek()_ - Gets the day-of-week field, which is an enum DayOfWeek.
* _int	getDayOfYear()_ - Gets the day-of-year field.
### LocalDateTime APIs to get Hour, Minute, Second from LocalDateTime
* _int	getHour()_ - Gets the hour-of-day field.
* _int	getMinute()_ - Gets the minute-of-hour field.
* _int	getNano()_ - Gets the nano-of-second field.
* _int	getSecond()_ - Gets the second-of-minute field.
### LocalDateTime APIs to add or subtract years, months, days, hours, minutes and seconds to LocalDateTime
* _LocalDateTime	plusDays(long days)_ - Returns a copy of this LocalDateTime with the specified number of days added.
* _LocalDateTime	plusHours(long hours)_ - Returns a copy of this LocalDateTime with the specified number of hours added.
* _LocalDateTime	plusMinutes(long minutes)_ - Returns a copy of this LocalDateTime with the specified number of minutes added.
* _LocalDateTime	plusMonths(long months) _- Returns a copy of this LocalDateTime with the specified number of months added.
* LocalDateTime	plusNanos(long nanos) - Returns a copy of this LocalDateTime with the specified number of nanoseconds added.
* _LocalDateTime	plusSeconds(long seconds)_ - Returns a copy of this LocalDateTime with the specified number of seconds added.
* _LocalDateTime	plusWeeks(long weeks)_ - Returns a copy of this LocalDateTime with the specified number of weeks added.
* _LocalDateTime	plusYears(long years)_ - Returns a copy of this LocalDateTime with the specified number of years added.
* _LocalDateTime	minusDays(long days)_ - Returns a copy of this LocalDateTime with the specified number of days subtracted.
* _LocalDateTime	minusHours(long hours)_ - Returns a copy of this LocalDateTime with the specified number of hours subtracted.
* _LocalDateTime	minusMinutes(long minutes)_ - Returns a copy of this LocalDateTime with the specified number of minutes subtracted.
* _LocalDateTime	minusMonths(long months)_ - Returns a copy of this LocalDateTime with the specified number of months subtracted.
* _LocalDateTime	minusNanos(long nanos)_ - Returns a copy of this LocalDateTime with the specified number of nanoseconds subtracted.
* _LocalDateTime	minusSeconds(long seconds)_ - Returns a copy of this LocalDateTime with the specified number of seconds subtracted.
* _LocalDateTime	minusWeeks(long weeks)_ - Returns a copy of this LocalDateTime with the specified number of weeks subtracted.
* _LocalDateTime	minusYears(long years)_ - Returns a copy of this LocalDateTime with the specified number of years subtracted.
### LocalDateTime APIs to compare LocalDateTime objects in Java
* _boolean	isAfter(ChronoLocalDateTime<?> other)_ - Checks if this date-time is after the specified date-time.
* _boolean	isBefore(ChronoLocalDateTime<?> other)_ - Checks if this date-time is before the specified date-time.
* _boolean	isEqual(ChronoLocalDateTime<?> other)_ - Checks if this date-time is equal to the specified date-time.
* _int	compareTo(ChronoLocalDateTime<?> other)_ - Compares this date-time to another date-time.
### LocalDateTime API to convert from LocalDateTime to LocalDate in Java
* _LocalDate	toLocalDate()_ - Gets the LocalDate part of this date-time.
### LocalDateTime APIs to convert from LocalDateTime to LocalTime in Java
* _LocalTime	toLocalTime()_ - Gets the LocalTime part of this date-time.

## LocalDateTime APIs to Current Date-Time and Specific Date-Time Object
LocalDateTime class provides below APIs to create the current date-time and specific date-time object respectively.
* _static LocalDateTime	now()_ - Obtains the current date-time from the system clock in the default time-zone.
* _static LocalDateTime	now(Clock clock)_ - Obtains the current date-time from the specified clock.
* _static LocalDateTime	now(ZoneId zone)_ - Obtains the current date-time from the system clock in the specified time-zone.
```java
import java.time.Clock;
import java.time.LocalDateTime;
import java.time.Month;
import java.time.ZoneId;

/**
 * Program to demonstrate LocalDateTime Class APIs.
 * @author javaguides.net
 *
 */

public class LocalDateTimeExample {

	public static void main(String[] args) {
		createLocalDateTime();
	}
	private static void createLocalDateTime() {
		// Current date time
		LocalDateTime dateTime = LocalDateTime.now();
		System.out.println(dateTime);

		// Current date time from specified time-zone
		LocalDateTime dateTime2 = LocalDateTime.now(ZoneId.of("UTC"));
		System.out.println(dateTime2);

		// Current date time from specified clock
		LocalDateTime dateTime3 = LocalDateTime.now(Clock.systemUTC());
		System.out.println(dateTime3);

		// Specific date time
		LocalDateTime dateTime4 = LocalDateTime.of(2017, Month.JULY, 12, 10, 35, 55);
		System.out.println(dateTime4);

	}

}
```
Output:
```
2018-08-10T18:08:43.787
2018-08-10T12:38:43.789
2018-08-10T12:38:43.789
2017-07-12T10:35:55
```
## LocalDateTime APIs to get year, month, day from LocalDateTime
LocalDateTime class provides below APIs to get year, month, day from LocalDateTime.
* _int	getYear()_ - Gets the year field.
* _Month	getMonth()_ - Gets the month-of-year field using the Month enum.
* _int	getDayOfMonth()_ - Gets the day-of-month field.
* _DayOfWeek	getDayOfWeek()_ - Gets the day-of-week field, which is an enum DayOfWeek.
* _int	getDayOfYear()_ - Gets the day-of-year field.

```java
import java.time.LocalDateTime;

/**
 * Program to demonstrate LocalDateTime Class APIs.
 * @author javaguides.net
 *
 */

public class LocalDateTimeExample {

	public static void main(String[] args) {
		getYearMonthDayFromLocalDateTime();
	}
	private static void getYearMonthDayFromLocalDateTime() {
		LocalDateTime dateTime = LocalDateTime.now();
		System.out.println("Year : " + dateTime.getYear());
		System.out.println("Month : " + dateTime.getMonth().getValue());
		System.out.println("Day of Month : " + dateTime.getDayOfMonth());
		System.out.println("Day of Week : " + dateTime.getDayOfWeek());
		System.out.println("Day of Year : " + dateTime.getDayOfYear());
	}
}
```
Output:
```
Year : 2018
Month : 8
Day of Month : 10
Day of Week : FRIDAY
Day of Year : 222
```
## LocalDateTime APIs to get Hour, Minute, Second from LocalDateTime
LocalDateTime class provides below APIs to get Hour, Minute, Second from LocalDateTime.
* _int	getHour()_ - Gets the hour-of-day field.
* _int	getMinute()_ - Gets the minute-of-hour field.
* _int	getNano()_ - Gets the nano-of-second field.
* _int	getSecond()_ - Gets the second-of-minute field.

```java
import java.time.LocalDateTime;

/**
 * Program to demonstrate LocalDateTime Class APIs.
 * @author javaguides.net
 *
 */

public class LocalDateTimeExample {

	public static void main(String[] args) {
		getHourMinuteSecondfromLocalDateTime();
	}

	private static void getHourMinuteSecondfromLocalDateTime() {
		LocalDateTime dateTime = LocalDateTime.now();
		System.out.println("Hour : " + dateTime.getHour());
		System.out.println("Minute : " + dateTime.getMinute());
		System.out.println("Second : " + dateTime.getSecond());
		System.out.println("Nano : " + dateTime.getNano());
	}

}
```

## LocalDateTime APIs to add or subtract years, months, days, hours, minutes and seconds to LocalDateTime
LocalDateTime class provides below APIs to add or subtract years, months, days, hours, minutes and seconds to LocalDateTime.

* _LocalDateTime	plusDays(long days)_ - Returns a copy of this LocalDateTime with the specified number of days added.
* _LocalDateTime	plusHours(long hours)_ - Returns a copy of this LocalDateTime with the specified number of hours added.
* _LocalDateTime	plusMinutes(long minutes)_ - Returns a copy of this LocalDateTime with the specified number of minutes added.
* _LocalDateTime	plusMonths(long months) _- Returns a copy of this LocalDateTime with the specified number of months added.
* LocalDateTime	plusNanos(long nanos) - Returns a copy of this LocalDateTime with the specified number of nanoseconds added.
* _LocalDateTime	plusSeconds(long seconds)_ - Returns a copy of this LocalDateTime with the specified number of seconds added.
* _LocalDateTime	plusWeeks(long weeks)_ - Returns a copy of this LocalDateTime with the specified number of weeks added.
* _LocalDateTime	plusYears(long years)_ - Returns a copy of this LocalDateTime with the specified number of years added.
* _LocalDateTime	minusDays(long days)_ - Returns a copy of this LocalDateTime with the specified number of days subtracted.
* _LocalDateTime	minusHours(long hours)_ - Returns a copy of this LocalDateTime with the specified number of hours subtracted.
* _LocalDateTime	minusMinutes(long minutes)_ - Returns a copy of this LocalDateTime with the specified number of minutes subtracted.
* _LocalDateTime	minusMonths(long months)_ - Returns a copy of this LocalDateTime with the specified number of months subtracted.
* _LocalDateTime	minusNanos(long nanos)_ - Returns a copy of this LocalDateTime with the specified number of nanoseconds subtracted.
* _LocalDateTime	minusSeconds(long seconds)_ - Returns a copy of this LocalDateTime with the specified number of seconds subtracted.
* _LocalDateTime	minusWeeks(long weeks)_ - Returns a copy of this LocalDateTime with the specified number of weeks subtracted.
* _LocalDateTime	minusYears(long years)_ - Returns a copy of this LocalDateTime with the specified number of years subtracted.
```java

/**
 * Program to demonstrate LocalDateTime Class APIs.
 * @author javaguides.net
 *
 */
public class LocalDateTimeExample {

	public static void main(String[] args) {
		addOrSubstractUsingLocalDateTime();
	}

	private static void addOrSubstractUsingLocalDateTime() {
		LocalDateTime dateTime = LocalDateTime.now();
		// LocalDateTime's plus methods
		System.out.println("Addition of days : " + dateTime.plusDays(5));
		System.out.println("Addition of months : " + dateTime.plusMonths(15));
		System.out.println("Addition of years : " + dateTime.plusYears(5));
		System.out.println("Addition of Hours : " + dateTime.plusHours(2));
		System.out.println("Addition of Minutes : " + dateTime.plusMinutes(30));
		System.out.println("Addition of Seconds : " + dateTime.plusSeconds(20));

		// LocalDateTime's minus methods
		System.out.println("Subtraction of days : " + dateTime.minusDays(5));
		System.out.println("Subtraction of months : " + dateTime.minusMonths(15));
		System.out.println("Subtraction of years : " + dateTime.minusYears(5));
		System.out.println("Subtraction of Hours : " + dateTime.minusHours(2));
		System.out.println("Subtraction of Minutes : " + dateTime.minusMinutes(30));
		System.out.println("Subtraction of Seconds : " + dateTime.minusSeconds(20));
	}

}
```
Output:
```
Addition of days : 2018-08-15T18:14:13.385
Addition of months : 2019-11-10T18:14:13.385
Addition of years : 2023-08-10T18:14:13.385
Addition of Hours : 2018-08-10T20:14:13.385
Addition of Minutes : 2018-08-10T18:44:13.385
Addition of Seconds : 2018-08-10T18:14:33.385
Subtraction of days : 2018-08-05T18:14:13.385
Subtraction of months : 2017-05-10T18:14:13.385
Subtraction of years : 2013-08-10T18:14:13.385
Subtraction of Hours : 2018-08-10T16:14:13.385
Subtraction of Minutes : 2018-08-10T17:44:13.385
Subtraction of Seconds : 2018-08-10T18:13:53.385
```
## LocalDateTime APIs to compare LocalDateTime objects in Java
LocalDateTime class provides below APIs compare LocalDateTime objects in Java.
* _boolean	isAfter(ChronoLocalDateTime<?> other)_ - Checks if this date-time is after the specified date-time.
* _boolean	isBefore(ChronoLocalDateTime<?> other)_ - Checks if this date-time is before the specified date-time.
* _boolean	isEqual(ChronoLocalDateTime<?> other)_ - Checks if this date-time is equal to the specified date-time.
* _int	compareTo(ChronoLocalDateTime<?> other)_ - Compares this date-time to another date-time.

```java
import java.time.LocalDateTime;

/**
 * Program to demonstrate LocalDateTime Class APIs.
 * @author javaguides.net
 *
 */

public class LocalDateTimeExample {

	public static void main(String[] args) {
		compareLocalDateTimeObjects();
	}


	private static void compareLocalDateTimeObjects() {
		LocalDateTime dateTime1 = LocalDateTime.of(2017, 05, 22, 10, 55, 25);
		LocalDateTime dateTime2 = LocalDateTime.of(2017, 06, 11, 05, 35, 26);
		LocalDateTime dateTime3 = LocalDateTime.of(2017, 05, 22, 10, 55, 25);

		// Using isBefore() method
		if (dateTime1.isBefore(dateTime2)) {
			System.out.println("dateTime1 is before dateTime2");
		}

		// Using isAfter() method
		if (dateTime2.isAfter(dateTime3)) {
			System.out.println("dateTime2 is after dateTime3");
		}

		// Using isEqual() method
		if (dateTime1.isEqual(dateTime3)) {
			System.out.println("dateTime1 is equal to dateTime3");
		}

		// Using compareTo() method
		if (dateTime1.compareTo(dateTime3) == 0) {
			System.out.println("dateTime1 is equal to dateTime3");
		}

	}

}
```
Output:
```
dateTime1 is before dateTime2
dateTime2 is after dateTime3
dateTime1 is equal to dateTime3
dateTime1 is equal to dateTime3
```

## LocalDateTime API to convert from LocalDateTime to LocalDate in Java
LocalDateTime class provides below APIs to convert from LocalDateTime to LocalDate in Java.
* _LocalDate	toLocalDate()_ - Gets the LocalDate part of this date-time.

```java
import java.time.LocalDate;
import java.time.LocalDateTime;

/**
 * Program to demonstrate LocalDateTime Class APIs.
 * @author javaguides.net
 *
 */
public class LocalDateTimeExample {

	public static void main(String[] args) {
		convertLocalDateTimeToLocalDate();
	}

	private static void convertLocalDateTimeToLocalDate() {
		LocalDateTime dateTime = LocalDateTime.now();
		System.out.println(dateTime);

		LocalDate localDate = dateTime.toLocalDate();
		System.out.println(localDate);
	}
}

```
Output:
```
2018-08-10T18:16:35.802
2018-08-10
```

## LocalDateTime APIs to convert from LocalDateTime to LocalTime in Java
LocalDateTime class provides below APIs to convert from LocalDateTime to LocalTime in Java.
* _LocalTime	toLocalTime()_ - Gets the LocalTime part of this date-time.
```java
import java.time.LocalDateTime;
import java.time.LocalTime;

/**
 * Program to demonstrate LocalDateTime Class APIs.
 * @author javaguides.net
 *
 */

public class LocalDateTimeExample {

	public static void main(String[] args) {
		convertLocalDateTimeToLocalTime();
	}

	private static void convertLocalDateTimeToLocalTime() {
		LocalDateTime dateTime = LocalDateTime.now();
		System.out.println(dateTime);

		LocalTime localDate = dateTime.toLocalTime();
		System.out.println(localDate);
	}

}
```
Output:
```
2018-08-10T18:17:08.598
18:17:08.598
```
## References
https://docs.oracle.com/javase/8/docs/api/java/time/LocalDateTime.html