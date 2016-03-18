Static Members:
A member variable or member function that does not belong to any instance of class, we call static members.
We use keyword Static to declare a static variable. We only have one copy of this in the memory. We initialized once and it works or all objects.

Static functions only work with static varriables.

Example:
class Tree
{
private:
static int objectCount;
public:
Tree()
{
objectCount++;
}
int getObjectCount() const
{return objectCount;}
int Tree::objectCount  = 0;
}

int main()
{
Tree oak;
Tree pine;
Tree elm;
cout << "we have this many trees: " << pine.getObjectCount() << endl;
}

//CONSOLE:
we have this many trees: 3
