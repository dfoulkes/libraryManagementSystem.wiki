Note: for those who have never written java before please complete the exercise [Hello World](https://github.com/dfoulkes/libraryManagementSystem/wiki/Hello-World)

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
```

Okay now that we've define a pet lets imagine we want to keep many pets in a petstore.

this might look like the following:

```java
public class petStore {
   ArrayList<Pet> pets = new ArrayList<Pet>();
   
   public void addPet(Pet pet){
     pets.add(pet);
   }

   public List<Pet> getPets(){
     return pets;
   }
}
```
What we have done here is [encapsulated](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) pet(s) within the petstore thus the pet object can be reused for multiple pets.