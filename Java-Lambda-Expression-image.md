# Java Lambda Expression Syntax Cheat Sheet
Generic Java Lambda Expression Syntax: ```(argument-list) -> {body}  ```

Java Lambda Expression with No Parameter: ```() -> { System.out.println("Lambda Expression"); }; ```

Java Lambda Expression with Single Parameter: ```(msg) -> System.out.println(msg);  } ```

Java Lambda Expression with Multiple Parameters: ```(int a,int b) -> (a+b); ```

Java Lambda Expression without return keyword: ```(a, b) -> (a + b); ```

Java Lambda Expression with Multiple Statements:
```java
(x,y) -> {
   System.out.println("x : " + x);
   System.out.println("y: " + y);
   return (x+y);
};
```