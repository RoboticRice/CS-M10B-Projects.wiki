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