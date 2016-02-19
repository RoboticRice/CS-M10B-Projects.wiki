OK:
void myFunc(int a);
void myFunc(int a, double b);
void myFunc(double a);
double myFunc(int a);

NOT OK:
double func(int a);
int func(int a);

FUNCTION TEMPLATE:
//maximum.h
template <typename T> //or template <class T>
T maximum(T value1, T value2, T value3)
{
T maximumValue = value1;
if (value2 > maximumValue) maximumValue=value2;
if (value3 > maximumValue) maximumValue=value3;
return maximumValue;
}