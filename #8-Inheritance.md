Inheritance is specialization.

Employee Class would be a specialization of Person Class -- has the same features, and usually plus some.

Inheritance allows a new class to be based on an existing class, where the new class inherits all member variables and functions except the constructors and destructors. Inheritance (the specialized version) uses an "Is a" relationship to the other class. Example:

A Car "Is a" Vehicle; or a Student "Is a" Person.

In Object Oriented Programming, inheritance is used to create an "Is a" relationship between classes. The "base" class is the original, and the "derived" class is the specialized. Inheritance doesn't work in reverse.

Members of the base class and how they appear in the derived class:
*Private members are NOT accessible to derived class.
*Protected members become protected members of the derived class.
*Public members become protected member of the derived class.

EXAMPLE:

Class Polygon2D
{
protected:
int width, height;
public:
Polygon2D(int setWidth, int setHeight)
{
width = setWidth;
height = setHeight;
}
}
Class Polygon3D : public Polygon2D
{
private:
int depth;
public:
Polygon3D(int w, int h, int d):Polygon2D(w,h) //this calls the polygon2d constructor as well as the 3d constructor
{
width = w;
height = h;
depth = d;
}
}