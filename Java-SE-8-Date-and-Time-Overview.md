## 1. Overview 
As part of this article, let’s start with the issues in the existing Date and Calendar APIs and let’s discuss how the new Java 8 Date and Time APIs address them.

We will also look at some of the core classes of the new Java 8 project that are part of the java.time package like LocalDate, LocalTime, LocalDateTime, ZonedDateTime, Period, Duration and their supported APIs.

### Key points
1. The Date-Time API uses the calendar system defined in _ISO-8601_ as the default calendar. This calendar is based on the Gregorian calendar system and is used globally as the defacto standard for representing date and time.

2. The core classes in the Date-Time API have names such as LocalDateTime, ZonedDateTime, and OffsetDateTime. All of these use the ISO calendar system. If you want to use an alternative calendar system, such as Hijrah or Thai Buddhist, the java.time.chrono package allows you to use one of the predefined calendar systems. Or you can create your own.

3. The Date-Time API uses the [Unicode Common Locale Data Repository (CLDR)](http://cldr.unicode.org/).

4. The Date-Time API also uses the [Time-Zone Database (TZDB)](https://www.iana.org/time-zones). 

## 2. Issues with the Existing Date/Time APIs
**Thread Safety** – The Date and Calendar classes are not thread safe, leaving developers to deal with the headache of hard to debug concurrency issues and to write additional code to handle thread safety. On the contrary the new Date and Time APIs introduced in Java 8 are immutable and thread safe, thus taking that concurrency headache away from developers.
**APIs Design and Ease of Understanding** – The Date and Calendar APIs are poorly designed with inadequate methods to perform day-to-day operations. The new Date/Time APIs is ISO centric and follows consistent domain models for date, time, duration and periods. There are a wide variety of utility methods that support the commonest operations.
**ZonedDate and Time** – Developers had to write additional logic to handle timezone logic with the old APIs, whereas with the new APIs, handling of timezone can be done with Local and ZonedDate/Time APIs.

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

Java 8 Date-Time Classes Overview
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