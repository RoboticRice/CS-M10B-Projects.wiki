A class is a blueprint for an Object. An object is an instance of a Class. For example, these are Objects:

Object: "Tiger"  
Attributes: "Weight: 300lb, Height: 43in, Speed: 40mph"  
Behavior: "Eat, Attack, Run"  
Object: "Dog"  
Attributes: "Weight: 70lb, Height: 25in, Speed: 30mph"  
Behavior: "Eat, Attack, Run"  

They both share the same attributes and behaviors, so they can belong to the same Class "Animals"

An object is an instance of a class that may hold multiple variables. Creating an object from a class is a process called "instantiate". Class names *should* start with a capital letter while DATA should be in camel notation (lowerThenUpper).

Class: "Person"  
Data: "Name, SSN"  
Function: "report(), update()"  

The DATA and FUNCTION (code) is grouped together in a process called **encapsulation**. 
Function prototypes ARE required in C++ (not in Java, fyi). Functions that modify a data member should have the prefix "set" and functions that return a data member should have the prefix "get". 

UML = "Unified Modeling Language"  
OOP = "Object Oriented Programming"  
ADT = "Abstract Data Type"  

Objects are created from ADTs that encapsulate data and function together. The procedures that an object performs are called **member functions**. **Data Hiding** means that no one can access private data members. 

Example in C++:  
    
    class ClassName
    {
      //varriables (Data)
      private:
      dataType variableName;
      
      public:
      dataType variableName;
      
      //functions (Code)
      void setName(dataType name)
      {
      // Conetent of the function.
      }
    };  