## 1. Overview
In this post, we will discuss the most important feature of _Java 8_ that is Lambda Expressions. We will learn Lambda Expressions with lots of examples by comparing _Java 7_ and _Java 8_ examples.

End of this post, you can download the source code from my [GitHub Repository](https://github.com/RameshMF/java8-developer-guide). This blog can also help to migrate from Java 7 to Java 8.

* Lambda Expression facilitates functional programming and simplifies the development a lot.
* It provides a clear and concise way to represent one method interface using an expression. It is very useful in the collection library. It helps to iterate, filter and extract data from the collection.
* The Lambda expression is used to provide the implementation of an interface which has a functional interface. It saves a lot of code. In case of the lambda expression, we don't need to define the method again for providing the implementation. Here, we just write the implementation code.
* Java lambda expression is treated as a function, so the compiler does not create a _.class_ file.
### Functional Interface
Lambda expression provides an implementation of the [Java 8 Functional Interface](http://www.javaguides.net/2018/07/java-8-functional-interfaces.html). An interface which has only one abstract method is called a functional interface. Java provides an annotation @FunctionalInterface, which is used to declare an interface as a functional interface.


If you have used below interfaces in your projects then you can replace its implementation with Lambda Expression.
_Runnable, Callable, Comparator, FileFilter, PathMatcher, EventHandler_
We have a separate post for Functional Interface in detail - [Java 8 Functional Interface](http://www.javaguides.net/2018/07/java-8-functional-interfaces.html).
## 2. Why use Lambda Expression
* To provide the implementation of the [Java 8 Functional Interface](http://www.javaguides.net/2018/07/java-8-functional-interfaces.html).
* Less coding.
* Lambda Expressions enable you to encapsulate a single unit of behavior and pass it to other code. You can use lambda expressions if you want a certain action performed on each element of a collection, when a process is completed, or when a process encounters an error.
## 3. Java 8 Lambda Expressions
Java Lambda Expression Syntax
```
(argument-list) -> {body}  
```
Java lambda expression consists of three components.
1) Argument-list: It can be empty or non-empty as well.
2) Arrow-token: It is used to link arguments-list and body of expression.
3) Body: It contains expressions and statements for the lambda expression.

Let's see an example without lambda expression and with the lambda expression. Here, we are implementing an interface method without using the lambda expression.

### 3.1 Java without Lambda Expression Example
```java

interface Drawable{  
    public void draw();  
}  
public class LambdaExpressionExample {  
    public static void main(String[] args) {  
        int width=10;  
  
        //without lambda, Drawable implementation using anonymous class  
        Drawable withoutLambda =new Drawable(){  
            public void draw(){System.out.println("Drawing "+width);}  
        };  
        withoutLambda.draw();   
    }  
} 
```
Output :
```
Drawing 10
```
### 3.2 Java with Lambda Expression Example
Here, we are implementing an interface method using the lambda expression.
```java

interface Drawable{  
    public void draw();  
}  
public class LambdaExpressionExample {  
    public static void main(String[] args) {  
        int width=10;         
        //with lambda 
        Drawable withLambda=()->{  
            System.out.println("Drawing "+width);  
        };  
        withLambda.draw();  
    }  
} 
```
Output : 
```
Drawing 10
```
A lambda expression can have zero or any number of arguments. Let's discuss different ways we can write lambda expressions.

### 3.3 Java Lambda Expression Example: No Parameter
Please refer the comments in the code, which indicates that code with Lambda expression and without Lambda expression.
```java
interface Sayable {
 public String say();
}
public class JLEExampleNoParameter {
 public static void main(String[] args) {
  // without lambda expression
  Sayable sayable = new Sayable() {
   @Override
   public String say() {
    return "Return something ..";
   }
  };
  sayable.say();

  // with lambda expression
  Sayable withLambda = () -> {
   return "Return something ..";
  };
  withLambda.say();
 }
}
```
### 3.4 Java Lambda Expression Example: Single Parameter
Please refer the comments in the code, which indicates that code with Lambda expression and without Lambda expression.
```java
interface Printable{

 void print(String msg);
}

public class JLEExampleSingleParameter {

 public static void main(String[] args) {
  // without lambda expression
  Printable printable = new Printable() {
   @Override
   public void print(String msg) {
    System.out.println(msg);
   }
  };
  printable.print(" Print message to console....");
  
  // with lambda expression
  Printable withLambda = (msg) -> System.out.println(msg);
  withLambda.print(" Print message to console....");
 }
}
```
Output :
```
 Print message to console....
 Print message to console....
```
### 3.5 Java Lambda Expression Example: Multiple Parameters
Please refer the comments in the code, which indicates that code with Lambda expression and without Lambda expression.
```java

interface Addable{  
    int add(int a,int b);  
}  
public class JLEExampleMultipleParameters {

 public static void main(String[] args) {
  
  // without lambda expression
  Addable addable = new Addable() {
   @Override
   public int add(int a, int b) {
    return a + b;
   }
  };
  addable.add(10, 20);
  
  // with lambda expression
   // Multiple parameters in lambda expression  
        Addable withLambda = (a,b)->(a+b);  
        System.out.println(withLambda.add(10,20));  
          
        // Multiple parameters with data type in lambda expression  
        Addable withLambdaD = (int a,int b) -> (a+b);  
        System.out.println(withLambdaD.add(100,200));  
 }
 
}
```
### 3.6 Java Lambda Expression Example: with or without return keyword
In Java lambda expression, if there is only one statement, you may or may not use return keyword. You must use return keyword when lambda expression contains multiple statements.
```java
interface Arithmatic {
 int add(int a, int b);
}

/**
 * In Java lambda expression, if there is only one statement, you may or may 
 * not use return keyword. You must use return keyword when lambda expression 
 * contains multiple statements.
 * @author RAMESH
 *
 */
public class JLEExampleWithORWithOutReturnKeyword {

 public static void main(String[] args) {

  // without lambda expression
  Arithmatic addable = new Arithmatic() {
   @Override
   public int add(int a, int b) {
    return a + b;
   }
  };
  addable.add(10, 20);

  // Lambda expression without return keyword.
  Arithmatic withLambda = (a, b) -> (a + b);
  System.out.println(withLambda.add(10, 20));

  // Lambda expression with return keyword.
  Arithmatic arithmatic = (int a, int b) -> {
   return (a + b);
  };
  System.out.println(arithmatic.add(100, 200));
 }
3.7 Java Lambda Expression Example: Multiple Statements
package com.ramesh.java8.lambda;

interface IAvarage{  
    double avg(int[] array);  
}  
public class JLEExampleMultipleStatements {

 public static void main(String[] args) {
  
  // without lambda expression, IAvarage implementation using anonymous class  
  IAvarage avarage = new IAvarage() {
   @Override
   public double avg(int[] array) {
    double sum = 0;
    int arraySize = array.length;
    
    System.out.println("arraySize : " + arraySize);
    for (int i = 0; i < array.length; i++) {
     sum = sum + array[i]; 
    }
    System.out.println("sum : " + sum);
    
    return (sum/ arraySize);
   }
  };
  int[] array = {1,4,6,8,9};
  System.out.println(avarage.avg(array));
  
  // with a lambda expression
   // You can pass multiple statements in lambda expression 
  
  IAvarage withLambda = (withLambdaArray) -> {
   double sum = 0;
   int arraySize = withLambdaArray.length;
   
   System.out.println("arraySize : " + arraySize);
   for (int i = 0; i < withLambdaArray.length; i++) {
    sum = sum + withLambdaArray[i]; 
   }
   System.out.println("sum : " + sum);
   
   return (sum/ arraySize);
  };
  
  int[] withLambdaArray = {1,4,6,8,9};
  System.out.println(withLambda.avg(withLambdaArray)); 
 }
}
```
### 3.8 Java Lambda Expression Example: Creating Thread
```java
public class JLEExampleRunnable {

 public static void main(String[] args) {
  
  //without lambda, Runnable implementation using anonymous class  
  Runnable runnable = new Runnable() {
   @Override
   public void run() {
    System.out.println(" Runnable example without lambda exp.");
   }
  };
  Thread thread = new Thread(runnable);
  thread.run();
  
   //with lambda 
  Runnable withLambda = () -> System.out.println(" Runnable example with lambda exp.");
  withLambda.run();
  
 }
}
```
Output :
```
 Runnable example without lambda exp.
 Runnable example with lambda exp.
```
Java lambda expression can be used in the collection framework. It provides an efficient and concise way to iterate, filter and fetch data. Following are some lambda and collection examples provided.
### 3.9 Java Lambda Expression Example: Comparator
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

public class JLEComparatorExample {

 public static void main(String[] args) {

  List<Person> listOfPerson = new ArrayList<Person>();
  listOfPerson.add(new Person("abc", 27));
  listOfPerson.add(new Person("mno", 26));
  listOfPerson.add(new Person("pqr", 28));
  listOfPerson.add(new Person("xyz", 27));

  // Without lambda expression.
  // Sort list by age
  Comparator<Person> comparator = new Comparator<Person>() {
   @Override
   public int compare(Person o1, Person o2) {
    return o1.getAge() - o2.getAge();
   }
  };

  Collections.sort(listOfPerson, comparator);

  System.out.println(" sort persons by age in ascending order");
  for (Person person : listOfPerson) {
   System.out.println(" Person name : " + person.getName());
  }

  // Witht lambda expression.
  // Sort list by age

  Collections.sort(listOfPerson, (Person o1, Person o2) -> {
   return o1.getAge() - o2.getAge();
  });
  // Use forEach method added in java 8
  System.out.println(" sort persons by age in ascending order");
  listOfPerson.forEach(
    (person) -> System.out.println(" Person name : " + person.getName()));
 }
}

class Person {
 private String name;
 private int age;

 public Person(String name, int age) {
  super();
  this.name = name;
  this.age = age;
 }

 public String getName() {
  return name;
 }

 public void setName(String name) {
  this.name = name;
 }

 public int getAge() {
  return age;
 }

 public void setAge(int age) {
  this.age = age;
 }
}
```
### 3.10 Java Lambda Expression Example: Event Listener
```java
import javax.swing.JButton;  
import javax.swing.JFrame;  
import javax.swing.JTextField;  
public class LambdaEventListenerExample {  
    public static void main(String[] args) {  
        JTextField tf=new JTextField();  
        tf.setBounds(50, 50,150,20);  
        JButton b=new JButton("click");  
        b.setBounds(80,100,70,30);  
        // lambda expression implementing here.  
        b.addActionListener(e-> {tf.setText("hello swing");});  
        JFrame f=new JFrame();  
        f.add(tf);f.add(b);  
        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);  
        f.setLayout(null);  
        f.setSize(300, 200);  
        f.setVisible(true);  
    }  
} 
```
One issue with anonymous classes is that if the implementation of your anonymous class is very simple, such as an interface that contains only one method, then the syntax of anonymous classes may seem unwieldy and unclear. In these cases, you're usually trying to pass functionality as an argument to another method, such as what action should be taken when someone clicks a button. Lambda expressions enable you to do this, to treat functionality as a method argument, or code as data.