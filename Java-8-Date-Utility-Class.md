```java
package com.ramesh.javautility.dates.java8;

import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.MonthDay;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;

public class Java8DateUtility {
	public LocalDate getCurrentDate() {
		LocalDate today = LocalDate.now();
		System.out.println("Today's Local date : " + today);
		return today;
		
	}

	public void printCurrentDayMonthAndYear() {
		LocalDate today = LocalDate.now();
		int year = today.getYear();
		int month = today.getMonthValue();
		int day = today.getDayOfMonth();
		System.out.printf("Year : %d Month : %d day : %d \t %n", year, month, day);
	}

	public LocalDate getParticularDate() {
		LocalDate dateOfBirth = LocalDate.of(2010, 01, 14);
		System.out.println("Your Date of birth is : " + dateOfBirth);
		return dateOfBirth;
	}

	public boolean checkDateEquals(LocalDate date, LocalDate today) {
		if (date.equals(today)) {
			System.out.printf("Today %s and date1 %s are same date %n", today, date);
			return true;
		}
		return false;
	}

	public void recurringDate(LocalDate today) {
		LocalDate dateOfBirth = LocalDate.of(2010, 01, 14);
		MonthDay birthday = MonthDay.of(dateOfBirth.getMonth(), dateOfBirth.getDayOfMonth());
		MonthDay currentMonthDay = MonthDay.from(today);
		if (currentMonthDay.equals(birthday)) {
			System.out.println("Many Many happy returns of the day !!");
		} else {
			System.out.println("Sorry, today is not your birthday");
		}
	}

	public LocalTime getCurrentTime() {
		LocalTime time = LocalTime.now();
		System.out.println("local time now : " + time);
		return time;
	}

	public LocalTime addHoursToTime(int hours) {
		LocalTime time = LocalTime.now();
		LocalTime newTime = time.plusHours(hours); // adding two hours
		System.out.println("Time after 2 hours : " + newTime);
		return newTime;
	}

	public void findDateAfterWeek() {
		LocalDate today = LocalDate.now();
		LocalDate nextWeek = today.plus(1, ChronoUnit.WEEKS);
		System.out.println("Today is : " + today);
		System.out.println("Date after 1 week : " + nextWeek);
	}

	public ZonedDateTime timeZone(String timeZone) {
		ZoneId america = ZoneId.of(timeZone);
		LocalDateTime localtDateAndTime = LocalDateTime.now();
		ZonedDateTime dateAndTimeInNewYork = ZonedDateTime.of(localtDateAndTime, america);
		System.out.println("Current date and time in a particular timezone : " + dateAndTimeInNewYork);
		return dateAndTimeInNewYork;
	}

	public void checkLeafYear() {
		LocalDate today = LocalDate.now();
		if (today.isLeapYear()) {
			System.out.println("This year is Leap year");
		} else {
			System.out.println("2014 is not a Leap year");
		}
	}

	public Instant getTimeStamp() {
		Instant timestamp = Instant.now();
		System.out.println("What is value of this instant " + timestamp);
		return timestamp;
	}

	public void compareTwoDates(LocalDate date1, LocalDate date2) {
		if (date1.compareTo(date2) > 0) {
			System.out.println("Date1 is after Date2");
		} else if (date1.compareTo(date2) < 0) {
			System.out.println("Date1 is before Date2");
		}
	}

	private static final DateTimeFormatter formatter = DateTimeFormatter.ofPattern("d/MM/yyyy");
	private static final DateTimeFormatter formatter1 = DateTimeFormatter.ofPattern("d-MMM-yyyy");
	private static final DateTimeFormatter formatter2 = DateTimeFormatter.ofPattern("d/MM/yyyy");

	public void formatDateExamples() {
		// default format
		System.out.println("Default format of LocalDate = " + LocalDate.now());

		// The ISO date formatter that formats or parses a date without an
		// offset, such as '20111203'
		LocalDate date = LocalDate.now();

		System.out.println(date.format(DateTimeFormatter.BASIC_ISO_DATE));

		System.out.println(date.format(DateTimeFormatter.ISO_DATE));

		System.out.println(formatter.format(LocalDate.parse("16/08/2016", formatter)));

		System.out.println(formatter1.format(LocalDate.parse("16-Aug-2016", formatter1)));

		System.out.println(formatter2.format(LocalDate.parse("16/08/2016", formatter2)));
	}

}
```