In this article, we will discuss code for Interface, not for implementation best practice with an example.

Always program for the interface and not for application; this will lead to flexible code that can work with any new implementation of the interface.

So use interface type on variables, return types of method or argument type of methods in Java.

This has been advised in many Java books, including in Effective Java and Head First design pattern book.

Let's understand this best practice with Java example.

# Code/Program for Interface not for Implementation

Let's create Shape interface with its multiple implementations such as ass Circle, Rectangle, Square:
```java
interface Shape {
    void draw();
}

class Circle implements Shape {

    @Override
    public void draw() {
        System.out.println(" drawing circle ....");
    }
}

class Rectangle implements Shape {

    @Override
    public void draw() {
        System.out.println(" drawing rectangle ....");
    }

}

class Square implements Shape {

    @Override
    public void draw() {
        System.out.println(" drawing square ....");
    }

}


```
Look at here, we are using an interface as refer type and method argument:
```java
public class Test {

    public static void main(String[] args) {
        Shape shape = new Circle();
        print(shape);
    }

    private static void print(Shape shape) {
        shape.draw();
    }
}
```
Output:
```
 drawing circle ....
```
With code for interface, not for implementation technique, you can change the implementation any time without changing the existing code. For example, we can change from Circle to Square:
```java
Shape shape = new Square();
```