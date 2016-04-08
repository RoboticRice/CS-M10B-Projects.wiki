Late Binding function call is resolved at runtime. Now compiler determines the type of object at runtime, and then binds the function call. Late Binding=Dynamic Binding=Runtime Binding.

Class Base
{
public:
virtual void show()
{
cout << "BaseClass";
}
};//endBase
Class Derrived: public Base
{
public:
void show()
{
cout << "Derrived Class";
}
};//endDerrivedClass
int main()
{
Base *b; //Base class pointer
Derrived d; //Derrived class object
b = &d;
b -> show(); //Late Binding occurs
}

Pure Virtual Function
The C++ way of declaring a pure virtual function is to put the expression = 0 in the class declaration.
virtual double areas()=0;
A pure virtual function is sometimes called an abstract function. A class with at least one virtual (abstract) function is an abstract class. 

An abstract class is a base class from which other classes can inherit. The classes that can be used to instantiate objects are called Concrete classes.

An abstract class -> TwoDimensionalShape and drive class such concrete classes as Circle or Triangle.