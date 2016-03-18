Operator Overloading
Class Complex
{
private:
double real, imag;
public:
Complex()
{
real=0;
imag=0;
}
void setComplex()
{
double tempReal, tempImag;
cout << "Enter the real part: ";
cin >> tempReal;
cout << "Enter the imaginary part: ";
cin >> tempImag;
real=tempReal;
imag=tempImag;
}
double getReal()
{
return real;
}
double getImag()
{
return imag;
}
friend Complex operator + (Complex, Complex);
};//end complex

Complex operator + (Complex X, Complex Y);
{ //this is the operator overloading part, the operator "+" is going to do the following for 2 complex objects.
Complex result;
result.real=x.real+y.real;
result.imag=x.imag+y.imag;
return result;
}

---------------------------------------------------------
---------------------------------------------------------

Part 2:

Overloading operator insertion
for Fraction:
friend ostream& operator << (ostream &o, Fraction &f)

ostream& operator << (ostream &o, Fraction &f)
{
o << f.getNum() << "/" << f.getDen();
return o;
}

int main()
{
Fraction alpha;
alpha.setNum(5);
alpha.setDen(7);
cout << alpha;
}

CONSOLE:
5/7