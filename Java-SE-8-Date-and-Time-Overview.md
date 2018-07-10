## Why do we need a new date and time library?
### Issues with the Existing Date/Time APIs
1. The Date and Calendar classes are not thread safe.
2. The Date and Calendar APIs are poorly designed with inadequate methods to perform day-to-day operations.
3. Developers had to write additional logic to handle timezone logic with the old APIs.

Java 8 introduced the new API which deals with all these issues.
Let's see what new API is driven by three core ideas: 

**Immutable-value classes:** One of the serious weaknesses of the existing formatters in Java is that they aren’t thread-safe. This puts the burden on developers to use them in a thread-safe manner and to think about concurrency problems in their day-to-day development of date-handling code. The new API avoids this issue by ensuring that all its core classes are immutable and represent well-defined values.

**Domain-driven design:** The new API models its domain very precisely with classes that represent different use cases for Date and Time closely. This differs from previous Java libraries that were quite poor in that regard. For example, java.util.Date represents an instant on the timeline—a wrapper around the number of milli-seconds since the UNIX epoch—but if you call toString(), the result suggests that it has a time zone, causing confusion among developers.

This emphasis on domain-driven design offers long-term benefits around clarity and understandability, but you might need to think through your application’s domain model of dates when porting from previous APIs to Java SE 8.

**Separation of chronologies:** The new API allows people to work with different calendaring systems in order to support the needs of users in some areas of the world, such as Japan or Thailand, that don’t necessarily follow ISO-8601. It does so without imposing additional burden on the majority of developers, who need to work only with the standard chronology.

## Java Date-Time Packages
The Date-Time APIs, introduced in JDK 8, are a set of packages that model the most important aspects of date and time. The core classes in the java.time package use the calendar system defined in ISO-8601 (based on the Gregorian calendar system) as the default calendar. Other non-ISO calendar systems can be represented using the java.time.chrono package and several predefined chronologies, such as Hijrah and Thai Buddhist are provided.

### API Specification
* java.time - Classes for date, time, date and time combined, time zones, instants, duration, and clocks.
* java.time.chrono - API for representing calendar systems other than ISO-8601. Several predefined chronologies are provided and you can also define your own chronology.
* java.time.format - Classes for formatting and parsing dates and time.
* java.time.temporal - Extended API, primarily for framework and library writers, allowing interoperations between the date and time classes, querying, and adjustment. Fields and units are defined in this package.
* java.time.zone - Classes that support time zones, offsets from time zones, and time zone rules.
* JSR 310: Date and Time API
