In this example, we will discuss how to convert or parse date strings to LocalDate objects and vice-versa, using DateTimeFormatter class.

# Parse String into LocalDate Example
Below is parseLocalDate() static utility method to convert Java date string to LocalDate object:
```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class LocalDateParseExample {


    private static String pattern = "d-MMM-yyyy";

    public static void main(String[] args) {
        LocalDate localDate = parseLocalDate("24-Mar-1991", pattern);
        System.out.println(localDate);
    }

    /**
     * Parses a {@code LocalDate} object from a date string and parsing pattern.
     *
     * @param dateString the string containing the date
     * @param pattern    the parsing pattern of the datetime string
     * @return the parsed {@code LocalDate} object, or {@code null} if there are errors
     */
    public static LocalDate parseLocalDate(String dateString, String pattern) {
        if (dateString == null || pattern == null) {
            return null;
        }

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(pattern);
        try {
            return LocalDate.parse(dateString, formatter);
        } catch (DateTimeParseException e) {
            return null;
        }
    }
}
```
Output:
```
1991-03-24
```
# 