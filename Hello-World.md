A simple hello world application to demonstrate how to make a small executable java application.

```java
public class HelloWorld{

private final String message;

  public HelloWorld(String name){
    message = "Hello "+name;
  }

  public String print(){
   return message;
  }

  public static void main(String[] args){
    HelloWorld helloWorld = new HelloWorld();
    System.out.println(helloWorld.print());
  }
}

```