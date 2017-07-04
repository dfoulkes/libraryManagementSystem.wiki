okay, after reading the comments on Slack I'm getting the impression there's allot of even basic knowledge about Java.
This blog is an attempt to address this problem.

Java is an object oriented language, which differs from languages like C although shares a familiar syntax. In OOP you need to structure you code more around objects then actions for example a simple pet object in java might look like:

```java
public class pet {

public String type;
public Integer age;
public String name;

public(String type, String name, Integer age){
  this.name = name;
  this.age = age;
  this.type = type;
 }
}
java```
