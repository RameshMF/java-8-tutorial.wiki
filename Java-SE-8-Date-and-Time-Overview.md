## 1. Overview 
As part of this article, let’s start with the issues in the existing Date and Calendar APIs and let’s discuss how the new Java 8 Date and Time APIs address them.

We will also look at some of the core classes of the new Java 8 project that are part of the java.time package like LocalDate, LocalTime, LocalDateTime, ZonedDateTime, Period, Duration and their supported APIs.

### Key points
1. The Date-Time API uses the calendar system defined in _ISO-8601_ as the default calendar. This calendar is based on the Gregorian calendar system and is used globally as the defacto standard for representing date and time.

2. The core classes in the Date-Time API have names such as LocalDateTime, ZonedDateTime, and OffsetDateTime. All of these use the ISO calendar system. If you want to use an alternative calendar system, such as Hijrah or Thai Buddhist, the java.time.chrono package allows you to use one of the predefined calendar systems. Or you can create your own.

3. The Date-Time API uses the [Unicode Common Locale Data Repository (CLDR)](http://cldr.unicode.org/).

4. The Date-Time API also uses the [Time-Zone Database (TZDB)](https://www.iana.org/time-zones). 

## Java 8 Date-Time API Benefits 
Here are some of the challenges faced by developers with earlier Java versions:

_Poor API design (for example, months start with 1 and days start with 0)_

_Not thread safe_

_No consistency within the java.util and java.sql classes_
_No support for internationalization and time zones_

The new _Date and Time API_ was introduced in Java SE 8 with the following solutions:

* The improved API design clearly separates the human-readable date time and machine time.

* The new Date and Time API makes all the classes immutable, which is suitable for the multithreaded environment.

* There is more clarity in the API design level. The methods are clearly defined and perform the same action in all classes.

* The API defines separate classes for Date, Time, DateTime, Timestamp, TimeZone, and so on. The new Date and Time API works with the ISO-8601 calendar. However, you can use the API with non-ISO calendars as well.

## 3. Date-Time Design Principles
The Date-Time API was developed using several design principles.

### Clear
The methods in the API are well defined and their behavior is clear and expected. For example, invoking a Date-Time method with a null parameter value typically triggers a _NullPointerException_.

### Fluent
The Date-Time API provides a fluent interface, making the code easy to read. Because most methods do not allow parameters with a null value and do not return a null value, method calls can be chained together and the resulting code can be quickly understood. For example:
```java
LocalDate today = LocalDate.now();
LocalDate payday = today.with(TemporalAdjusters.lastDayOfMonth()).minusDays(2);
```
### Immutable
Most of the classes in the Date-Time API create objects that are immutable, meaning that, after the object is created, it cannot be modified. To alter the value of an immutable object, a new object must be constructed as a modified copy of the original. This also means that the Date-Time API is, by definition, thread-safe. This affects the API in that most of the methods used to create date or time objects are prefixed with of, from, or with, rather than constructors, and there are no set methods. For example:
```java
LocalDate dateOfBirth = LocalDate.of(2012, Month.MAY, 14);
LocalDate firstBirthday = dateOfBirth.plusYears(1);
```
### Extensible
The Date-Time API is extensible wherever possible. For example, you can define your own time adjusters and queries, or build your own calendar system.

## 4. The Date-Time Packages
The Date-Time API consists of the primary package, _java.time_, and four subpackages:

_java.time_

The core of the API for representing date and time. It includes classes for date, time, date and time combined, time zones, instants, duration, and clocks. These classes are based on the calendar system defined in ISO-8601, and are immutable and thread-safe.

_java.time.chrono_

The API for representing calendar systems other than the default ISO-8601. You can also define your own calendar system. This tutorial does not cover this package in any detail.

_java.time.format_

Classes for formatting and parsing dates and times.

_java.time.temporal_

Extended API, primarily for framework and library writers, allowing interoperations between the date and time classes, querying, and adjustment. Fields (TemporalField and ChronoField) and units (TemporalUnit and ChronoUnit) are defined in this package.

_java.time.zone_

Classes that support time zones, offsets from time zones, and time zone rules. If working with time zones, most developers will need to use only ZonedDateTime, and ZoneId or ZoneOffset.

## Java 8 Date-Time Classes
The _java.time_ package contains many classes that your programs can use to represent time and date. This is a very rich API. The key entry points for ISO-based dates are as follows:

* The _Instant_ class provides a machine view of the timeline.
* The _LocalDate, LocalTime, and LocalDateTime_ classes provide a human view of date and time without any reference to time zone.
* The _ZoneId, ZoneRules, and ZoneOffset_ classes describe time zones, time zone offsets, and time zone rules.
* The _ZonedDateTime_ class represents date and time with a time zone. 
* The _OffsetDateTime and OffsetTime_ classes represent date and time, or time, respectively. These classes take a time zone offset into account.
* The _Duration_ class measures an amount of time in seconds and nanoseconds.
* The _Period_ class measures an amount of time using years, months, and days.

https://docs.oracle.com/javase/8/docs/api/java/time/package-summary.html
https://docs.oracle.com/javase/8/docs/api/java/time/chrono/package-summary.html
https://docs.oracle.com/javase/8/docs/api/java/time/format/package-summary.html
https://docs.oracle.com/javase/8/docs/api/java/time/zone/package-summary.html
https://docs.oracle.com/javase/8/docs/api/java/time/temporal/package-summary.html